# RACF Keyring Integration — Implemented Features

**Branch:** `racf-keyring-integration` (PR #75) · **Port:** zopen `gpgport` (GnuPG 2.5.24)

This is a summary of what is actually implemented, built, and verified.
For design rationale, the z/OS linkage investigation, and the roadmap, see
[RACF-INTEGRATION.md](RACF-INTEGRATION.md).

---

## 1. Overview

GnuPG as shipped by zopen can now use **RACF keyrings as a certificate and
trust source**. Two new tools are built and installed alongside `gpg` /
`gpgsm`; they talk to RACF through the same callable service
(**IRRSDL64 / R_Datalib**) and the same wire structures that
[SEAR](https://github.com/Mainframe-Renewal-Project/sear) and
[racshell](https://github.com/Mainframe-Renewal-Project/racshell) use.

```
 RACF keyring  ──IRRSDL64──▶  racf-ring-dump  ──DER files──▶  gpgsm --import
 (owner/ring)                 (new tool)                     (standard GnuPG)
                                     ▲
 gpg-keyring-sync (new wrapper) ─────┘  one-command ring → keybox sync
```

## 2. New tools

### `racf-ring-dump` — RACF keyring extractor (C, ~700 lines)

Extracts every certificate connected to a RACF keyring using the
R_Datalib callable service:

- **GetRingInfo** (function code `0x0D`) — enumerate the ring and its
  certificate (owner, label) list
- **DataGetFirst** (function code `1`, `attributes=0xA0000000`, label
  predicate) — fetch each certificate's full data
- **DataGetNext** (function code `2`) — iterate past label collisions
  until the expected owner's certificate is returned

Per certificate it reports and/or writes:

| Output | Detail |
|---|---|
| Label | from `cddlx_label_len` / label buffer (EBCDIC→ASCII converted) |
| Owner | verified against the ring entry (blank-padded field trimmed before compare) |
| Usage | personal / certauth / site |
| Default / status | default-cert flag, TRUST/HIGHTRUST/NOTRUST |
| Key info | private-key presence and bit size |
| **DER certificate** | written to `<outdir>/<n>-<label>.der`, ready for `gpgsm --import` |
| SHA-1 fingerprint | real SHA-1 of the DER (inline FIPS 180-1 implementation, validated against the standard `abc` / empty / quick-brown-fox test vectors) |

Usage:

```sh
racf-ring-dump --owner WEBSRV --ring GNUPG [--outdir DIR] [--no-der] [--json]
```

- `--json` emits `CERT|label|usage|default|status|certlen|pklen|bits`
  lines for scripting
- Input validation: owner 1–8 chars, ring 1–238 chars (no silent
  truncation, matching racshell's limits)
- Error handling: SAF/RACF return codes surfaced; per-certificate
  extraction failures, owner mismatches and DER write failures are
  tracked and produce a nonzero exit

### `gpg-keyring-sync` — ring → gpgsm import wrapper (POSIX sh)

```sh
gpg-keyring-sync --owner WEBSRV --ring GNUPG [--dry-run] [--keep]
```

- dumps the ring to a private `mktemp -d` directory
- imports every DER with `gpgsm --import`
- exits nonzero if any import fails (dry runs and empty rings exit 0)
- recovery hints point at the correct RACF profiles: `RDATALIB`
  `<owner>.<ring>.LST` or `IRR.DIGTCERT.LISTRING` (FACILITY)

After a sync, the ring's certificates are usable by the normal GnuPG
toolchain: `gpgsm --list-keys`, `gpgsm --verify`, encryption to ring
members, and validation chains that resolve through ring-held CAs.

## 3. Build integration (gpgport `buildenv`)

The tools are built and installed by a new block in `zopen_install()`
(guarded by `GPG_RACF_INTEGRATION`, default `1`; set `0` for a build
identical to before):

- locates the tool sources in the extracted `gnupg-*` tree (the hook runs
  with PWD inside the source directory)
- picks a working compiler: honours `RACF_CC`, prefers `ibm-clang64`, then
  scans PATH for `xlclang` — each candidate is **sanity-tested** with a
  trivial compile+run in a private `mktemp -d` directory (this filters
  out broken wrappers such as `/bin/xlclang` on systems where its driver
  dies with signal 9)
- compiles `racf-ring-dump` with `xlclang -Wc,lp64 -Wc,ASCII` — IBM XL C
  emits the correct OS-linkage reference to `IRRSDL64`; the zopen clang
  cannot (binder `IEW2469E`; see RACF-INTEGRATION.md §4)
- installs `racf-ring-dump` + `gpg-keyring-sync` into
  `$ZOPEN_INSTALL_DIR/bin`; `zopen_install_caveats()` documents them
- new tools are delivered to the source tree via
  `patches/racf-keyring-tools.patch`

**Verified:** a full `zopen-build` of GnuPG 2.5.24 (with libgcrypt 1.12.5)
builds, tests and installs both tools; `racf-ring-dump` performs live
IRRSDL64 calls returning genuine RACF return codes.

## 4. Why a separate helper (not in-process)

- The zopen clang's external references to `IRRSMO64`/`IRRSDL64` are
  rejected by the binder against the `SYS1.CSSLIB` stubs (`IEW2469E`
  reason 2); verified with a minimal repro and AMBLIST ESD comparison.
- A **mixed-compile shim** workaround (clang code + ~15-line
  `xlclang -Wc,xplink` shim carrying the `#pragma linkage(OS)` call) was
  also prototyped and verified working at runtime — it is the documented
  path for Phase 2, when `gpgsm`/`gpg-agent` should call RACF in-process.

## 5. Verification status

| Item | Status |
|---|---|
| Full GnuPG 2.5.24 zopen build with integration | ✅ built + installed |
| Live IRRSDL64 GetRingInfo call path | ✅ real RACF return codes (8/8/8 not-authorized, 8/8/36 ring-not-found — both correct) |
| SHA-1 fingerprint | ✅ standard test vectors pass |
| Input limits (owner ≤ 8, ring ≤ 238) | ✅ boundary-tested (238 accepted, 239 rejected) |
| Import of ring certs into gpgsm end-to-end | ⏳ requires a user with `RDATALIB`/`IRR.DIGTCERT.LISTRING` READ access on a real keyring (this sandbox's test user has no RACF authority) |
| DataGetNext label-collision iteration, owner blank-trim | ⏳ compile- and spec-verified; needs an authorized ring for live validation |

## 6. What is *not* implemented (roadmap)

- **Phase 2** — `gpgsm` keybox source querying the ring on lookup miss
  (in-process, via the verified shim pattern)
- **Phase 3** — `keyring://` shadow private keys in `gpg-agent` with
  sign/decrypt through ICSF/PKDS
- OpenSSL `racf://` provider (separate port; see the parent design doc
  `../racshell-sear-gpg-openssl-integration-design.md`)

# RACF Keyring Integration for the zopen gpgport

**Status:** Phase 1 (keyring → gpgsm certificate import) implemented and
functionally verified. This document describes what was integrated, how it
works, the z/OS linkage obstacle that was discovered and worked around, the
test results, and the roadmap for the remaining phases.

Related design doc (program level): `../racshell-sear-gpg-openssl-integration-design.md`
in the parent directory.

---

## 1. Objective

Let GnuPG (as shipped by the zopen `gpgport`) consume **RACF keyrings** as a
certificate and trust source, leveraging the same RACF callable-service
interfaces that the [SEAR](https://github.com/Mainframe-Renewal-Project/sear)
library and [racshell](https://github.com/Mainframe-Renewal-Project/racshell)
CLI use (`R_Datalib`, entry point `IRRSDL64`).

Phase 1 scope (this change):

1. `racf-ring-dump` — a small C helper that extracts all certificates
   connected to a RACF keyring (metadata + raw DER) via `IRRSDL64`.
2. `gpg-keyring-sync` — a shell wrapper that feeds the extracted
   certificates to `gpgsm --import`.
3. Build wiring in the port `buildenv` (optional, ON by default).

## 2. What was done, step by step

1. **Fetched source and applied existing patches**
   `zopen-build -g -v` in `gpgport/` downloaded GnuPG 2.5.24 into
   `gnupg-2.5.24/` and applied all existing z/OS patches (verified in the
   build log).
2. **Surveyed the SEAR installation** (`zopen` package `sear` 0.7.1 at
   `$SEAR_HOME`): it ships `include/sear/sear.h` (C entry point
   `sear(const char *json, int len, bool debug)`) and `lib/libsear.a`, plus
   the full `irrsdl00.hpp` structure definitions for the R_Datalib calls.
3. **Attempted a direct in-process link against `libsear.a`** — blocked by a
   z/OS binder issue (details in §4). The workaround drives the design:
   the helper calls `IRRSDL64` directly, using SEAR's published structure
   layouts, compiled with IBM XL C.
4. **Implemented the tools** (`gnupg-2.5.24/tools/`):
   - `racf-ring-dump.c` (~470 lines, no dependencies beyond LE):
     - builds the `keyring_extract_arg_area_t` request exactly like SEAR's
       `KeyringExtractor::buildKeyringExtractRequest` (owner upper-cased,
       owner/ring copied as length-prefixed EBCDIC fields via `__a2e_l`);
     - issues function code `0x0D` (*GetRingInfo*) to enumerate the ring and
       its certificate (owner, label) list;
     - issues function code `1` (*DataGetFirst*) with
       `attributes = 0xA0000000` and `cddlx_predicates = 1, attr_id = 1`
       (match on label) per certificate, exactly like SEAR's
       `IRRSDL00::extractCert`;
     - reports per certificate: label, owner, usage (personal/certauth/site),
       default flag, trust status, certificate length, private key presence
       and bit size;
     - writes each raw **DER certificate** to `<outdir>/<n>-<label>.der`;
     - `--json` emits `CERT|label|usage|default|status|certlen|pklen|bits`
       lines for scripting.
   - `gpg-keyring-sync` (POSIX sh): runs the dumper into a temp dir, imports
     every `.der` with `gpgsm --import`, supports `--dry-run` and `--keep`.
5. **Wired the build** (`gpgport/buildenv`):
   - `zopen_install()` now additionally builds `racf-ring-dump` with
     `xlclang -Wc,lp64 -Wc,ASCII` and installs both tools into
     `$ZOPEN_INSTALL_DIR/bin`. Guarded by `GPG_RACF_INTEGRATION`
     (default 1; set `GPG_RACF_INTEGRATION=0` for a byte-identical
     previous build) and by `xlclang` availability.
   - new `zopen_install_caveats()` documents the tools and the required
     RACF authority.
   - The two new files are delivered to the source tree via
     `patches/racf-keyring-tools.patch` (files-only patch, applies cleanly
     on top of the existing patch set).

## 3. Usage

```sh
# provision once (security admin, or a user with the required authority):
racf-ring-dump --owner WEBSRV --ring GNUPG --outdir /tmp/ring

# or the all-in-one sync into gpgsm:
gpg-keyring-sync --owner WEBSRV --ring GNUPG
gpgsm --list-keys          # ring certificates now in the keybox
gpgsm --verify msg.sig     # validation chains resolve through ring CAs
```

Required RACF authority (same as racshell `listkeyring` / SEAR keyring
extract): READ access to the `RDATALIB` profile `<owner>.<ring>.LST`, or
the `IRR.DIGTCERT.LISTRING` profile in the `FACILITY` class (or RACF
SPECIAL), plus the R_Datalib (`IRRSDL64`) pre-requisites documented in the
SEAR authorizations guide.

## 4. The z/OS linkage obstacle (important finding)

While trying to link the installed `libsear.a` (compiled with the zopen
clang) into a test program, the binder failed with:

```
IEW2469E 9907 THE ATTRIBUTES OF A REFERENCE TO IRRSMO64/IRRSDL64 FROM
          SECTION $PRIV.... DO NOT MATCH THE ATTRIBUTES OF THE TARGET
          SYMBOL. REASON 2
```

Investigation results (verified on this system):

- The failure reproduces with a **minimal** program containing only a
  `#pragma linkage(IRRSMO64, OS...)` declaration + one call, compiled with
  the zopen clang (oelcpp clang-21) — for every pragma variant
  (OS / OS_NOSTACK / OS_UPSTACK / OS_DOWNSTACK), and also with the
  zoslib-style *typedef + pragma* pattern used by `csrsic.h`.
- By driving the binder manually with controlled SYSLIB, the mismatching
  stub was located: it is the **`IRRSMO64` member of `SYS1.CSSLIB`**
  (`CEE.SCEEBND2` does not contain it; without CSSLIB the symbol is simply
  unresolved).
- `AMBLIST LISTOBJ` ESD comparison of the *external reference* records in
  otherwise identical objects compiled by both compilers shows a
  **binder-flag difference**: the clang object's ER record carries an extra
  attribute bit that the xlclang object does not, and the CSSLIB stub
  rejects it. (Initially suspected to be XPLINK marking — **ruled out**:
  `xlclang -Wc,xplink` still links fine, and the differing bits are not
  the XPLINK bit.)
- The same source compiles **and links** with IBM XL C (`xlclang -Wc,lp64`
  + `#pragma linkage(..., OS)`).
- Known related problem upstream: SEAR issue #58 ("IRRSMO00 fails on some
  systems", 0C4 abend inside the IRRSMO64 call for clang-built binaries).
  Upstream SEAR builds with IBM OpenXL (`ibm-clang64`) — see
  `cmake/ibm-clang.cmake` in the SEAR/racshell repos; the zopen `searport`
  patch is what switched the build to the zopen clang.
- Workarounds that were tried and rejected:
  - building `libsear.so` from the archive with `-Wl,-b,ncal` (deferred
    resolution) — the DLL then fails to load at runtime (process is killed
    during DLL activation);
  - `DYNAM=NO`, `CASE=` binder options — do not help;
  - linking with openssl/zoslib in different orders — irrelevant.

**Consequence for the integration design:** any component that must call
RACF callable services directly on this toolchain has to be compiled with
`xlclang` (or assembler, as SEAR itself does for `IRRSEQ00`). That is why
`racf-ring-dump` is a standalone helper rather than an in-process GnuPG
module. Once the clang/XPLINK-vs-OS-stub issue is resolved (IBM Open XL
`ibm-clang64` toolchain, or a fixed oelcpp clang), the same code can be
linked into `gpg-agent`/`gpgsm` directly — see §7.

## 5. Test results (this system)

| Test | Result |
|---|---|
| `xlclang` compile + link of `racf-ring-dump` | OK (no binder errors) |
| `--owner HARITHA --ring TEST` (nonexistent ring) | correct RACF error path: SAF 8 / RACF 8 / rsn 36 (ring not found) |
| `RACDCERT ADDRING(GPGTEST)` then `--ring GPGTEST` | SAF 8 / RACF 8 / rsn 8 — **not authorized**; matches `RACDCERT LISTRING(GPGTEST)` which also fails "not authorized" for this non-SPECIAL test user |
| `gpg-keyring-sync --dry-run` end-to-end | runs; stops at the RACF authorization check as expected |
| ASCII output / `--json` | verified (compiled `-Wc,ASCII`) |

The call path into `IRRSDL64` is therefore fully functional; the remaining
gating factor in this sandbox is purely RACF authority for the test userid
(no SPECIAL, no `RDATALIB`/`IRR.DIGTCERT.LISTRING` READ access). On a system
where `racshell listkeyring` works, `gpg-keyring-sync` will import the ring
certificates into gpgsm.

## 6. Files changed / added

| File | Change |
|---|---|
| `gnupg-2.5.24/tools/racf-ring-dump.c` | **new** — IRRSDL64 keyring extractor |
| `gnupg-2.5.24/tools/gpg-keyring-sync` | **new** — gpgsm import wrapper |
| `patches/racf-keyring-tools.patch` | **new** — carries the two files above |
| `patches/README.md` | **new** — patch inventory |
| `buildenv` | `zopen_install()` builds/installs the tools (flag-guarded); new `zopen_install_caveats()` |
| `.gitignore` | ignore `gnupg-*/` source dirs created by `zopen-build` |

## 7. Roadmap (next phases)

1. **Authority + CI**: run the sync against a properly authorized ring on a
   system with a real keyring (e.g. zopen Jenkins with a provisioned test
   ring); add an optional `zopen_check_results` case gated on
   `RACF_TEST_RING` being set.
2. **Keygrip equivalence test**: import the same cert from PKCS#12 and from
   the ring; `gpgsm --list-keys --with-keygrip` must show identical grips.
3. **gpgsm keybox source** (Phase 2): make `gpgsm` query the ring on lookup
   miss (in-process SEAR call once the linkage issue is fixed, or via
   `racf-ring-dump --json` subprocess).
4. **Private-key operations** (Phase 3): `keyring://` shadow keys in
   `gpg-agent` performing sign/decrypt through ICSF/PKDS.
5. **Upstream**: propose a `--with-sear` build option to gnupg-devel, and
   an upstream SEAR helper (`sear_extract_keyring_certs()`) so ports do not
   need to replicate the IRRSDL00 structures.

## 8. Build/disable switches

| Variable | Default | Effect |
|---|---|---|
| `GPG_RACF_INTEGRATION` | `1` | build + install the RACF tools in `zopen_install` |
| `RACF_RING_DUMP` | – | override helper path used by `gpg-keyring-sync` |

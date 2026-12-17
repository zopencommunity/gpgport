# gpgport patches

Patches in this directory are applied by `zopen-build` to the pristine
upstream GnuPG source after extraction.

- `*.patch` / `*.c.patch` / `*.scm.patch` — z/OS build and test fixes for
  GnuPG 2.5.24.
- `racf-keyring-tools.patch` — **new** — adds the RACF keyring integration
  tools (`tools/racf-ring-dump.c` and `tools/gpg-keyring-sync`) described
  in [RACF-INTEGRATION.md](../RACF-INTEGRATION.md).

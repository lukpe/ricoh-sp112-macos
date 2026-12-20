# AGENTS.md — ricoh-sp112-macos

macOS-only CUPS driver for Ricoh Aficio SP-100/SP-200-family laser printers. No build system besides the scripts below — do not invent npm/make/test commands.

## Files
- `pstoricohddst-gdi` — CUPS filter (bash). Reads PostScript from stdin, emits PJL/JBIG to stdout.
- `RICOH_Aficio_SP_*.ppd` — PPD files (SP 100, SP 112, SP 204), edited directly. `*cupsFilter` is the absolute path of the installed filter. SP 204 adds bypass tray / 1200x600 resolution.
- `build-pkg` — builds `build/RicohDDST-<arch>.pkg` (gitignored): filter, PPDs, `add-printer`, relocated Homebrew gs + pbmtojbg. Installs to `/Library/Printers/RicohDDST`.
- `add-printer` — run by the package; adds connected USB printers, one queue per model (`Ricoh_SP_112`).
- `test-pkg` — installs the package (sudo) and prints through a real sandboxed CUPS queue into a local socket; `--no-install` tests what is already installed.
- `.github/workflows/build.yml` — builds and tests on Apple silicon (Intel runners took over 10 minutes just to install Ghostscript); a `v*` tag publishes a release.
- `INSTALL` — install/build/debug procedures.

## Non-obvious
- The strict CUPS sandbox blocks `/opt/homebrew`. That is why the tools are bundled; do not point the filter at Homebrew or ask users to relax the sandbox.
- `*1284DeviceID` in the SP 112 PPD is the real one and lets macOS pick the driver on plug-in (else it may choose DYMO). SP 100/204 still have a placeholder.
- No here-documents (`<<`) in the filter: bash makes temp files for them, the CUPS sandbox blocks those and the PJL is silently lost.
- `pbmtojbg -p 72 -o 3 -m 0 -q` parameters are printer-specific — do not "modernize" them.
- `DOTCOUNT=1132782` is hardcoded per page — a known limitation, not a bug to "fix" without domain knowledge.
- `*cupsManualCopies: True` is needed: the filter always sends `COPIES=1`, so CUPS has to repeat the pages.
- `DEBUG=yes` in the filter keeps temp directories — never commit it.
- macOS ships bash 3.2.

## Verification
- `./test-pkg` (no paper). Offline tests without CUPS miss sandbox problems, and CUPS reports success even for garbage output.
- Offline: `RICOH_TOOLS=$PWD/build/RicohDDST ./pstoricohddst-gdi 1 user title 1 "PageSize=A4" < file.ps > out.prn`
- For real: open the package, print a page, check `/var/log/cups/error_log`.

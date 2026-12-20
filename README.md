# Ricoh SP 112 driver for macOS

Makes the Ricoh Aficio SP 112 USB laser printer work on current macOS. Also has
PPD-files for SP 100 and SP 204, which were not tested on macOS.

1. Connect the printer by USB and turn it on.
2. Open `RicohDDST-arm64.pkg` from
   [Releases](https://github.com/lukpe/ricoh-sp112-macos/releases). It is for Apple
   silicon only; for Intel it has to be built, see [INSTALL](INSTALL).

The printer gets added automatically. Homebrew or changes to the CUPS sandbox are
not needed. The package is not signed, so macOS may ask you to allow it in System
Settings, Privacy & Security.

See [INSTALL](INSTALL) for building, uninstalling and troubleshooting.

Known limitation: dots are not counted, 1132782 per page is hardcoded.

## Credits

The filter and the PPD-files were created by **Serge V Shistarev** in
`madlynx/ricoh-sp100`, with contributions by James Bottomley, Knut Auvor Grythe,
Yale Huang, Suresh V and David Soms. The SP 112 PPD-file was added by
Imanuel Ulbricht. This repository continues from
[vaginessa/ricoh-sp112-ppd](https://github.com/vaginessa/ricoh-sp112-ppd) and keeps
the whole history. New here: macOS support in the CUPS sandbox and the installer.

## Licenses

The original project was published without a license, so its code remains under
the copyright of its authors. If you are one of them and want something changed,
please open an issue.

The packages include unmodified builds from [Homebrew](https://brew.sh/), only
relinked: [Ghostscript](https://ghostscript.com/) (AGPL-3.0-or-later),
[JBIG-KIT](https://www.cl.cam.ac.uk/~mgk25/jbigkit/) (GPL-2.0-or-later) and the
libraries they use. Their licenses and source addresses are in
`/Library/Printers/RicohDDST/licenses`, and the source code of the (L/A)GPL ones is
attached to each release.

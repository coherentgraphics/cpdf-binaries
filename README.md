<img width="400" height="163" alt="cpdf logo" src="https://github.com/user-attachments/assets/afc5a599-d342-4088-bd0f-d11b8ec74bf3" />

Coherent PDF Command Line Tools Binaries
========================================

**[Download the latest version](https://github.com/coherentgraphics/cpdf-binaries/releases/latest/download/cpdf-binaries-master.zip)**

PDF Command Line Tools binaries for Linux, Mac, Windows.

Cpdf is distributed under the AGPL - see LICENSE.md. If you are unable to abide
by the terms of the AGPL, you will need a commercial license.

For commercial licenses, email
[contact@coherentgraphics.co.uk](mailto:contact@coherentgraphics.co.uk) or
visit [https://www.coherentpdf.com/](https://www.coherentpdf.com/)

Cpdf may be available in your package manager:

| Operating system    | Command
| ------------------- | -------
| Windows Winget      | `winget install cpdf`
| Windows Chocolatey  | `choco install cpdf`
| MacOS               | `brew install cpdf`
| Linux Fedora        | `dnf install cpdf`
| Linux RHEL          | `dnf install cpdf` (must have 'EPEL' repository configured)
| Linux Centos Stream | `dnf install cpdf` (must have 'EPEL' repository configured)
| Linux Ubuntu        | `apt-get install cpdf` (must have 'universe' repository configured)
| Linux Debian        | `apt-get install cpdf`
| Linux Arch          | AUR package `cpdf`
| Linux Gentoo        | `emerge app-text/cpdf`
| Linux NixOS         | `nix-shell -p ocamlPackages.cpdf`
| Linux Alpine        | `apk add cpdf`

An unofficial third-party Android build of Cpdf can be found here:

https://github.com/defencedog/arm64-Android-Termux-Builds/tree/main/cpdf

Functionality
---

* Quality split and merge, keeping bookmarks. Extract pages. Split on bookmarks.
* Encrypt and decrypt (including AES 128 and AES 256)
* Scale, rotate, crop and flip pages. Scale pages to fit.
* Impose multiple pages on one, chop pages into pieces, pad documents
* Add, copy, remove and list bookmarks
* List, copy, set, flatten or remove annotations
* Add and remove file attachments to document or page
* Stamp logos, watermarks, page numbers and multiline text. Transparency.
* Embed TrueType fonts. Unicode UTF8 text input and output.
* Redact text, images and regions, and sanitize documents
* Compress and optimise files
* Process images, e.g. to reduce resolution. Extract images and fonts.
* Read and set document information, metadata and page labels
* Thicken hairlines, blacken text, make draft documents
* Reconstruct malformed files. Detect missing fonts and low resolution images
* Export and import PDF files in JSON format
* Build tables of contents, convert text to PDF, make presentations
* Draw on PDF files with graphics and text
* Create and process PDF/UA-1 and PDF/UA-2 files
* Rasterize PDF files

Documentation
---

Manual:

[https://www.coherentpdf.com/cpdfmanual/](https://www.coherentpdf.com/cpdfmanual/)

PDF Manual:

[https://www.coherentpdf.com/cpdfmanual.pdf](https://www.coherentpdf.com/cpdfmanual.pdf)

Website:

[https://www.coherentpdf.com/](https://www.coherentpdf.com)


To Install
---

Download by clicking on "Releases" on this GitHub page, or download manually.

The program cpdf (or cpdf.exe for Windows) is a single executable with no
dependencies. Copy it to somewhere suitable on your platform.

MacOS: The executable is codesigned, but not notarized. If it refuses to run
the first time, go to System Preferences --> Security & Privacy and click
"Allow anyway". Instructions:

[https://www.coherentpdf.com/mac.html](https://www.coherentpdf.com/mac.html)


Keep up to date
---

By joining the very low volume cpdf-announce mailing list:

https://groups.google.com/g/cpdf-announce/

Source code
---

Cpdf is built from the code in the
[camlpdf](https://github.com/johnwhitington/camlpdf.git) and
[cpdf-source](https://github.com/johnwhitington/cpdf-source.git) repositories. 

Support
---

Raise an issue in this github repository, or email
[contact@coherentgraphics.co.uk](mailto:contact@coherentgraphics.co.uk)

For commercial licenses, email
[contact@coherentgraphics.co.uk](mailto:contact@coherentgraphics.co.uk) or
visit [https://www.coherentpdf.com/](https://www.coherentpdf.com/)

Sponsorship
---

If you use cpdf under the AGPL and find it useful, please consider
[sponsoring its development](https://github.com/sponsors/johnwhitington) on
GitHub. Sponsorship is entirely voluntary and does not grant a commercial
license. If you need one, see above.

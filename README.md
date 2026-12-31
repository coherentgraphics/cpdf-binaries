<img width="400" height="163" alt="cpdf logo" src="https://github.com/user-attachments/assets/afc5a599-d342-4088-bd0f-d11b8ec74bf3" />

Coherent PDF Command Line Tools Binaries
========================================

Cpdf is a command line tool to merge, split, encrypt, stamp, compress, redact and
edit PDF files on Windows, Mac and Linux.

**[Download the latest version](https://github.com/coherentgraphics/cpdf-binaries/releases/latest/download/cpdf-binaries-master.zip)** (Windows, Mac, Linux), or see the [release notes](https://github.com/coherentgraphics/cpdf-binaries/releases/latest).

Installation
------------

The program `cpdf` (or `cpdf.exe` for Windows) is a single executable with no
dependencies. Unzip the download, find the folder for your platform, and copy the
executable to somewhere suitable.

On macOS, the executable is codesigned, but not notarized. If it refuses to run
the first time, go to System Settings, choose Privacy & Security, and click
"Allow Anyway". See the [full instructions](https://www.coherentpdf.com/mac.html).

Cpdf may also be available in your package manager:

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

Examples
--------

Merge two files:

```
cpdf -merge a.pdf b.pdf -o out.pdf
```

Extract pages 1 to 3 and page 7:

```
cpdf in.pdf 1-3,7 -o out.pdf
```

Add page numbers at the bottom of each page:

```
cpdf -add-text "Page %Page of %EndPage" -bottom 20 in.pdf -o out.pdf
```

Compress a file:

```
cpdf -squeeze in.pdf -o out.pdf
```

For everything else, see the [online manual](https://www.coherentpdf.com/cpdfmanual/)
or the [PDF manual](https://www.coherentpdf.com/cpdfmanual.pdf).

Features
--------

* Merge and split PDFs, keeping bookmarks intact
* Split by bookmark, page count or maximum file size
* Extract, delete, reorder, reverse and duplicate pages
* Compress files losslessly, or by reducing images
* Encrypt, decrypt and set permissions, up to AES 256
* Rotate, scale, crop and flip pages, or scale to fit
* Stamp watermarks, logos, page and Bates numbers
* Redact text, images and regions; sanitize documents
* Convert text, PNG and JPEG files to PDF
* Convert pages to images; extract images and fonts
* Edit bookmarks and build tables of contents
* Read and set metadata, page labels and page boxes
* Put several pages on one sheet, or chop pages up
* List, copy, set, flatten or remove annotations
* Add, list, extract and remove file attachments
* Repair malformed files, and detect missing fonts
* Create and verify accessible PDF/UA files
* Export PDFs to JSON, and import them again
* Draw text and graphics on new or existing PDFs
* Thicken hairlines, blacken text, make draft documents

License
-------

Cpdf is distributed under the AGPL - see [LICENSE.md](LICENSE.md). If you are
unable to abide by the terms of the AGPL, you will need a commercial license.

For commercial licenses, email
[contact@coherentgraphics.co.uk](mailto:contact@coherentgraphics.co.uk) or
visit [https://www.coherentpdf.com/](https://www.coherentpdf.com/)

See [ACKNOWLEDGEMENTS.md](ACKNOWLEDGEMENTS.md) for third-party components.

Support
-------

Raise an issue in this GitHub repository, or email
[contact@coherentgraphics.co.uk](mailto:contact@coherentgraphics.co.uk)

Keep up to date
---------------

Join the very low volume cpdf-announce mailing list:

https://groups.google.com/g/cpdf-announce/

See [CHANGES.md](CHANGES.md) for what's new in each version.

Source code
-----------

Cpdf is built from the code in the
[camlpdf](https://github.com/johnwhitington/camlpdf.git) and
[cpdf-source](https://github.com/johnwhitington/cpdf-source.git) repositories.

Sponsorship
-----------

If you use cpdf under the AGPL and find it useful, please consider
[sponsoring its development](https://github.com/sponsors/johnwhitington) on
GitHub. Sponsorship is entirely voluntary and does not grant a commercial
license. If you need one, see above.

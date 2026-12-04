# PDF Reader+ for Miyoo Mini / Mini Plus (OnionOS)

A small patch on top of [Green](https://github.com/schandinat/green), the PDF reader that ships with Onion. Everything else behaves like stock Green.

## What's added
- **Dark mode** – toggle with START. The setting is remembered.
- **Background colour** – the area around a zoomed-out page. SELECT cycles: default green, black, dark grey, grey, white. Remembered.
- **Saved progress** – page, zoom, scroll position and rotation are stored per file and restored when you reopen it.

## Buttons
| Button | Action |
|---|---|
| D-pad | Scroll |
| A | Fit page to width |
| B | Rotate |
| X / Y | Zoom in / out |
| L1 / R1 | Previous / next page |
| L2 / R2 | Back / forward 10 pages |
| START | Toggle dark mode |
| SELECT | Cycle background colour |
| MENU | Close the document and return to the file list |

In the file list, press A to open a file and START or MENU to quit.

## Install
Download the zip from the Releases page and copy `App/GreenPlus` to `/mnt/SDCARD/App/` on your SD card. Put PDFs in `/mnt/SDCARD/Media/PDF/`. It appears as "PDF Reader+" and does not touch the stock reader. Settings and progress are saved in `App/GreenPlus/state/`.

## Build
Cross-compile for the Miyoo Mini with `build-miyoo.sh` (needs the Miyoo Mini toolchain and the libraries from an Onion install; see the variables at the top of the script). `test-harness/` contains the emulated screenshot tests used to compare output against stock Green.

## Status
Tested in emulation against stock Green. Real-device testing so far is limited, so expect rough edges and please report issues.

## Licence
GPLv3, same as Green. Original copyright (C) 2009 Florian Tobias Schandinat.

# PDF Reader+ for Miyoo Mini / Mini Plus (OnionOS)

A small patch on top of [Green](https://github.com/schandinat/green), the PDF reader that ships with Onion, so that you don't get flashbanged reading books at midnight. Everything else behaves like stock Green.

## CHanges added so far
- **Dark mode** – toggle with START. The setting is remembered.
- **Background colour** – the area around a zoomed-out page. SELECT cycles: default green, black, dark grey, grey, white. Also remembered.
- **Saved progress** – page, zoom, scroll position and rotation are stored per file and restored when you reopen it.

## Buttons
| Button | What does it do |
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

In the file list, press A to open a file and START to quit. While inside a pdf file, press menu to go back to the file selection screen.

## Install
Download the zip from the Releases page and copy `GreenPlus` to `/App/` on your SD card. Put PDFs in `/Media/PDF/`. It appears as "PDF Reader+" and does not touch the stock reader. Settings and progress are saved in `App/GreenPlus/state/`.

## Build
Cross-compile for the Miyoo Mini with `build-miyoo.sh` (needs the Miyoo Mini toolchain and the libraries from an Onion install; see the variables at the top of the script). `test-harness/` contains the emulated screenshot tests used to compare output against stock Green.

## Status
Tested on the MM+ because I have it, I haven't tested it on the original MM because I don't have it, so expect rough edges and please report issues.

## Licence
GPLv3, same as Green. Original copyright (C) 2009 Florian Tobias Schandinat.

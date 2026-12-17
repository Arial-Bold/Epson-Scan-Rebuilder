# Scanner App Builder

Build a native Apple Silicon version of **Epson Scan 3.9.4** for the **Epson Perfection V550** or
**V700 / V750**, on your own Mac, from Epson's own installer for your scanner.

Epson Scan 3.9.4 was a 32-bit app, so it stopped working when macOS dropped 32-bit support. This
builder turns it into a native app again, with DIGITAL ICE, all four modes and Epson's image
processing intact. Nothing from Epson is in this repository or in the builder. Everything Epson is
made on your Mac from the installer you download from Epson.

**[Download the latest release](../../releases/latest)**

## What you get

- **All four modes:** Full Auto, Home, Office and Professional
- **DIGITAL ICE** dust and scratch removal for film
- **Epson's own image processing**, converted from its original code: auto exposure, Unsharp Mask,
  Grain Reduction, Descreening, Dust Removal, Color Restoration, Backlight Correction, Text
  Enhancement and Color Smoothing
- **Film frame and document detection**, Thumbnail preview, Auto Photo Orientation, and film holder
  detection in Full Auto
- **Every file format Epson Scan saved:** JPEG, TIFF, Multi-TIFF, PDF (including High Compression),
  PICT and PRINT Image Matching II
- **Two looks:** the original classic Aqua controls, or native macOS controls

## What you need

- A Mac with Apple Silicon running macOS 12 or later
- **Epson Scan 3.9.4 for your scanner**, from Epson's support page (Downloads › Scanner Driver and
  EPSON Scan Utility):

  | Scanner | Installer | Download |
  |---|---|---|
  | Perfection V550 | `PERV550_WW_OSX_3940_41.dmg` | [V550 support page](https://epson.com/Support/Scanners/Perfection-Series/Epson-Perfection-V550-Photo/s/SPT_B11B210201?review-filter=macOS+10.14.x) |
  | Perfection V700 / V750 | `PERV700_WW_OSX_3940_41.dmg` | [V700 support page](https://epson.com/Support/Scanners/Perfection-Series/Epson-Perfection-V700-Photo/s/SPT_B11B178011?review-filter=macOS+10.14.x) |

- Apple's free **Command Line Tools**. The builder offers to install them if they're missing.
- **For the V550:** the **Epson Scanner ICA Driver** 5.8.23 (`ESICA_v5_8_23_41_e.dmg`), installed, to
  scan with the finished app. The V550 app uses its scanner plug-in; this is the version it was made
  and tested with. The V700 / V750 app doesn't need it.

## How to use it

1. Download **Scanner App Builder.zip** from the [Releases](../../releases) page and unzip it.
2. Open **Scanner App Builder**. It isn't signed with an Apple Developer ID, so the first time,
   Control-click it, choose **Open**, then click **Open** again.
3. Drop the Epson installer onto the window and click **Build**. It takes a few minutes.
4. **EPSON Scan.app** appears in your Downloads folder. Move it to Applications.

The builder recognises which scanner the installer is for and only accepts the exact versions it
knows. Every file it uses is checked before building, so a different version, or the installer for a
scanner the builder doesn't support yet, is turned away. The app it makes is for that one scanner.

### Scanner support

| Scanner | Status |
|---|---|
| Perfection V550 | Tested |
| Perfection V700 / V750 | **New, untested on real hardware.** Feedback welcome |
| V500, V600, V800 / V850 | Not yet. Their installers are needed to add them |

The V700 / V750 shares all of Epson's engines with the V550 except DIGITAL ICE, which is an older
version the builder converts separately. Unlike the V550, the V700 / V750 understands Epson's scanner
commands itself, so the app talks to it directly over USB instead of through Epson's driver plug-in.
Not there yet on the V700 / V750: the high-resolution lens (Film Area Guide), focus position, and
DIGITAL ICE for prints (Dust Removal works for prints). If you try it, please open an issue with your
`~/Library/Logs/EPSON Scan.log` and, after turning on the scanner trace with
`defaults write local.epsonscan.rebuild ScanDebug -bool YES`, `~/Library/Logs/EPSON Scan Driver.log`.

## How it works

1. **Opens the installer.** macOS mounts the disk image, then the builder unpacks the package
   (xar and cpio, in plain Python).
2. **Checks it.** The scanner's data source folder in the installer says which scanner it is for,
   and every file used must match, byte for byte, the version the recipes were made from (SHA-256
   hashes per scanner in `engine/models.json`).
3. **Converts Epson's code.** Twelve engines are translated from 32-bit Intel code to C: FIT,
   DIGITAL ICE, Image Filter, DTR2, DTR, Auto Photo Orientation, Dust Removal, DDE, Image Control,
   PDF High Compression, PIM JPEG and PIM TIFF. The recipes in `engine/recipes.json` hold only
   function addresses and names; DIGITAL ICE has one recipe per scanner.
4. **Copies the windows, artwork and help.** Layouts come from the original dialog resources,
   artwork from the icon and picture resources, and Help from the installer. Epson's messages and
   hardware tables are generated into `es_strings.h`, `es_hrd_tables.h` and `es_pdf_tables.h`, and
   `model.json` tells the app which scanner it is for and how to reach it.
5. **Puts the app together** with `app/build_app.sh` and Apple's compiler.

## Building the builder yourself

GitHub builds the builder from this source on an Apple Silicon Mac every time the code changes
(see `.github/workflows/build.yml`). The zip is attached to each release and to every run on the
**Actions** tab. To build it on your own Mac:

```sh
cd ScannerAppBuilder
sh build_builder.sh
open "build/Scanner App Builder.app"
```

`build/Scanner App Builder.zip` is the copy to share.

For development, `python3 engine/build.py sources INSTALLER.dmg OUT` stops before compiling and
leaves the full app source in `OUT`. Set `BUILDER_KEEP_WORK=1` to keep the work folder.

## Folders

- `Builder/`: the builder window (SwiftUI), its Info.plist and icon
- `engine/`: `build.py` and the code it uses
  - `extract.py`, `macres.py`, `macgfx.py` read the installer, its resource files and graphics
  - `recomp/` holds the code converters
  - `layouts/` holds the dialog layout exporters
  - `gen/` holds the data table and text generators
- `app/`: the scanner app's own source, without anything from Epson
- `vendor/`: capstone 5.0.7 (BSD licence, see the wheel's `LICENSE.TXT`), the disassembler the
  converters use

## Please note

- Made for the Perfection V550 and V700 / V750 (see Scanner support).
- This is an independent project. It isn't made, endorsed or supported by Epson. Epson, EPSON Scan
  and DIGITAL ICE are trademarks of their owners.
- **Never commit Epson's installer or anything made from it**, and please don't attach them to
  issues or pull requests. `.gitignore` already blocks disk images and packages.

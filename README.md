<p align="center">
  <img src="assets/logo.png" alt="Axion logo" width="120">
</p>

<p align="center">
  <img src="assets/wordmark.png" alt="AXION" width="220">
</p>

<h1 align="center">Axion Print Layout Tool</h1>

<p align="center">
  Put many images on one sheet, make them as big as possible, preview the page and print straight to your printer.<br>
  A Windows desktop app made for print shops.
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.0.0-blue">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D6">
  <img alt="Built with" src="https://img.shields.io/badge/built%20with-Electron-47848F">
</p>

---

## Why this exists

In a print shop a customer often brings a few photos (or one photo that must be printed 20 times) and needs them on a sheet of paper. Doing that by hand in Photoshop or Word is slow.

With Axion Print Layout Tool you drop the images in, choose the paper size, and the app arranges everything for you. Then you pick colour or black & white, pick the quality, and press **Print**.

<!-- Add a screenshot here:
<p align="center"><img src="docs/screenshot.png" alt="Screenshot" width="800"></p>
-->

## Features

**Layout**
- Add any number of images (click or drag and drop).
- Images are placed automatically and made **as large as the sheet allows**.
- Set how many **copies** of each image you need.
- Give an image an **exact size** (width × height, in cm, inch or mm), or leave it empty for automatic size.
- Choose **how many images go on each page**, or put everything on one page.
- **Circle (ball) shape**: images are cropped to circles and packed tightly (staggered layout) so more fit on the sheet.
- Paper sizes: A2, A3, A4, A5, A6, Letter, Legal, photo 4×6 / 5×7 / 6×8 in, or any **custom size**.
- Orientation: automatic (best fit), portrait or landscape.
- Adjustable page margin and gap between images, optional thin **cutting border**.

**Get images from a link**
- Paste a link (a Facebook post, any web page or a direct photo link) and press **Load**.
- A small browser window opens. If the site asks for a login, log in there yourself, scroll to the photos and press **Collect images from this page**.
- The app lists the pictures it found (icons and tiny avatars are skipped, duplicates are removed). Tick the ones you want and press **Add**.
- New pictures start on **A4, one picture per page**, as large as the page allows.
- Use only photos you have permission to print. Some sites (Facebook included) show only part of a post's photos in the feed, require a login or limit automated access, so results depend on the site.

**Image order and saving**
- A bar on the right side shows all pictures in order. **Drag a picture up or down** to move it; the others shift to make room.
- You can also drag a picture on the page preview onto another one to take its place.
- **Save** the finished pages as a **PDF**, or as **JPG / PNG pictures**, using the colour mode and quality you selected.

**Printing**
- **Direct print**: no browser tab, no extra dialog. Choose your printer inside the app (HP, Canon, Epson, ...) and press Print.
- **Colour** or **Black & White**.
- **Print quality**: Draft (150 dpi), Standard (300 dpi) or High (600 dpi). The app also asks the printer driver to use its matching quality mode.
- **Sets**: print the whole job several times.
- **Print preview** with zoom, page numbers and margin lines.
- Printed size is always exact, whatever quality you choose.

**Saved layouts**
- Save a finished layout (images, copies, sizes, paper, margins, colour, quality) under a name.
- Load it later and print it again without rebuilding it.
- Images are copied into the app's own folder, so saved layouts keep working even if the original files move.

**Branding**
- Every printed sheet carries a small "Developed By Axion" line in the bottom margin. The bottom margin is therefore always at least 8 mm.

## Updates

The app checks for a new version when it starts. If one is published on the GitHub **Releases** page, a green box appears with the release notes and an **Update now** button. The app downloads the new Setup.exe, verifies it, installs it silently and starts again. You can also press **Check for updates** at the bottom of the left panel.

To publish an update: raise `version` in `package.json`, run `bash tools/build-installer.sh`, then create a GitHub release with the tag `v<version>` and attach the new `Setup.exe`. Set your repository in `update-config.json` first (see `README_BUILD.md`).

## Download and install

1. Go to the **[Releases](../../releases)** page and download `Axion-Print-Layout-Tool-Setup-1.0.0.exe`.
2. Run it and follow the steps: Welcome → Install location → Install → Finish.
3. Open **Axion Print Layout Tool** from the desktop or Start Menu shortcut.

Notes
- Windows 10 / 11, 64-bit.
- It installs for the current user, so administrator rights are **not** needed.
- The installer is not code-signed, so Windows SmartScreen may show "Windows protected your PC" the first time. Click **More info → Run anyway**.
- To uninstall: Windows **Settings → Apps → Axion Print Layout Tool**.

## How to use

1. **Add images**: click the drop area or drag files into it, or paste a link under **Get images from a link**.
2. **Choose the printer** at the top of the left panel.
3. Pick the **paper size**, orientation, margin and gap.
4. For each image set **Copies**, and optionally a **shape** (rectangle or circle) and an exact **size**.
5. Choose **Colour** or **Black & White**, and the **print quality**.
6. Check the result in the live preview or press **Print preview**.
7. Drag pictures in the **Image order** bar (right side) if you want a different order.
8. Press **Print**, or choose PDF / JPG / PNG and press **Save…**.

To reuse a job later: type a name under **Saved layouts** and press **Save**. Next time press **Load**, then **Print**.

Saved layouts live in `%APPDATA%\Axion Print Layout Tool\layouts`.

## Build from source

You need [Node.js](https://nodejs.org) (LTS) on Windows.

```bash
git clone https://github.com/<your-name>/<your-repo>.git
cd <your-repo>
npm install

npm start        # run the app for testing
npm run build    # build the installer -> dist/Axion-Print-Layout-Tool-Setup-1.0.0.exe
```

If the build stops with **"Cannot create symbolic link"**, open Command Prompt as Administrator or turn on Windows Developer Mode, then run `npm run build` again.

### Changing the logo

Replace `branding/logo.png` (transparent logo) and `branding/wordmark.png` (transparent "AXION" letters), then run:

```bash
pip install pillow
python tools/make-assets.py
```

This regenerates the app icon, `build/icon.ico` and the installer pictures.

### Building without Wine (Linux / macOS)

```bash
npx electron-builder --win --x64 --dir -c.win.signAndEditExecutable=false
pip install lief pillow
python tools/patch-exe.py "dist/win-unpacked/Axion Print Layout Tool.exe" build/icon.ico
mv "dist/win-unpacked/Axion Print Layout Tool.exe.new" "dist/win-unpacked/Axion Print Layout Tool.exe"
makensis -DAPP_DIR="$PWD/dist/win-unpacked" -DBUILD_DIR="$PWD/build" \
         -DOUT_FILE="$PWD/release/Axion-Print-Layout-Tool-Setup-1.0.0.exe" installer/axion-setup.nsi
```

## Project structure

```
main.js           Electron main process: window, printers, native printing, saved layouts,
                  web image collector, PDF / picture export
preload.js        Safe bridge between the window and the main process
web-toolbar.html  Toolbar of the "get images from a link" browser window
web-preload.js    Bridge for that toolbar
index.html        The whole user interface and the layout / rendering engine
assets/           Logo and wordmark used inside the app
branding/         Source logo files
build/            App icon and installer pictures
installer/        NSIS script for the Windows installer
tools/            make-assets.py, patch-exe.py, cutout.py, build-installer.sh helper scripts
update-config.json  GitHub repository the update check reads
```

## How printing works

1. The layout engine decides where every image goes.
2. Each page is drawn at the chosen resolution (150 / 300 / 600 dpi) onto an image.
3. A small PowerShell / .NET step sends those pages to the chosen printer at the exact paper size, with the colour setting and the driver's quality mode.

Because print quality modes are defined by each printer driver, the result of Draft / Standard / High can differ between printer models. After printing, the app shows which driver mode it selected.

## Limitations

- Direct printing works on Windows only.
- Very large paper at 600 dpi needs a lot of memory; the app lowers the resolution automatically if needed.
- Paper type (plain, photo paper) and ink-saving modes are set in the printer's own preferences, not in this app.

## License

Copyright © AXION. All rights reserved.

Change this section if you want to publish the code under an open-source license (for example MIT).

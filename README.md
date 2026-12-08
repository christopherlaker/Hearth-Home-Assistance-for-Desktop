If you want to download the exe file then go to releases

If you want to install from the source code then follow the steps down below

======================================================================================================================
# Hearth – desktop app for Home Assistant

## One-time setup
1. Install Node.js (LTS) from https://nodejs.org
2. In this folder, run:   npm install

## Run it
    npm start

## Build an installer you can keep
    npm run dist

The installer appears in the `dist` folder:
- Windows: Hearth Setup 1.0.0.exe
- macOS:   Hearth-1.0.0.dmg (build on a Mac)
- Linux:   Hearth-1.0.0.AppImage

Build on the system you are targeting (Windows installer on Windows, and so on).

## Notes
- Your Home Assistant address and token are stored only on this computer if you tick "Remember me". Use Sign out to clear them.
- Optional: add a 512x512 `build/icon.png` before running `npm run dist` to use your own app icon.

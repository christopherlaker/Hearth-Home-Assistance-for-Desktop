# Hearth-Home-Assistance-for-Desktop
I have made an Open Sorce Desktop App for Home Assistance called Hearth which I will keep getting it better and adding stuff like Music Assistace (Coming Soon)  
You can download the source code or the exe.
How to set it up from the source code
 Hearth – desktop app for Home Assistant
One-time setup
1. Install Node.js (LTS) from https://nodejs.org
2. In this folder (hearth-desktop)
 Install it
   npm install
 Run it
    npm start
Build an installer you can keep
    npm run dist
The installer appears in the `dist` folder:
- Windows: Hearth Setup 1.0.0.exe
- macOS:   Hearth-1.0.0.dmg (build on a Mac)
- Linux:   Hearth-1.0.0.AppImage

Build on the system you are targeting (Windows installer on Windows, and so on).

## Notes
- Your Home Assistant address and token are stored only on this computer if you tick "Remember me". Use Sign out to clear them.

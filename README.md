# ETGLP Mod Manager — starter

Upload this folder's contents to a GitHub repository. Open Actions, run **Build portable Windows EXE**, then download the `ETGLP-Mod-Manager-Windows-x64` artifact from the completed run. GitHub builds a self-contained Windows x64 EXE; Visual Studio is not required on your PC.

This first starter imports ZIPs, lists archive contents, and extracts them into a chosen folder inside the selected GTA V directory. Existing overwritten files are copied to `%LOCALAPPDATA%\\ETGLP\\ModManager\\backups` first.

IMPORTANT: It is NOT yet an automatic GTA vehicle replacement installer. It does not edit RPF archives, install OIV packages, map vehicle models, or automatically undo extracted files. Use a staging folder and back up the game. It does not verify GTA build compatibility. Windows may show an unknown-publisher warning because the EXE is unsigned.

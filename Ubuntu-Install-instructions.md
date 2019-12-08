This pages describes how to run Warframe with Proton under Ubuntu Linux
Please be sure you are downloading the STEAMPLAY-PROTON branch, not the master branch. You can find it here:
https://github.com/GloriousEggroll/proton-ge-custom/releases

1. Ensure that your graphics drivers are the very latest, see https://github.com/ValveSoftware/Proton/wiki/Requirements for instructions.
2. Install the steam-devices package:
```bash
sudo apt install steam-devices
```

3. Open Steam. From the Steam Client go to Steam > Settings > Steam Play, check "Enable Steam Play for all titles" and "Use this tool instead of game-specific selections from Steam" and under "Compatibility tool" select any Proton version 3.16 or higher.
4. Install Warframe from Steam. Do not press play or run the game's launcher.
5. You will need to install wine and all of its dependencies, as proton does not come with all of the required packages. Follow instructions here for your distro: https://www.gloriouseggroll.tv/how-to-get-out-of-wine-dependency-hell/

6. Install the script and its dependencies:
```bash
sudo apt install xz-utils curl tar gzip xterm wine64-tools
```
Browse the steam files, open the Tools folder and make a backup of the file Launcher.exe.
Copy all the files from this repository (unzip/extract) and replace the files in the Tools folder.

7. If you do NOT plan to use a gamepad, you need to install and enable xboxdrv. See #9 (closed)


Instructions for installing xboxdrv as a service:
```bash
cd
curl -O https://gist.githubusercontent.com/xarvh/6abfbd176a48e21886813e98480e9dc5/raw/96642aeea1a1f59d9f59cff5b6ecbb20362fdfd3/xboxdrv.service
sudo apt install xboxdrv
sudo mv xboxdrv.service /etc/systemd/system
sudo systemctl enable xboxdrv
sudo systemctl start xboxdrv
```

8. Run Warframe from Steam (the first time will take a while).


## Important!
The first times you run it, the CPU will be busy compiling shaders and your framerate will drop periodically.
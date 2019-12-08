This pages describes how to run Warframe with Proton under Arch Linux
Please be sure you are downloading the STEAMPLAY-PROTON branch, not the master branch. You can find it here:
https://github.com/GloriousEggroll/proton-ge-custom/releases


1. Ensure that your graphics drivers are the very latest, see https://github.com/ValveSoftware/Proton/wiki/Requirements for instructions.
2. From the Steam Client go to Steam > Settings > Steam Play, check "Enable Steam Play for all titles" and "Use this tool instead of game-specific selections from Steam" and under "Compatibility tool" select "Proton 3.16-3 Beta" or higher.
3. Install Warframe from Steam. Do not press play or run the game's launcher.
4. You will need to install wine and all of its dependencies, as proton does not come with all of the required packages. Follow instructions here for your distro: https://www.gloriouseggroll.tv/how-to-get-out-of-wine-dependency-hell/
5. Install the script and its dependencies:
```bash
sudo pacman -S xz curl tar gzip xterm
```

Browse the steam files, open the Tools folder and make a backup of the file Launcher.exe.
Copy all the files from this repository (unzip/extract) and replace the files in the Tools folder.



# IMPORTANT

6. If you do NOT plan to use a gamepad, you need to install and enable xboxdrv. See #9 (closed)
```bash
wget https://aur.archlinux.org/cgit/aur.git/snapshot/xboxdrv.tar.gz
tar -xvzf xboxdrv.tar.gz
cd xboxdrv
makepkg -csi
sudo systemctl daemon-reload
sudo systemctl enable --now xboxdrv
```

7. Run Warframe from Steam (the first time will take a while).


## Important!
The first times you run it, the CPU will be busy compiling shaders and your framerate will drop periodically.

## If the audio crackles/sputters/is distorted
It seems to be a problem with PulseAudio. It can be improved with:
```bash
sudo sed -i.bak 's/load-module module-udev-detect/load-module module-udev-detect tsched=0/g' /etc/pulse/default.pa
pulseaudio -k
pulseaudio --start
```
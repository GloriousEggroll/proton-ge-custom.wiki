This pages describes how to run Warframe with Proton under Arch Linux
Please be sure you are downloading the STEAMPLAY-PROTON branch, not the master branch. You can find it here:
https://github.com/GloriousEggroll/proton-ge-custom/releases


1. Ensure that your graphics drivers are the very latest, see https://github.com/ValveSoftware/Proton/wiki/Requirements for instructions.
2. From the Steam Client go to Steam > Settings > Steam Play, check "Enable Steam Play for all titles" and "Use this tool instead of game-specific selections from Steam" and under "Compatibility tool" select "Proton 3.16-3 Beta" or higher.
3. Install Warframe from Steam. Do not press play or run the game's launcher.
4. You will need to install wine and all of its dependencies, as proton does not come with all of the required packages. Follow instructions here for your distro: https://www.gloriouseggroll.tv/how-to-get-out-of-wine-dependency-hell/
```

7. Run Warframe from Steam (the first time will take a while).


## Important!
The first times you run it, the CPU will be busy compiling shaders and your framerate will drop periodically.
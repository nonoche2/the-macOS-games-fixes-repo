# the-macOS-games-fixes-repo
a centralized list of every known fix and upgrade for native games on macOS

## Selecting an older branch on Steam

- [Garry's Mod](https://www.reddit.com/r/macgaming/comments/1ur57yo/how_to_play_garrys_mod_on_m1_macs/)
- [The Talos Principle](https://www.reddit.com/r/macgaming/comments/1urxo1p/a_fix_for_the_talos_principle/)

## Fixing codesigning issues

Several games won't launch due to codesigning issues:
- [Badland](https://steamcommunity.com/app/269670/discussions/0/570427687922934944/)
- Janosik
- [Brütal Legend](https://www.doublefine.com/games/support/brutal-legend-app-is-damaged-macos)

to fix it, first make sure to have xcode tools installed. In the terminal, type this:   
`xcode-select --install`  
then copy the next line:  
`codesign --force --deep --sign - `  
paste the line without hitting enter.  
in Steam, click the gear icon in the game description and select "manage" > "browse local files", it'll open a Finder window containing the game. Drag and drop the icon into the Terminal window and hit enter. The game will now launch correctly.

## Individual game fixes
- [Asterix & Obelix XXL: Romastered](https://github.com/breckenreed/asterix-obelix-xxl-romastered-macos-patch)
- [DiRT 3 Complete Edition](https://github.com/PipeKnight/dirt3-apple-silicon-launcher): launches the original 32-bit Intel Mac game on Apple silicon with mac32 and Rosetta (macOS 15+).
- [Everspace 1](https://www.reddit.com/r/macgaming/comments/1v587mj/everspace_1_gog_galaxy_macos_native_version_mouse/): fix for the cursor offset
- Omori: [patch for Intel Macs](https://github.com/DaCUtePotato/omori-apple-intel) [patch for Apple Silicon Macs](https://github.com/SnowpMakes/omori-apple-silicon)
- [Black Ops 3](https://github.com/InvoxiPlayGames/BO3MacFix)
- [enable Vulkan for Euro Truck Simulator 2 and American Truck Simulator](https://www.reddit.com/r/macgaming/comments/1nyf4tn/ets2_ats_on_apple_silicon_mac_moltenvk_say/) (much faster than legacy OpenGL)

## Fixing NWJS games

[Games made with NWJS](https://steamdb.info/tech/SDK/NWJS/?min_reviews=100) really are HTML5 games embedded in their own web browser. Some older games will crash at launch and there's an easy fix:
1. In Steam, click the gear icon on the game description and select "Manage" > "Browse local files"
2. In the Finder window that pops up showing the game icon, right click the game icon and select "Display contents"
3. navigate to Contents/Resources/ and find a folder named "app.nw". Copy it.
4. Go to [this page](https://nwjs.io/) and download the "normal" version of NWJS
5. In the Finder, right click on NWJS.app and select "Display contents"
6. navigate to Contents/Resources and paste the app.nw folder you copied earlier
7. open the Terminal and paste this (without hitting enter): `xattr -cr`
8. drag and drop the NWJS.app icon on the Terminal window and hit enter
9. the game should now work. You can rename NWJS.app to the original name of the game and replace it if you want to launch it from Steam.

> [!NOTE]
> If you get an error at launch "Required value 'name' is missing or invalid.", right-click the app and select "Display contents", navigate to Contents/Resources/app.nw and find a file named package.json. Right click it and select "open with TextEdit", add a name between the quotes after `"name" :` and save file. The game should now run.

> [!NOTE]
> Incidentally, this will upgrade Intel 32 & 64 bit apps to Apple Silicon. You can also port Windows games made with NWJS to macOS that way (drop the package.nw file inside Contents/Resources/ instead of the app.nw folder).

## Upgrading game controller support

If you have game controller issues, you can try enabling [compatibility mode](https://www.reddit.com/r/macgaming/comments/1lrt8lh/guide_use_any_controller_on_any_macos_game_macos/) in macOS' game controller settings.

Upgrading SDL2's game controller database:

[Many games use the SDL2 library](https://steamdb.info/tech/SDK/SDL/?os=macos), which allows you to update their controller support. This allows you to use controllers released after a game (like the Sony DualSense)

- [download gamecontrollerdb.txt](https://github.com/mdqinc/SDL_GameControllerDB/blob/master/gamecontrollerdb.txt)
- in Steam, click on the gear icon in the game description and select "Manage" > "Browse local files", it'll open a Finder window where you game is installed
- look for gamecontrollerdb.txt file (it might be located inside the game's application bundle, right click the icon and select "display contents" and navigate to Contents/Resources/) and replace it with the updated version
- if you can't find it, just place the gamecontrollerdb.txt file in the same folder as the application

> [!NOTE]
> Incidentally, many [Mac Source Ports](https://www.macsourceports.com/) use SDL2 but do not have the gamecontrollersdb.txt file, just drop it in the same folder to add controller support!

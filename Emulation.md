## WIP

Configure the path to each emulators or the program launch command if its installed:

<img width="1083" height="314" alt="image" src="https://github.com/user-attachments/assets/bafd2c65-5350-4217-81cb-a1d210ae6446" />

Then select the platform as prefix when adding the game in the sidebar.

Timetracking will still work with emulated games, but take into consideration that most emulators run with native wayland, so in desktops other than KDE it's not supported, as a workaround you can add the environment variable QT_QPA_PLATFORM=xcb it should work with most qt frontend emulators.

Emulators tested:

## RPCS3
- Game path select the eboot bin file, example: `/home/deck/games/BLJM61043/PS3_GAME/USRDIR/EBOOT.BIN`
- RPCS3 also supports by game id: `%RPCS3_GAMEID%:BLJM61043`, additionally also putting `BLJM61043` will work as LVNM will add the rest before launching the game.
- Automatically applies --no-gui to skip the launcher and go straight to the game.

<img width="308" height="445" alt="image" src="https://github.com/user-attachments/assets/6a797ef7-8631-42c5-88a3-a9027d4ddad2" />
<img width="308" height="445" alt="image" src="https://github.com/user-attachments/assets/0d2938b4-c138-4a4d-95fd-ffe310bc2d85" />

## Duckstation
- Game path select the iso of the game.
- Useful arguments you may want to use once the emulator is set up: -fastboot -batch -nogui -resume

## PCSX2
- Game path select the iso of the game.
- Useful arguments you may want to use once the emulator is set up: -fastboot -batch -nogui
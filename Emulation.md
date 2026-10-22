Configure the path to each emulators or the program launch command if its installed:

<img width="950" height="468" alt="2026-10-11_16-34-23" src="https://github.com/user-attachments/assets/24b04089-004e-41e1-a52a-f90b509500bb" />

Then select the platform as prefix when adding the game in the sidebar.

Timetracking will still work with emulated games, but take into consideration that most emulators run with native wayland, you can add the environment variable QT_QPA_PLATFORM=xcb if you want to run it through xwayland it should work with most qt frontend emulators. The log filename is stored by platform + game name, so for multiple discs either use the same name changing the iso path to the new disc if you want to keep the playtime between all discs, or make a new entry with different name if you want the playtime separated by disc.

In the same way linux-rt-upscaler can also work if you launch the emulator as xwayland with the env var QT_QPA_PLATFORM=xcb.

Google cloud sync also works, however you will have to manually select the savedata path for memory cards or specific game, example: /home/deck/.config/PCSX2/memcards/ or /home/deck/.config/rpcs3/dev_hdd0/home/00000001/savedata/NPJB00380-SAVE/. No automatic savedata detection for now.

Normal logic to open the games is emulator.appimage /path/to/game.iso which works with all emulators tested, if some emulator doesn't work feel free to open an issue and I'll manually patch it if possible.

Platforms added: PSX, PS2, PSP, PS3, Switch and PC-98 through RetroArch. If someone wants a new platform feel free open a PR (similar to this [commit](https://github.com/uunniiblog/linux-vn-manager-lvnm/commit/8ce5c97d5e5388dc5f08a0b8ce0758983956c268)) or issue and I'll add it.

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

## PPSSPP
- Game path select the iso of the game.

## PC-98 RetroArch
- Preinstalled in flatpak release.
    - Outside of flatpak needs retroarch and the NP2kai core, can be downloaded from [Linux](https://buildbot.libretro.com/nightly/linux/x86_64/latest/np2kai_libretro.so.zip) or [Windows](https://buildbot.libretro.com/nightly/windows/x86_64/latest/np2kai_libretro.dll.zip) or compiled from https://github.com/AZO234/NP2kai. Configure the fields for windows/linux:
        - Custom RetroArch: C:\...\retroarch.exe
        - Custom NP2kai core: C:\...\np2kai_libretro.dll
        - BIOS/font folder: C:\...\system\np2kai

    - Existing `.cmd` files are passed directly to NP2kai, allowing manual media configuration for unusual games.
    - Selecting the first floppy of a multidisk game automatically detects the other disks with the same name and creates a NP2kai `.cmd` file that mounts the complete set.
    - `.m3u` playlists are read by LVNM and converted into a NP2kai `.cmd` file, since some games need several floppy images mounted at the same time instead of normal playlist disk swapping.
    - Selecting a hard disk image automatically attaches an unambiguous CD image from the same folder. Selecting a CD image similarly looks for a companion hard disk or boot floppy set.
    - Generated `.cmd` files are saved in `~/.local/share/lvnm/emulation/pc98/media/`. They contain absolute paths to the original game images and are recreated when needed; the original files are not modified.
    - If several possible hard disks, CDs, or floppy sets are found, LVNM asks for a manually created `.cmd`. CD installation itself may still need to be completed interactively inside the emulated PC-98.
    - For PC-98 games using the bundled Flatpak backend, controller input is configured in RetroArch's F1 menu. Any controller should be assigned to Port 1 automatically. In **Quick Menu -> Core Options**, set **Joypad D-pad to Mouse/Keyboard/Joypad Mapping** to either **Arrows** (This mode maps Start button to enter) or **Mouse**. The default, **OFF**, leaves the D-pad and face buttons inactive in NP2kai even when RetroArch detects the controller. The right stick has its own **S2M (Joypad Analog Stick to Mouse) Mapping** option.
    - To change keybinds go to RetroArch's F1 (L3+R3 in controller) menu and go back to the main menu with backspace, go to **Settings** -> **Input** -> **RetroPad Binds** and assing the binds to the controller in your port, most likely Port 1.
    - To enable keyboard overlay Settings > on screen display > display overlay is on. Then go to Settings > input > hotkeys > keyboard overlay (toggle) and keybind it to a key.
## Development: Planning

#### Emulators

- [ ] [Ryujinx](https://ryujinx.org/download/) support (alt Switch emulator that can run 32bit games, unlike Yuzu). I planned to have it working in v1.8.x but Ryujinx can't be run via spawning a child process. I've submitted a [bug report](https://github.com/Ryujinx/Ryujinx/issues/1106) to the Ryujinx devs so hopefully they will have a fix soon.
- [ ] Built-in support for em-fceux, a javascript port of fceux as the default emulator for nes. Currently em-fceux is missing a critical features, the ability to export save states to a file for use on other devices. I've been in contact with the developer, hopefully this feature will be implemented soon!
- [ ] install emulators in Nostlan

#### App UI

- [ ] update emulators via Nostlan's emulator menu
- [ ] show game wiki pages in the `manuals` section of the open box menus
- [ ] better region support for Europe and Japan: UI translations and improvements to Nostlan's game art databases

#### User Experience

- [ ] when an emulator app is not found Nostlan will prompt the user for the location of the app or if Nostlan should download and install it automatically
- [ ] users will be able to manually identify games by searching through Nostlan's game databases and then Nostlan will load cover art for that game
- [ ] Users will be able to identify game mods that aren't found in Nostlan's game databases. Mod boxes will have the original game art with the mod's title on a label sticker.
- [ ] precise game identification for Nintendo DS games
- [ ] precise Wii/Gamecube/VC game identification using `Dolphin.exe` and robotjs to get the game id values directly from the main ui's game table
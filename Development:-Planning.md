## Development: Planning

#### Emulators

- [x] [Ryujinx](https://ryujinx.org/download/) support [v1.10]
- [ ] install emulators in Nostlan
- [ ] Built-in support for em-fceux, a javascript port of fceux as the default emulator for nes. Currently em-fceux is missing a critical features, the ability to export save states to a file for use on other devices. I've been in contact with the developer, hopefully this feature will be implemented soon!

#### App UI

- [x] show game wiki pages in the `manuals` section of the open box menus
- [x] better region support for Europe and Japan [v1.11]
- [ ] UI translations and improvements to Nostlan's game art databases

#### User Experience

- [ ] when an emulator app is not found Nostlan will prompt the user for the location of the app or if Nostlan should download and install it automatically
- [ ] users will be able to manually identify games by searching through Nostlan's game databases and then Nostlan will load cover art for that game
- [ ] Users will be able to identify game mods that aren't found in Nostlan's game databases. Mod boxes will have the original game art with the mod's title on a label sticker.
- [ ] precise game identification for Nintendo DS games using game id by scanning console after game launch
- [ ] precise Wii/Gamecube/VC game identification using `Dolphin.exe` and robotjs to get the game id values directly from the main ui's game table (experimental idea, might not work)
- [ ] image search feature that would allow users to add cover art without having to use their web browser, download images, rename them, and move them to the game's imgdir.
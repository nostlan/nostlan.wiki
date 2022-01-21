## Development Roadmap

### Emulator and System Support

- [x] [v1.10] [Ryujinx](https://ryujinx.org/download/) support
- [x] [v1.15] install emulators in Nostlan
- [x] [v1.16] Built-in support for em-fceux, a javascript port of fceux an NES emulator
- [x] [v1.18] rewrite contro-ui to support multiple controllers
- [x] [1.20] Ryujinx cloud/backup save sync support

- [ ] [IN_PROGRESS] create an extension protocol that will let users add support for other system's game libraries and emulators
- [ ] [IN_PROGRESS] Built-in support for IodineGBA, a javascript GameBoy Advance emulator
- [ ] Built-in support for jsSMS, a javascript Sega Master System emulator
- [ ] [DELAYED] two player support in em-fceux (waiting on em-fceux developer tsone to add support for this)

### App UI

- [x] [v1.10] show game wiki pages in the `manuals` section of the open box menus
- [x] [v1.11] better region support for Europe and Japan
- [x] [v1.15] change UI language
- [x] [v1.23] UI translations for Spanish, German, Dutch, and Hebrew

- [ ] proper UI translations for Russian (50% complete) and Japanese (0%)
- [ ] region based improvements to Nostlan's game art database searching

### User Experience

- [x] [v1.16] when an emulator app is not found Nostlan will prompt the user for the location of the app or if Nostlan should download and install it automatically
- [x] [1.21] edit menu with skeuomorphic labels that lets users manually identify games by searching through Nostlan's game databases and then Nostlan will load cover art for that game. Will also enable users to identify game mods that aren't found in Nostlan's game databases. Mod boxes will have the original game art with the mod's title on a label sticker.
- [x] [1.21] image search feature that would allow users to add cover art without having to use their web browser, download images, rename them, and move them to the game's image folder

- [ ] add ability to drag and drop games into the game library to import them

### Other ideas

- [ ] precise game identification for Nintendo DS games using game id by scanning console after game launch
- [ ] precise Wii/Gamecube/VC game identification using `Dolphin.exe` and robotjs to get the game id values directly from the main ui's game table (experimental idea, might not work)
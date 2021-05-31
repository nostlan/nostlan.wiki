### **[Download Nostlan for _FREE_](https://github.com/quinton-ashley/nostlan/releases)** and if you enjoy the app, [support the development of Nostlan on Patreon!](https://www.patreon.com/nostlan)

Join the [Discord](https://discord.gg/cT2yNC6) or contact me by email <qashto@gmail.com>. This update log covers changes made for v1.21x. [Unfamiliar with Nostlan?](https://github.com/quinton-ashley/nostlan/blob/master/README.md)

## Roadmap to Nostlan v2.0 <a href="https://github.com/quinton-ashley/nostlan/releases"><img src="https://raw.githubusercontent.com/quinton-ashley/nostlan/master/views/img/icon-sm.png" width=24px height=24px></a>

Over the past few months some major milestones have been achieved towards the release of Nostlan version 2.0. These features make Nostlan so much easier to use!

- [x] [v1.15] install any supported emulator app using Nostlan
- [x] [v1.21] edit your game library databases via the handwritten label UI
- [x] [v1.21] download game images using the in-app web broswer
- [ ] If Nostlan gets 10 Patreon supporters there will be an update to Nostlan that will enable FASTER batch image DOWNLOADS that will run in parallel instead of downloading images one at a time. Free tier users will get a 2x increase, patreon member's speed will be 8x or more.
- [ ] If Nostlan gets 25 Patreon supporters, users will be able to DRAG and DROP games to import them into their game libraries.
- [ ] If Nostlan gets 40 Patreon supporters, users will be able to use Nostlan to download games from the internet directly into your game libraries (to be clear Nostlan will not store any links to download game roms, this feature will be similar to the image browser download feature).

Being [Patreon](https://www.patreon.com/nostlan) member isn't just about gaining access to [premium features](#premium-features), you'll also support the development of additional features that will be available to everyone.

## Built-in Image Browser (literally game changing)

In the _super rare_ event 😜 Nostlan doesn't ✨ auto-magically ✨ find high quality images for one of your games, this feature enables you to download images right within Nostlan using an in-app web browser!

All it takes is three steps! 😮 First select the type of image you want to download (front of the cover, full cover, front of the box, disc, etc.) and Nostlan will do a search for it (on DuckDuckGo) using the game's title and image type you specified. You can also edit the search terms and do another search if necessary. When you find an image you like click on it and then click the download button. Nostlan will download the image right into game's image folder. 🤯 

For now the image must be actually clicked on for Nostlan to work its magic, not swiped into view using the arrow keys. Also note that game box images take priority over cover images when the game boxes are rendered. The fact that a web browser can be run inside Nostlan like this is possible because Nostlan is an Electron ⚛️ app. Electron is built on top of Chromium, a web browser. I thought I might as well take advantage of it with some game changing features like this one, which is not available on any other game launcher!

To open the game's image folder, press the button labelled `ImgDir` (Image directory) on the edit menu.

## Label Maker

Users can now manually identify any mis-identified or unidentified games by selecting the game box and going to the edit menu. The user will then be able to edit handwritten labels on the game. The labels have autocomplete suggestions from Nostlan's game databases. When a suggestion is selected Nostlan will update your games library database file and will try to download images for that game.

## Open Box Menus Completed

This update adds open box menus I made for the Nintendo 3DS and PS3. Now every supported system in Nostlan now has an [open box menu](https://github.com/quinton-ashley/nostlan-img)! Also the open box menu is now preloaded during the game library loading sequence, so there is way less loading delay when opening game boxes.

## Changelog

Thanks to the Nostlan community's feedback and issue reporting on [Discord](https://discord.gg/cT2yNC6) and Github, many fixes and improvements to Nostlan have been made since January.

- mouse navigation improved, you can now click outside of a menu to go back
- support for changes made to MAME
- support for Xenia's new command line args
- the default emulator for switch is now Ryujinx
- the default emulator for ds is now melonDS
- app builds are now available for new Apple ARM chip Macs (not tested)
- consolidation of user preferences files

## Premium Features

[Patreon](https://www.patreon.com/nostlan) supporters get premium features for as little as \$1 a month!

- [backup/sync game saves to the cloud or local storage device](https://github.com/quinton-ashley/nostlan/wiki/Backup-Saves-and-Cloud-Save-Syncing)
- [unlock alternate UI theme color palettes](https://github.com/quinton-ashley/nostlan/wiki/Change-Theme)
- [custom UI theming, lets you change the intro loading screens and make your own color palettes](https://github.com/quinton-ashley/nostlan/wiki/Custom-Themes)
- once the 10 patreon supporter goal is reached, batch image downloads for patrons will be at least 8x faster

Even though I decided to make this project open source and FREE to use, it still took a lot of work and a long time to develop. If you appreciate my work so far and will continue to use the app please support its development. Thank you!

## Coming Soon TM

- UI translations for Russian (50% complete) and Japanese (0% complete), if you'd like to help with other languages let me know!
- after v2.0 is released I'm going to make a lot of video tutorials and promos showing off the app. My goal is to have 50 Patreon supporters after v2.0 is released.
- support for more [javascript based emulators](https://www.cambus.net/emulators-written-in-javascript/) in Nostlan
- an extension protocol that will let users add support for other system's game libraries and emulators
- support for the Xbox 360 arcade game library

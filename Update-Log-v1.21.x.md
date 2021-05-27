This update log covers changes made for v1.21x. Unfamiliar with Nostlan? [Read a summary of its features and look at screenshots on the home page of this repo.](https://github.com/quinton-ashley/nostlan/blob/master/README.md)

### **_[Download Nostlan for free](https://github.com/quinton-ashley/nostlan/releases)_** and if you enjoy the app [please make a contribution](https://www.paypal.me/qashto/20), any amount is appreciated. [Support the development of Nostlan on patreon](https://www.patreon.com/nostlan) to gain access to premium features!

Join the [Nostlan community Discord server](https://discord.gg/cT2yNC6) or contact me by email <qashto@gmail.com>

## Update Summary for [v1.21.x](https://github.com/quinton-ashley/nostlan/releases)

This is a BIG update to Nostlan with two shiny new features!

## Built-in Image Browser

In the event Nostlan doesn't automatically find high quality images of one of your game's cover/box, users can now download image assets right within Nostlan using an in-app web browser. This is possible because Nostlan is an Electron app meaning it's built on top of Chromium, a web browser. All it takes is three steps: click on an image, click the download button, select the type of image (front cover, back cover, etc.) and Nostlan will do the rest!

Nostlan will download the image file right into game's image folder and renames the file to the type of image you specified. For now the image must be actually clicked on for Nostlan to work its magic, not selected using arrow keys. I will work on making that possible in the future.

## Label Maker

Before using the image browser to download images, users should first try manually identifying any mis-identified or unidentified games by selecting the game and going to the edit menu. The user will then be able to edit handwritten labels on the game. The labels have autocomplete suggestions from Nostlan's game databases. (BETA testers: I will make a sticker to indicate which games are unidentified before the release of this update. For now assume all games without cover images are unidentified.)

## Open Box Menus Finished!

This update adds open box menus I made for the Nintendo 3DS and PS3. Now every supported system in Nostlan now has an [open box menu](https://github.com/quinton-ashley/nostlan-img)!

## Changelog

- the open box menu is now preloaded during the game library loading sequence, so there is way less loading delay when opening game boxes
- support for changes made to MAME and Xenia
- the default emulator for switch is now Ryujinx
- the default emulator for ds is now melonDS
- app builds now available for new Apple ARM chip Macs (not tested)
- consolidation of the user preferences files

## Road to Version 2.0

After I get to a point where I feel like Nostlan is really good and easy to use I will do a big v2.0 release! Over the past few months I've achieved major milestones towards this goal.

[x] [1.15] auto-install capability for every emulator app on every supported OS  
[x] [1.21] handwritten label UI for editing the user's game databases  
[x] [1.21] in-app browser for finding game image assets  
[ ] drag and drop game importing

To make sure these features keep working more frequent maintenance and updates to Nostlan is required. If I could get 30 patreon supporters and the emulation community showed enough interest in Nostlan, I could make updates to Nostlan more frequently.

## Support the Development of Nostlan!

[Patreon](https://www.patreon.com/nostlan) supporters get premium features for only \$1 a month!

- [backup/sync game saves to the cloud or local storage device](https://github.com/quinton-ashley/nostlan/wiki/Backup-Saves-and-Cloud-Save-Syncing)
- [unlock alternate UI theme color palettes](https://github.com/quinton-ashley/nostlan/wiki/Change-Theme)
- [custom UI theming, lets you change the intro loading screens and make your own color palettes](https://github.com/quinton-ashley/nostlan/wiki/Custom-Themes)

Even though I decided to make this project open source and free to use, it still took a lot of work and a long time to develop. If you appreciate my work so far and will continue to use the app please support its development. Thank you!

## Coming Soon

- drag and drop game importing
- full UI translations for Russian (50% complete), Spanish (0% complete), and Japanese (0% complete), if you'd like to help with other languages let me know!
- an extension protocol that will let users add support for other system's game libraries and emulators
- after v2.0 is released I'm going to make a lot of video tutorials and promos showing off the app. My goal is to have 200 Patreon supporters!
- support for more [javascript based emulators](https://www.cambus.net/emulators-written-in-javascript/) in Nostlan
- support for the Xbox 360 arcade game library

## Dev Plans

I'm going to rebuild Nostlan from the ground up in React using the Pug to JSX transpilation plugin for React. <https://github.com/pugjs/babel-plugin-transform-react-pug>

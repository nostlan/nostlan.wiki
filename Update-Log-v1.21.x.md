This update log covers changes made for v1.21x. Unfamiliar with Nostlan? [Read a summary of its features and look at screenshots on the home page of this repo.](https://github.com/quinton-ashley/nostlan/blob/master/README.md)

### **_[Download Nostlan for free](https://github.com/quinton-ashley/nostlan/releases)_** and if you enjoy the app [please make a contribution](https://www.paypal.me/qashto/20), any amount is appreciated. [Support the development of Nostlan on patreon](https://www.patreon.com/nostlan) to gain access to premium features!

Join the [Nostlan community Discord server](https://discord.gg/cT2yNC6) or contact me by email <qashto@gmail.com>

## Update Summary for [v1.21.x](https://github.com/quinton-ashley/nostlan/releases)

This is a BIG update to Nostlan with two shiny new features!

In the event Nostlan doesn't automatically find high quality images of one of your game's cover/box, users can now download image assets right within Nostlan using an in-app web browser. This is possible because Nostlan is an Electron app meaning it's built on top of Chromium, a web browser. All it takes is three steps: click on an image, click the download button, select the type of image (front cover, back cover, etc.) and Nostlan will do the rest! Nostlan will download the image file right into game's image folder and renames the file to the type of image.

For now the image must be actually clicked on for Nostlan to work its magic, not selected using arrow keys. I will work on making that possible in the future.

Before using the image downloader users should first try manually identifying any mis-identified or unidentified games by selecting the game and going to the edit menu. The user will then be able to edit handwritten labels on the game. The labels have autocomplete suggestions from Nostlan's game databases.

## Open Box Menus Finished!

Every supported system in Nostlan now has an [open box menu](https://github.com/quinton-ashley/nostlan-img)!

## Changelog

- the open box menu is now preloaded during the game library loading sequence so there is way less loading delay when opening any game boxes
- made open box mode images for the Nintendo 3DS and PS3
- added support for the latest versions of MAME on macOS, Linux, and Windows

## Coming Soon

- an extension protocol that will let users add support for other system's game libraries and emulators
- full UI translations for Russian, Spanish, and Japanese
- adding more javascript based emulators to Nostlan <https://www.cambus.net/emulators-written-in-javascript/>

## Support the Development of Nostlan!

[Patreon](https://www.patreon.com/nostlan) supporters get premium features for only \$1 a month!

- [backup/sync game saves to the cloud or local storage device](https://github.com/quinton-ashley/nostlan/wiki/Backup-Saves-and-Cloud-Save-Syncing)
- [unlock alternate UI theme color palettes](https://github.com/quinton-ashley/nostlan/wiki/Change-Theme)
- [custom UI theming, lets you change the intro loading screens and make your own color palettes](https://github.com/quinton-ashley/nostlan/wiki/Custom-Themes)

Even though I decided to make this project open source and free to use, it still took a lot of work and a long time to develop. If you appreciate my work so far and will continue to use the app please support its development. Thank you!

Features that might be offered in the future:

- support for your PC game libraries! (Origin, Steam, Epic Games, etc.)

For the past two years I've spent way too much time developing Nostlan. I'm really happy with the progress I've made but I'd be able to work on it a lot more if I felt like the community was interested in it. Even 50 supporters would be huge for me! After I get to a point where I feel like I can do a big v2.0 release, I'm going to make a lot of video tutorials that walk people through the setup process. My goal is to have 200 Patreon supporters!

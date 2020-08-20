# Game Identification

Nostlan can identify most games automatically by scanning your game library. If it fails to identify a game you'll have to identify it manually.

## Manually Identifying Games

If Nostlan has trouble matching by game file name, take a look at `emu/{sys}/{sys}GameLibScanLog.txt`, the game identification log text file. Use this file to find out which game files are unidentifiable and which games matched incorrectly. You can look at the database files Nostlan uses on this Github repo, they're in the [db folder](https://github.com/quinton-ashley/nostlan/tree/master/db). Use "command+f" to search for a game in a database. Give these files the proper game title or game ID and Nostlan will be able to find matches in its game databases. I will implement an easier way to do this through Nostlan's UI in the future.

    file:   Donkey Kong Country Tropical Freeze [ARKE01]
    match:  Donkey Kong Country: Tropical Freeze

If your game was matched correctly in the database but the cover art is wrong [email me](mailto:qashto@gmail.com) and let me know!

### Missing Cover Art

Nostlan should be able to get nearly all of your game images. If Nostlan can't find images for a game you can put cover art in the game's image folder.  Simply open the game box and click on the game media and you'll see the option `ImgDir` come up on the nav, click this to easily open the game's image folder `emu/{sys}/images/{game id}`.  Use these [image names](https://github.com/quinton-ashley/nostlan/wiki/Image-Names-to-use-for-Game-Art).

## Coming soon

In the future I will implement an easier way to add game art that would allow users to search for images right within Nostlan and add those images without having to use their web browser, download an image, rename it, and move it to the game's image folder.

## How does Nostlan auto-identify games?

I'm always trying to make the identification process better. Nostlan can use several methods to identify games.

## Identification by File Name

If Nostlan can't find a game using more accurate methods it will try to identify it by the file name.  Matching by file name is really unreliable unless your file name has close to the exact title of the game or the game's ID in the file name.

## Identification by Hashing (crc, md5, sha)

For some system's game libraries, Nostlan can exactly identify games by hashing the game and checking for matches in the database.  This is made possible by using the hashes from the databases that retroarch uses.

## Identification by Game ID (found inside the game file)

When running a game with some emulators, they log to the console the game id from the file's header.  When the identification process is happening Nostlan runs the game until it sees the ID in the console then closes the game and matches based on the ID.  This happens in less than a second on most emulators.

## Info about the Switch Database

Since the switch is a current gen console there is not a complete database of the game's title ID's yet.  GamesTDB uses the publishing ID that is physically printed on the cartridges.  Unfortunately this ID doesn't appear in the game's files.  In the game's header it uses a much longer title ID, this is the `tid` in the database.

#### Related Topics:

- [Image Names to use for Game Art](https://github.com/quinton-ashley/nostlan/wiki/Image-Names-to-use-for-Game-Art)
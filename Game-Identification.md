Nostlan can automatically identify most games.

But if it fails, Nostlan makes it easy to identify games manually.

## Manually Identifying Games

Each unidentified game in your game library will be displayed in game case with hand written labels on it.

To manually identify any misidentified or unidentified games, first, select a game box, go to the edit menu, click on the title label, and then start typing. You'll see autocomplete suggestions from Nostlan's databases.

When you click on a suggestion, Nostlan will try to auto-download images for that game.

[Watch this quick demo!](https://raw.githubusercontent.com/quinton-ashley/nostlan-screenshots/main/unidentified.mov)

| unidentified game | searching for images | success! |
| --- | --- | --- |
|![](https://raw.githubusercontent.com/quinton-ashley/nostlan-screenshots/main/editSelect_unidentified.jpg) | ![](https://raw.githubusercontent.com/quinton-ashley/nostlan-screenshots/main/editSelect_searching.jpg) | ![](https://raw.githubusercontent.com/quinton-ashley/nostlan-screenshots/main/editSelect_success.jpg) |
| If a game is not identified by Nostlan, the game ID label says "UNIDENTIFIED". | After identifying the game, the ID label will turn blue and show the game ID. Nostlan will try to find cover art images. | Success! Cover and disc art was found by Nostlan! |

Note that some games are indeed unidentifiable, aka not found in Nostlan's database, such as mods/hacks and obscure titles.

## Built-in Image Browser

Sometimes Nostlan will correctly identify a game, but is simply unable to automatically download high quality images for it. With other launchers it can be a hassle to rectify this, but Nostlan's built-in webview can download assets right to a game's image folder. It's literally game changing!

[Watch this quick demo!](https://raw.githubusercontent.com/quinton-ashley/nostlan-screenshots/main/imageBrowser1.mov)

First select the type of image you want to download (front of the cover, full cover, front of the box, disc, etc.) and Nostlan will do a search for it (on DuckDuckGo) using the game's title and image type you specified. You can also edit the search terms and do another search if necessary. When you find an image you like click on it and then click the download button.

For now the image must be actually clicked on for Nostlan to work its magic, not swiped into view using the arrow keys. Also note that box images take priority over cover images when game boxes are rendered.

This feature is exclusive to Nostlan!

## Manual Management of Game Images

Select a game in Nostlan, press the "Edit" nav button, then press "ImgDir" (Image directory) nav button. This will open the game's image folder `emu/{sys}/images/{game id}`.

Use these [image names](https://github.com/quinton-ashley/nostlan/wiki/Image-Names-to-use-for-Game-Art).

## How does Nostlan Auto-Identify Games?

Nostlan uses several methods to identify games, since it can be tough to match a game file's title to it's official title in Nostlan's database.

For some system's game libraries, Nostlan can exactly identify games by hashing the game and checking for matches in the database. This is made possible by using the hashes from the databases that retroarch uses.

When running a game with some emulators, they log to the console the game id from the file's header. When the identification process is happening Nostlan runs the game until it sees the ID in the console then closes the game and matches based on the ID.

## Info about the Switch Database

Since Switch games are still being released, the database isn't complete yet. Always use the latest version of Nostlan to stay up to date.

GamesTDB uses the publishing ID that is physically printed on the cartridges. Unfortunately this ID doesn't appear in the game's files. In the game's header it uses a much longer title ID, this is the `tid` in the switch database used to identify game files.

#### Related Topics:

- [Image Names to use for Game Art](https://github.com/quinton-ashley/nostlan/wiki/Image-Names-to-use-for-Game-Art)
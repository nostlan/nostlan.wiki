# Image File Naming

| Name          | Description                                                     |
| ------------- | --------------------------------------------------------------- |
| `box`         | the front of the box                                            |
| `boxSide`     | the side of the box                                             |
| `boxBack`     | the back of the box                                             |
| `boxOpen`     | the inside of the box                                           |
| `boxOpenMask` | clips inside of the box                                         |
| `cart`        | the front of the game's (first) cartridge                       |
| `coverFull`   | the entire cover sleeve                                         |
| `cover`       | the front cover or front facing portion of the cover sleeve     |
| `coverSide`   | the spine of the cover sleeve                                   |
| `coverBack`   | the back cover or back facing portion of the cover sleeve       |
| `inlay`       | reverse side of the full cover or back cover, viewed inside box |
| `inlay2`      | reverse side of the front cover, viewed inside box              |
| `disc`        | the front of the game's (first) disc                            |
| `disc2`       | the front of the game's (second) disc                           |
| `manual`      | the front of the game's manual                                  |
| `memory`      | the front of a memory card                                      |
| `memoryBack`  | the back of a memory card                                       |
| `promo`       | a promotional insert included in the game box                   |

# Data Structures

Nostlan uses JSON files to store data.

## Game

In Nostlan's game database each game has the following properties:

- `id` is either the official id or crc hash of the game
- `name` the official name of the game, subtitles are delineated using a colon
- `region` some databases include region
- `img` an object with `"imgFileName": "url"` pairs

Example:

```json
{
 "id": "G8ME01",
 "title": "Paper Mario: The Thousand-Year Door"
}
```

## Texture Pack

> Not implemented yet.

- `authors` usernames or real names of the author(s)
- `name` should be short and simple, such as "UHD" or "Blue Edition"
- `png` and `dds` link(s) to direct download the pack
- `pngRP` and `ddsRP` link(s) to resource pack for Dolphin
- `url` link(s) to the relevant forum post or readme
- `version` the semantic version of the pack
- `rate` the pack's rating 1-10
- `patron` donation link(s) to the author(s) of pack

## System

- `name` the short name for the system
- `fullName` the full name for the system
- `emus` array of emu ids of emulator that can play games made for this system
- `mediaType` can be 'disc', `pcb' (printed circuit board), or 'cart' (cartridge)
- `gameExts` array of file type extensions commonly used for games made for this system
- `gameFolders` boolean for whether games for this system are typically stored in folders

## Emulator

- `name` the official full name of the emulator, can have capital letters and spaces
- `sys` the system id of the system this emulator is associated with
- `site` the official website for the app
- `patreon` the app developer's Patreon page
- `gamesDir` the default games folder (if the emulator has one) relative to the folder the app is in
- `imagesDir` the default image folder (if the emulator has one) relative to the folder the app is in
- `jsEmu` a boolean signifying if the emulator is a jsEmu (false by default)
- `latestVersion` the latest version number of the app
- `dev` a boolean for running the app in developer mode or not (if possible) (false by default)
- `mute` a boolean for whether the app should run with sound or not (if possible) (false by default)
- `volume` a number 0-100 representing the emulated sound output volume
- `keyboard` custom key mappings (more info will be added soon)

The following properties of emu objects must be objects with OS property names: 'linux', 'mac', or 'win'

- `app` string with the app path
- `appDirs` array with the default directories the application could be installed to
- `appRegex` a Regular Expression that can match the name of the emulator app
- `cmd` the command line arguments needed to run the app

This property has an object with OS + architecture property names: 'linux-x64', 'mac-x64', 'mac-arm64', or 'win-x64'

- `install` 'prereq', 'jsEmu', 'installer', 'portable', 'standalone'

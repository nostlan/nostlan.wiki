# Development Info

I loved using Electron to make Nostlan. I highly recommend it to developers interested in creating desktop apps with node.js. Nostlan is written in Javascript, Pug, HTML and CSS.

I made Nostlan's UI library, [contro-ui](https://github.com/nostlan/contro-ui), open source.

## Contributing to Nostlan

Email me <mailto:qashto@gmail.com> if you want to collaborate on this project.

## Game Databases

Game entries are structured like this:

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

## Texture Packs

> Currently un-implemented

- `authors` usernames or real names of the author(s)
- `name` should be short and simple, such as "UHD" or "Blue Edition"
- `png` and `dds` link(s) to direct download the pack
- `pngRP` and `ddsRP` link(s) to resource pack for Dolphin
- `url` link(s) to the relevant forum post or readme
- `version` the semantic version of the pack
- `rate` the pack's rating 1-10
- `patron` donation link(s) to the author(s) of pack

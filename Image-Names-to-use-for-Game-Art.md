### Image Types

- `box` the front of the box
- `boxSide` the side of the box
- `boxBack` the back of the box
- `boxOpen` the inside of the game's box
- `boxOpenMask` parts of the game's box, such as manual clips, that should appear above the game media, manual, and memory card
- `cart` the front of the game's (first) cartridge
- `coverFull` the entire cover sleeve, no box
- `cover` the front facing portion of the cover sleeve, no box
- `coverSide` the side facing portion of the cover sleeve, no box
- `coverBack` the side facing portion of the cover sleeve, no box
- `inlay` reverse side of the full cover or back cover, viewed through translucent game boxes
- `disc` the front of the game's (first) disc
- `manual` the front of the game's manual
- `memory` the front of a memory card
- `memoryBack` the back of a memory card
- `promo` a promotional insert included in the game box

Images can be `.png` or `.jpg`. Put your images in `emu/{sys}/images/{game.id}`. You can access this folder for a specific game by opening the game's box in Nostlan (click on it twice) and then clicking on "ImgDir" in the bottom left navbar. Front cover box art is prioritized in this order: `box` > `coverFull` > `cover`.
You can choose where Nostlan should download images to. You can also put your games within that folder structure. If you want to keep your games elsewhere that's fine too, Nostlan will ask for their location later. On every startup, Nostlan will check your `~/Downloads` folder to try to automatically import games from there.

## Windows

On Windows, Nostlan will look for emulators in their default install location, if they have one. When possible, Nostlan installs emulators in their respective `~/Nostlan/{system}/{emulator}` folder. Don't put your games in `Program Files` folders because Nostlan won't be able to access them.

```
📁 ~/Nostlan
└─┬ 📁 switch (system folder)
  ├─┬ 📁 ryujinx (emulator folder)
  │ └── 🎮 Ryujinx.exe
  ├─┬ 📁 games
  │ └── 💿 Super Mario Odyssey.nsp
  └─┬ 📁 images
    └──┬ 📁 AAACA (the game id)
		   ├── 🖼 cover.png (front cover)
       └── 🖼 cart.png (cartridge)
```

## macOS

On macOS, Nostlan will install emulator apps in your `/Applications` folder.

```
📁 ~/Nostlan
└─┬ 📁 switch (system folder)
  ├─┬ 📁 games
  │ └── 💿 Super Mario Odyssey.nsp
  └─┬ 📁 images
    └──┬ 📁 AAACA (the game id)
       └── 🖼 box.png (front of the box)
```

## Linux

On Linux, Nostlan will look for emulator apps in their default install locations. When possible, Nostlan will install emulators in their respective `~/Nostlan/{system}/{emulator}` folder.

```
📁 ~/Nostlan
└─┬ 📁 switch (system folder)
  ├─┬ 📁 ryujinx (emulator folder)
  │ └── 🎮 Ryujinx.AppImage
  ├─┬ 📁 games
  │ └── 💿 Super Mario Odyssey.nsp
  └─┬ 📁 images
    └──┬ 📁 AAACA (the game id)
       └── 🖼 box.png (front of the box)
```

## Nostlan File Structure

Nostlan was designed to OPTIONALLY use this template file structure. The default game library for every system will be its `games` folder. As an exception, Nostlan will default to the internal game library of emulators that store games in file structures meant to mimic the system being emulated. For example, RPCS3 has an internal game library that will be located at `emu/ps3/rpcs3/dev_hdd0/game`.

    📁 ~/Nostlan
    ├─┬ 📁 arcade
    │ ├─┬ 📁 mame
    │ │ └── 🎮 mame64.exe
    │ └─┬ 📁 games
    │   ├── 💿 1942.zip
    │   └── 💿 spang.zip
    ├─┬ 📁 ds
    │ ├─┬ 📁 melonds
    │ │ └── 🎮 melonDS.exe
    │ └─┬ 📁 games
    │   ├── 💿 Mario & Luigi - Partners in Time.nds
    │   └── 💿 Mario & Luigi - Partners in Time.sav
    ├─┬ 📁 gba
    │ ├─┬ 📁 mgba
    │ │ └── 🎮 mGBA.exe
    │ └─┬ 📁 games
    │   ├── 💿 Mario & Luigi - Superstar Saga.gba
    │   └── 💿 Mario & Luigi - Superstar Saga.sav
    ├─┬ 📁 n3ds
    │ ├─┬ 📁 citra
    │ │ └─┬ 📁 nightly-mingw
    │ │   └── 🎮 citra-qt.exe
    │ └─┬ 📁 games
    │   └── 💿 Super Mario 3D Land.3ds
    ├─┬ 📁 nostlan
    │ └── 📁 themes
    ├─┬ 📁 ps2
    │ ├─┬ 📁 pcsx2
    │ │ └── 🎮 pcsx2.exe
    │ └─┬ 📁 games
    │   └── 💿 Bully.iso
    ├─┬ 📁 ps3
    │ └─┬ 📁 rpcs3
    │   ├─┬ 📁 dev_hdd0
    │   │ └─┬ 📁 game
    │   │   ├── 💿 BLES00760/USRDIR/EBOOT.BIN
    │   │   └── 💿 BLUS30591/USRDIR/EBOOT.BIN
    │   └── 🎮 rpcs3.exe
    ├─┬ 📁 snes
    │ ├─┬ 📁 bsnes
    │ │ └── 🎮 bsnes.exe
    │ └─┬ 📁 games
    │   └── 💿 Super Mario World.sfc
    ├─┬ 📁 switch
    │ ├── 📁 yuzu
    │ └─┬ 📁 games
    │ 	└── 💿 Super Mario Odyssey.xci
    ├─┬ 📁 wii
    │ ├─┬ 📁 dolphin
    │ │ ├── 📁 User
    │ │ ├── 📄 portable.txt
    │ │ └── 🎮 Dolphin.exe
    │ └─┬ 📁 games
    │   ├── 💿 Super Mario Sunshine.gcz
    │   ├── 💿 Super Smash Bros Melee.iso
    │   └── 💿 sm64.wad
    ├─┬ 📁 wiiu
    │ ├─┬ 📁 cemu
    │ │ └── 🎮 Cemu.exe
    │ └─┬ 📁 games
    │   └── 💿 Mario Kart 8/code/Turbo.rpx
    └─┬ 📁 xbox360
      ├─┬ 📁 xenia
      │ └── 🎮 xenia.exe
      └─┬ 📁 games
      	├── 💿 Halo 4 (disc a).iso
      	└── 💿 Halo 4 (disc b).iso


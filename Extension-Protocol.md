This extensions protocol is NOT implemented yet.

The emu object has the following properties:

- `name` the official full name of the emulator that can have capital letters and spaces
- `sys` the system id, should be all lowercase with no spaces
- `site`
- `patreon`
- `gamesDir`
- `imagesDir`
- `jsEmu`
- `latestVersion`
- `dev`
- `mute`
- `volume`
- `keyboard`

The following properties of emu objects must be objects with OS property names: 'linux', 'mac', or 'win'

- `app` string with the app path
- `appDirs` array with the default directories the application could be installed to
- `appRegex` a Regular Expression that can match the name of the emulator app
- `cmd` the command line arguments needed to run the app

This property have an object with OS + architecture property names: 'linux-x64', 'mac-x64', 'mac-arm64', or 'win-x64'

- `install` 'prereq', 'jsEmu', 'installer', 'portable', 'standalone'
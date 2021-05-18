## Installing Dependencies
### On Linux
(Can also be installed with pacman)
- `sudo apt install libcurl4-nss-dev` (libcurl)
- `sudo apt install libgtk-3-0` (GTK+ 3 runtime library)
- `sudo apt install libgtk-3-dev` (GTK+ 3 development library)

### On macOS
(Can be installed with Homebrew)
- `brew install curl` (libcurl)
- `brew install gtk+3` (GTK+ 3)
## Building
A makefile is included and is ready-to-use. To compile, use make followed by your OS. Available platforms:
### Linux
- `make linux` for 64-bit Linux
- `make linuxd` for 64-bit Linux (debug build)
### macOS
- `make mac` for Intel-based Macs
- `make macd` for Intel-based Macs (debug build)
- `make macapp` for Intel-based Macs (.app executable, GUI mode only)
- `make macARM` for ARM-based Macs

Builds will be placed in the `bin/` directory. You can remove it and all builds with `make clean`. 
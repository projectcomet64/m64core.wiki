## Dependencies
This guide has been tested on Ubuntu 20.04 only. *Dependencies may change per distribution or OS.*

**Ubuntu**
```
$ sudo apt install qt5-default libqt5websockets5 libsdl2-2.0-0 libsdl2-net-2.0-0 libhidapi-hidraw0 libminizip1 p7zip-full libsdl2-dev libhidapi-dev libpng-dev
```
**Manjaro/Arch** - *Untested*
```
$ sudo pacman -S --needed qt5-base qt5-websockets sdl2 sdl2_net hidapi minizip p7zip zip
```
**Fedora** - *Untested*
```
$ sudo dnf install minizip-compat mesa-libGLU hidapi p7zip qt5-qtwebsockets
```

## Building
```
$ git clone https://github.com/projectcomet64/m64core.git
$ cd m64core
$ ./build.sh
```
When finished, an executable will be created in `/mupen64plus`.
## Installing MSYS2
Compiling on Windows requires [MSYS2](https://www.msys2.org/).<br>
Upon opening the terminal, enter:
```
$ pacman -Syu
```

## Dependencies
This has only been tested with MinGW 64-bit.
```
$ pacman -S make mingw-w64-x86_64-SDL2 mingw-w64-x86_64-qt5 mingw-w64-x86_64-gcc mingw-w64-x86_64-SDL2_net mingw-w64-x86_64-hidapi mingw-w64-x86_64-minizip p7zip mingw-w64-x86_64-libsamplerate mingw-w64-x86_64-cmake zip
```
_Note: If you have a problem installing the dependencies above, you may need to run `$ pacman -Syu`._

## Building
```
$ git clone https://github.com/projectcomet64/m64core.git
$ cd m64core
$ ./build.sh
```
When finished, an executable will be created in `/mupen64plus`.
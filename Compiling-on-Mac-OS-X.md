## Installing Brew
Compiling on Mac OS X requires [Brew](https://brew.sh/).<br>
Install dependencies:
```
brew update
brew install qt@5 binutils cmake sdl2 sdl2_net freetype libsamplerate hidapi unixodbc libpng pkg-config libpq
```
_Note: QT 5.15.2 was used to compile. QT 6.X and above may be unsupported._

You will also need the Mac OS X Developer Tools (Xcode).

## Link QT
```
export qt_version=$(ls /usr/local/Cellar/qt)
ln -s /usr/local/Cellar/qt/$qt_version/plugins /usr/local/plugins
ln -s /usr/local/Cellar/qt/$qt_version/mkspecs /usr/local/mkspecs
ln -s /usr/local/Cellar/qt/$qt_version/qmake /usr/local/bin/qmake
export PATH=$PATH:/usr/local/Cellar/qt/$qt_version/bin
```

## Build
```
sudo sh ./build.sh
```
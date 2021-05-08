**This has NOT been tested!**

## Installing Brew
Compiling on Mac OS X requires [Brew](https://brew.sh/).<br>
Install dependencies:
```
brew install freetype cmake libsamplerate hidapi unixodbc libpng pkg-config sdl2_net sdl2 qt libpq
```
_Note: This is untested. Refer to [here](https://github.com/loganmc10/m64p) for more info._

## Additional Notes
```
# Work around brew + QT bug - https://github.com/Homebrew/legacy-homebrew/issues/29938
# Note that you should swap out the 5.15.1 with the version of Qt that was installed above
ln -s /usr/local/Cellar/qt/5.15.1/plugins /usr/local/plugins
ln -s /usr/local/Cellar/qt/5.15.1/mkspecs /usr/local/mkspecs
ln -s /usr/local/Cellar/qt/5.15.1/qmake /usr/local/bin/qmake
```
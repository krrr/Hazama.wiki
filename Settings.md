### Location of config & diary book
1. app's path
2. `%APPDATA%\Hazama`(Windows) or `$HOME/.config/Hazama`(Linux)

Hazama will find them under those places in order. To enable portable mode, just copy your data to app's path.

_(for older versions: v0.3 and below only find (1), ver0.31 and ver0.4 only_
_find (2) when portable mode off and (1) when on)_

### Command line options
* **-portable**: see the first line of this page
* **-stylesheet** _file-path_: override internal style sheets
* standard options from Qt

### Options in config.ini
some hidden options that can't be set under GUI.
* **dbpath**: path of diary book file (relative path is related to the directory of config file)
* **debug**: change logging level
* **dateformat**: override system's setting [(format)](http://doc.qt.io/qt-4.8/qdatetime.html#toString)
* **timeformat**: enable time displaying if set [(format)](http://doc.qt.io/qt-4.8/qdatetime.html#toString)
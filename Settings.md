Hazama will read its config file under `%APPDATA%\Hazama`(Windows) or `$HOME/.config/Hazama`(Linux).
If `-portable` option is specified, it will read under the path of application.
(For v3.0 and below: it always act as if -portable specified)

### Command line options
* **-portable**: see the first line of this page
* **-stylesheet** file-path: override internal style sheets
* standard options from Qt

### Options in config.ini
some hidden options that can't be set under GUI.
* **dbpath**: path of diary book file (relative path is related to the directory of config file)
* **debug**: change logging level
* **dateformat**: override system's setting [(format)](http://doc.qt.io/qt-4.8/qdatetime.html#toString)
* **timeformat**: enable time displaying if set [(format)](http://doc.qt.io/qt-4.8/qdatetime.html#toString)
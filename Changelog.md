### Ver1.1.0 (upcoming)
**FIX/CHANGE**
* Faster & Smaller size & Lower memory usage (completely rewritten in C++)
* Fix bug that cause scrollbar marks not to hide when diary list is not sorted by time

***

### Ver1.0.3
3rd year of Hazama 🎂🎂🎂

**FIX/CHANGE**
* Smoother diary list (no formatted preview text anymore)
* Remastered tool bar icons
* Dropped Windows XP support
* Avoid start fail on Linux with Python 3.6.0
* More consistent look on different DPI
* Animation for tag list

**NEW**
* Scrollbar of diary list marks years
* Search options
* Windows Font rendering enhancement plugin (MacType)

***

### Ver1.0.1
**NEW**
* read-only mode (prevent accidental editing of old diaries)
* New shortcuts (←, → for editor quick moving)
* Auto update (disabled by default, Windows only)

***

### Ver1.0.0
**FIX/CHANGE**
* Fix wrong version number scheme
* Can't open settings (not happen when you keeping diary for two days or more)
* Minor fixes of HiDPI

**NEW**
* New app icon

***

### Ver0.41
**CHANGE/FIX**
* Fix small menu icon problem on HiDPI (Windows only)
* Change scrolling behavior of main list
* Fix inconvenient portable mode
* Minor changes

**NEW**
* New colors for theme colorful

***

### Ver0.40
**CHANGE/FIX**
* Add _limited_ HiDPI support (some icon blurred & not work on multiple monitors with different DPI & small menu icon)
* Minor bug fixes

**NEW**
* PKGBUILD for archlinux
* Background of toolbar can be the same as title bar's (Windows only, and not intended to work with aero glass)

***

### Ver0.31
**CHANGE/FIX**
* Fix bug of Heat Map
* Change program information in settings
* Change APP title of Japanese translation
* Fix low speed of opening very thick diary book
* Change APP data path and add -portable switch

***

### Ver0.3
**CHANGE/FIX**
* Add toolbar button for the Heat Map
* Show warning and exit on opening a diary book that is already open
* Minor bug fixes

**NEW**
* New theme "colorful" (more beautiful(?) but not designed all by myself[...](https://dribbble.com/shots/294493-Inbox-Looking-for-color-scheme))
* Show program information in settings
* Add mouse navigation button support

***

### Ver0.21
**CHANGE/FIX**
* Search not case-sensitive anymore
* Fix broken export function
* Auto indent now support FULL-WIDTH-SPACE

**NEW**
* Japanese translation

***

### Ver0.2
**CHANGE/FIX**
* The color of title and datetime in entry of Main List will respect system theme setting
* Change menu type of sorting selection menu
* Fix that title in entry of Main List may elide too much

**NEW**
* HeatMap (use shortcut to open, no button)
* Tag rename function
* Option to hide counts in Tag List

***

### Ver0.15
**CHANGE/FIX**
* Display ... when there are too many tags to show in an entry of Main List
* Display locale's date only when app's language is the same as system's, and not save format to config file
* Fix mismatch of Date(time) Edit Dialog's format 
* Change Count Label format, show count while searching
* Better sample in Font Selecting Dialog

**NEW**
* New shortcut for searching

***

### Ver0.14
**CHANGE/FIX**
* Improve performance on searching and filtering by tag
* Filter and search will not be cleared after diary saved
* First item in list-view not selected anymore after start
* Display locale's date if custom datatime format not set
* Fix vertical misalignment of time and title (in Main List) when different fonts set

***

### Ver0.13
**CHANGE/FIX**
* Change shortcut of strike-out format
* Fix missing of shortcut hints in context-menu
* Fix "can't completely clear formatted diary's format"
* Fix "context-menu of editor unusable"
* Fix editor quick moving

**NEW**
* Add new icon to menu of diary list
* Display icons from system in context-menu if possible

***

### Ver0.12
**CHANGE/FIX**
* Display error message if fail to access database
* Change structure of project files
* Update build tools
* Fix start-fail if tag list open
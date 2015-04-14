### Shortcuts
**Main List**

* F7: select randomly
* F9: toggle Tag List
* Ctrl+N: create new diary
* Ctrl+M: open Heat Map
* Standard shortcuts (tab switching, find...)

**Editor**

* Ctrl+Tab or Mouse Forward: move to next diary in list (available when only one editor open and not modified)
* Ctrl+Shift+Tab or Mouse Back: move to previous diary in list (same as above)
* Ctrl+W: close without saving
* Ctrl+S: save and close

### Customize by Qt StyleSheet(QSS)
If there is a file named "custom.qss" in program's root directory, it will be loaded. Broken QSS file will cause broken apperance. Simply copy these code into the file should work.

* Disable the "XXX diaries" above Diary List

    ```css
    QLabel#countLabel {max-height: 0px;}
    ```

* Change editor background or make edit area transparent (included in theme colorful)

    ```css
    QWidget#editor {
        background-color: none;  /* replace none with something like #FFFFFF, rgb(1,1,1) */
    }
    QWidget#editor #tagEditor, #titleEditor, #textEditor {
        background-color: rgba(255, 255, 255, 155);
    }
    QWidget#editor #tagEditor:focus, #titleEditor:focus, #textEditor:focus {
        background-color: rgba(255, 255, 255, 200);
    }
    ```

* Let toolbar of main window respect system theme
    ```css
    QMainWindow QToolBar {background: none;}
    ```
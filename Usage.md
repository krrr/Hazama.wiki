### Shortcuts
**Main List**

* F7: select Randomly
* F9: toggle Tag List
* Ctrl+N: create new diary
* Ctrl+M: open Heat map
* Esc: clear search box

**Editor**

* Ctrl+Tab: move to next diary in list (available when only one editor open)
* Ctrl+Shift+Tab: move to previous diary in list (available when only one editor open)
* Ctrl+W: close without saving
* Ctrl+S: save and close

### Customize by Qt StyleSheet(QSS)
If there is a file named "custom.qss" in program's root directory, it will be loaded. Broken QSS file will cause broken apperance. Simply copy these code into the file should work.

* Disable the "XXX diaries" above Diary List

    ```css
    QLabel#countLabel {max-height: 0px;}
    ```

* Editor background and transparent edit area

    ```css
    QWidget#editor {
        background-color: none;  /* replace none with something like #FFFFFF, rgb(1,1,1) */
        background-image: none;  /* like url(1.jpg), relative path to app's root directory */
    }
    QWidget#editor #tagEditor, #titleEditor, #textEditor {
        background-color: rgba(255, 255, 255, 155);
    }
    QWidget#editor #tagEditor:focus, #titleEditor:focus, #textEditor:focus {
        background-color: rgba(255, 255, 255, 200);
    }
    ```

Hazama will load `custom.qss` under the same directory of `config.ini`. Broken QSS will cause broken appearance. Simply copy these code into the file should work.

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
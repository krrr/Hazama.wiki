* Intellij IDEA got error `can't initialize sys standard streams` `unknown encoding: windows-31j`
"windows-31j" may be python's problem, anyway IDEA should set sys.out.encoding to UTF-8 as it did pirior to 15.0

**solution**: set `-Dfile.encoding=UTF-8` in vmopitions

* Let PySide (It may be discontinued) be DPI completely unaware (Qt4 has limited HiDPI support) on Windows, this will cause everything blurred, but everything in correct size 

**solution**: use hex editor to replace `SetProcessDPIAware` in QtGui4.dll with anything in the same length
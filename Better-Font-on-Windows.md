You may prefer fonts of Android than ones of Windows. Let's enhance it when you are using a HiDPI display (Display Scaling >= 150%). This feature is included in 1.0.3 version. You will find the option in the last page of settings window.

original:

<img src="https://krrr.github.io/images/font-cleartype.png" width="472">

enhanced:

<img src="https://krrr.github.io/images/font-mactype.png" width="472">


### Recommended font size
* 150%: text font size >= 10pt, sans-serif
* 200%: any setting will look good

### Technical details
MacType is used to do this job. It will hook font rendering functions and use FreeType to render fonts.
Because of limitation of Qt4 I can't use Qt FreeType plugin. Also in Qt5 some font formats such as OTF can't be recognized.

Parameters of MacType is adujsted in the way to make fonts looks like those on Linux.
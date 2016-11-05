You may prefer fonts of Android phones than ones of Windows PC. Let's enhance it when you are using a HiDPI display (Display Scaling >= 150%). This feature is included in 1.0.3 version. You will find a option in the last page of settings window.

original:

<img src="https://krrr.github.io/images/font-cleartype.png" width="472">

enhanced:

<img src="https://krrr.github.io/images/font-mactype.png" width="472">


### Recommended Settings for different scaling
* < 150%: this feature is disabled
* = 150%: text font size >= 10pt, sans-serif
* > 150%: any setting will look good

### Technical Details
MacType is used to do this job. It will hook font rendering functions and use FreeType to render fonts.
Because of limitation of Qt4 I can't use FreeType plugin of Qt. Also in Qt5 some font formats such as OTF can't be recognized.

MacType may cause many problems when you apply it system-wide.
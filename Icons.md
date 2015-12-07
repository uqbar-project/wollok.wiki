In order to create the product icon file (icns) for MacOS you should do the following

### On MacOS

```bash
cd  org.uqbar.project.wollok.ui/icons
iconutil -c icns wollok-logo.iconset
```

Follow this [tutorial](http://blog.macsales.com/28492-create-your-own-custom-icons-in-10-7-5-or-later)

### On Linux

First install the tool
```sudo apt-get install icnsutils```

Then package all the icon files
```bash
cd org.uqbar.project.wollok.ui/icons/wollok-logo.iconset
png2icns icon.icns icon_*.png
```


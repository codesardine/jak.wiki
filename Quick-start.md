## Instalation
1 - Install Pygi 3.20 min, from your Linux distro repository, software center.

easy way, using pip
```
sudo pip install jade-application-kit
```
using Git
```
git clone https://github.com/codesardine/Jade-Application-Kit.git
cd ./Jade-Application-Kit
```
If working from the cloned directory do,
```
chmod +x ./bin/jak
```
and copy it to main folder ./Jade-Application-Kit.

or instead do,
```
python /path/to/Jade-Application-Kit/setup.py install
```
to install in your system.

## Usage

Wen pointing to a folder you will need index.html or app.js in your application root.
```
jak /path/to/application/directory
```
```
jak http://Address
```
```
debug mode --> jak -d  myAppRoot
help       --> jak -h
```
* By default JAK will cache your application, unless you run it in debug mode.
* Wen you specify a URL and your app is not in debug mode your url will be forced to use SSL, this is used for production applications!

## Application directory/folder, Structure

    --- myAppRoot
     |--- index.html  note: when you point to a path it looks for this file.
     |--- window.css  note: your css goes here.
     |--- appplication-settings.json    note: your app options go here.
     |--- app.js      note: your javascript goes here.
     |--- startup.sh      note: any shell stuff that needs to be done before your app runs goes here.

all the files are optional, except index.html and app.js you need of them.

note: If you are using a server your server will define witch file is the index file ex: index.php

window.css, used to style your app window -->  How to ( [Styling GTK windows with CSS](https://developer.gnome.org/gtk3/stable/chap-css-overview.html) )
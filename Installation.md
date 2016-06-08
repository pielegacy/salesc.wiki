##Video Tutorial
This details both methods of installing SalesC, click the thumbnail below to watch :
[![Preview](http://s32.postimg.org/fvu89q1v9/screenyfortute.png)](https://onedrive.live.com/redir?resid=E88BCE0DE02D0C11!248487&authkey=!AGKCYRiNxjyCC0A&ithint=video%2cmp4)

##Downloading The SalesC Release Package
This method currently only supports Ubuntu based Linux distros but requires no compilation and is ready to use out of the zip!
It is as simple as downloading the zip file, extracting all the contents and running "SalesC".

[Download Here](https://github.com/pielegacy/salesc/releases/download/0.99999998/SalesC.Release.Cain.zip)

##Downloading and compiling SalesC Source Code
![Compilation](http://s32.postimg.org/lzlezgw9h/compilation.png)

Compiling SalesC on Ubuntu and OSX is a bit harder than downloading the pre-compiled package and is recommended for the technologically capable. 

1. Download the source code from Github, this is as simple as visiting the index page and downloading the entire repo as a zip or cloning the repo using git
2. After extracting the zip, locate the folder in your terminal which includes all the C files, the make file and the "ui" sub directory
3. There are only two dependencies for SalesC, GTK+ and SQLite. On a Ubuntu based environment, this only requires a two commands in the terminal:
`sudo apt-get install libgtk3-dev` and `sudo apt-get install libsqlite3-dev`.
Compiling with other operating systems (especially Windows) may be harder and will require consultation of the GTK and SQLite documentation.
4. After the dependencies have installed, compiling the program is as easy as typing `make` as the make file included with SalesC is already setup to compile the files included.
5. If compilation is successful, SalesC should now have an application executable in the directory

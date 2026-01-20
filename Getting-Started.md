# Getting Started
- [Getting Started](#getting-started)
  - [Requirements](#requirements)
  - [Build System](#build-system)
    - [Release build](#release-build)
    - [Debug build](#debug-build)
    - [Install](#install)
    - [Uninstall](#uninstall)
    - [Code Formatting](#code-formatting)
    - [Clean up](#clean-up)
  - [Configuration](#configuration)
    - [App Info](#app-info)
      - [Update GResource paths](#update-gresource-paths)
      - [Icon](#icon)
    - [License](#license)

## Requirements
* GTK4 library headers
* blueprint-compiler
* make
* pkg-config
* GCC
* Workbench (Optional)
* clang-format (Optional)

Workbench is only officially available on flathub:  

https://flatpak.org/setup/  

https://flathub.org/apps/re.sonny.Workbench  

```
flatpak install flathub re.sonny.Workbench
```

Debian or Ubuntu based linux distro:

```
sudo apt install libgtk-4-dev blueprint-compiler build-essential pkg-config clang-format
```

## Build System
### Release build
To build the project, simply run:

	$ make
___
### Debug build
To build a debug version with lots of warnings and protections enabled:

	$ make debug
___
### Install
To install the resulting application run (as root):

	$ sudo make install
___
### Uninstall
To uninstall (as root):
	
	$ sudo make uninstall
___
### Code Formatting
You are encouraged to format your code (clang-format required) by running:

	$ make format
___
### Clean up

You can clean up project files with:

	$ make clean


## Configuration

You may consider switching to the `minimal` git branch to start from a blank window with no extra code.

### App Info
The project can be configured in `config.mk` to set the project's version, name etc. These are then made available to the program as macros, so you never need these things listed in multiple places. You'll need to 

The following macros are available to the C source files:

    VERSION     //The project's version number
	TARGET      //Name without spaces/ executable name
    NAME        //The project's name
    AUTHOR      //Your name
	APP_ID      //Your email/website and app name in reverse url format
	            //  e.g. com.gmail.johndoe.myapp
	APP_PREFIX  //APP_ID with forward slashes instead of periods. Used for
	            //  getting resources
		    //  e.g. /com/gmail/johndoe/myapp
    COPYRIGHT   //A copyright message e.g. "Copyright (c) 2026"

#### Update GResource paths
This template generates `APP_PREFIX` from `APP_ID` in `config.mk`, and uses it when loading resources at runtime.

The build system also substitutes `__PREFIX__` inside `source/data/data.gresource.xml.pre` when generating the final `data.gresource.xml`, so you typically do not need to edit the resource manifest prefix manually.

However, if you hard-code resource paths/URIs inside Blueprint (e.g. `resource:///...` or `/com/...`) you will need to update those strings after changing `APP_ID`.

#### Icon
Next, you'll want to replace `source/data/icon.svg` with your own icon for your app.

### License
This template is given into the public domain via the CC0 1.0 Universal License, so go ahead and replace this license outright with your desired license.
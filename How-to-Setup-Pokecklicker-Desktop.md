### :large_orange_diamond: Loading a script automatically in the Desktop App

A UserScript does not work in the official [Pokéclicker-Desktop](https://github.com/RedSparr0w/Pokeclicker-desktop) app.

However, a custom `app.asar` file, as well as installers, were repackaged to allow that.

Those versions always take the latest available version of the script suite.<br>
Updates occurs on startup, if any.

#### :large_blue_diamond: Using the installer

Installers can be found [here](https://github.com/Farigh/pokeclicker-automation-desktop/releases/).<br>
The following are available:
  - Windows 64bit installer
  - Windows portable executable
  - Linux x86 64bit packages for Debian (amd64.deb) and RedHat (x86_64.rpm)
  - Linux arm 64bit packages for Debian (arm64.deb) and RedHat (aarch64.rpm)

#### :large_blue_diamond: Installing the `app.asar` file in the legacy app

To install the pokeclicker-automation to Pokéclicker-Desktop, process as follows:
  - Download the modified version of the [app.asar](https://github.com/Farigh/pokeclicker-automation-desktop/releases/latest/download/app.asar)
  - Replace the `app.asar` file in the Pokéclicker-Desktop installation `resources` directory with the modified one.
  - Run Pokéclicker-Desktop

The pokeclicker-automation should automatically start:
![Pokeclicker-automation running in the desktop app](resx/desktop-version.png)

Note: This was only tested on the v1.1.0 of the Windows-x64 version of the binary.

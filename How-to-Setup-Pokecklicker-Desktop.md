### :large_orange_diamond: Loading a script automatically in the Desktop App

A UserScript does not work in the official [Pokéclicker-Desktop](https://github.com/RedSparr0w/Pokeclicker-desktop) app.

However, a custom `app.asar` file was repackaged to allow that.

For now, this modification always takes the latest available version of the script suite.

#### :large_blue_diamond: Installing the `app.asar` file

To install the pokeclicker-automation to Pokéclicker-Desktop, process as follows:
  - Download the modified version of the [app.asar](../raw/master/desktop/app.asar)
  - Replace the `app.asar` file in the Pokéclicker-Desktop installation `resources` directory with the modified one.
  - Run Pokéclicker-Desktop

The pokeclicker-automation should automatically start:
![Pokeclicker-automation running in the desktop app](resx/desktop-version.png)

Note: This was only tested on the v1.1.0 of the Windows-x64 version of the binary.

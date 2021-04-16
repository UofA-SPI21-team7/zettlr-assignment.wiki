This page shows how to create a Zettlr package. Zettlr packages provide an easy way for users to install the app. Official packages are available at [www.zettlr.com](https://www.zettlr.com/).

Our team must ensure Zettlr packages continue to work after our changes.

# Building packages

## Windows

1. Using git, clone Zettlr. `git clone https://github.com/UofA-SPI21-team7/Zettlr.git`
1. [Setting Up Your Development Environment](https://docs.zettlr.com/en/get-involved/#setting-up-your-development-environment)
1.   
   ```
   yarn reveal:build
   yarn package
   yarn release:win-x64
   ```

The built package is available at:

* `release/Zettlr-1.8.7.exe`

## MacOS

1. Using git, clone Zettlr. `git clone https://github.com/UofA-SPI21-team7/Zettlr.git`
1. [Setting Up Your Development Environment](https://docs.zettlr.com/en/get-involved/#setting-up-your-development-environment)
1.   
   ```
   yarn reveal:build
   yarn package
   yarn release:mac-x64
   ```

The build package is available at:

* `release/Zettlr-1.8.7.dmg`

## Linux

1. Using git, clone Zettlr. `git clone https://github.com/UofA-SPI21-team7/Zettlr.git`
1. [Setting Up Your Development Environment](https://docs.zettlr.com/en/get-involved/#setting-up-your-development-environment)
1.   
   ```
   sudo dnf install rpm-build
   yarn reveal:build
   yarn package
   yarn release:linux-x64
   ```

The built packages are available at:

* `release/Zettlr-1.8.7-amd64.deb`
* `release/Zettlr-1.8.7-x64.zip`
* `release/Zettlr-1.8.7-x86_64.AppImage`
* `release/Zettlr-1.8.7-x86_64.rpm`
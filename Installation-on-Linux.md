# Installation on linux

Remark: this guide was written for Debian and derivates (Ubuntu, Mint, ...)  
Feel free to modify/add for different linux variants.

## Install prerequisites

### The latest version of mono

It is best to use the latest version of mono on linux to ensure everything works correctly. Older versions of mono can introduce unexpected behavior.

For this it is important that you not use the version of mono that comes default with the release of your OS. Espcially when using an LTS branch. Because often these versions are very outdated.

For installation it is best to follow [the installation instructions provider by the mono project itself](http://www.mono-project.com/docs/getting-started/install/linux/).

The application requires the **mono-complete** package to be installed from the mono repositories.

### Rar commandline utility

    sudo apt-get install rar
(This requires the non-free repositories to be enabled)

### Par2 commandline utility

    sudo apt-get install par2

**or** follow [this guide](http://www.htpcguides.com/install-par2-multicore-sabnzbd-debian-ubuntu-linux/) to install multicore par2

## Install the nntpPoster

Download the latest release from [here](https://github.com/boranblok/nntpPoster/releases) and unzip it where you want to run the application from.

For configration check out the configuration page on the wiki. (TODO: Link)
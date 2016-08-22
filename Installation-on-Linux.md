# Installation on linux

## Install prerequisites

### The latest version of mono

It is best to use the latest version of mono on linux to ensure everything works correctly. Older versions of mono can introduce unexpected behavior.

For this it is important that you not use the version of mono that comes default with the release of your OS. Espcially when using an LTS branch. Because often these versions are very outdated.

For installation it is best to follow [the installation instructions provider by the mono project itself](http://www.mono-project.com/docs/getting-started/install/linux/).

The application requires the **mono-complete** package to be installed from the mono repositories.

### Rar commandline utility

On Debian and derivates (Ubuntu, Mint, ...)

    sudo apt-get install rar
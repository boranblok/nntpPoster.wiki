# Installation on Windows

## Install prerequisites

### .Net 4.5+

The nntpPoster is a .Net 4.5 Application and requires at least this version of the .Net framework. Windows 8 and higher already come with this version of the framework installed. But you might want to install 4.6.2 anyways.

For windows 7 you need to install/upgrade the version of the .Net framework that came with the OS.

Use the [.Net 4.6.2 web installer](https://www.microsoft.com/en-us/download/details.aspx?id=53345) to upgrade or install the latest version of the .Net framework.

### Rar commandline utility

Download and install the latest version of winrar from the [WinRar download page](http://www.rarlab.com/download.htm).

### Par2 commandline utility

Download the latest release of the par2 cmmandline utilty from [the SourceForge page](http://sourceforge.net/projects/parchive/files/par2cmdline/0.4/).
Unzip this somewhere appropriate so you can refer to it later when configuring the application.

## Install the nntpPoster

Download the latest release from [here](https://github.com/boranblok/nntpPoster/releases) and unzip it where you want to run the application from.

For configration check out the [configuration](configuration) page.

## Installing as a service

On windows you can start the `nntpAutoposter.exe` as a console application. But it is more likely you will want to run it as a service.

To install the service run the `InstallService.cmd` file. This will install the service as a windows service.

To uninstall the service run `UninstallService.cmd`

You might want to change the account under which this service runs. If so ensure the account has sufficient permissions on the watch, backup, working, nzb and logging folders.

If you ever want to move the application to another location please run uninstall first before moving, and run install afterwards. No settings are lost by this.

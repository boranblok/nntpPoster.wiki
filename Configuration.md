# Configuration

## OS differences
Configuration is identical on linux and windows, however paths are configured in the local OS way. (C:\Folder name\etc on windows /mnt/drive/etc on linux)

Relative paths can use both forward and bacward slashes **and should not begin with a / as this would indicate a start from the root of the drive.**

## Configuration structure

The configuration of the application is structured in a hierarchical way. The application basic configuration is stored in the `conf` subfolder. **However you should not change this, as any changes will be overwritten on update**

All modifications to this base configuration can be place into the `userconf` subfolder all ini files in this folder will be loaded on top of the base configuration with a later file overwriting settings loaded earlier.

This means if `conf\default.ini` has `setting = 1` and `userconf\10-mySettings.ini` has `setting = 2` and `userconf\20-otherSettings.ini` has `setting = 3` the value of the setting used by the application will be 3 as this was the last file that has loaded.
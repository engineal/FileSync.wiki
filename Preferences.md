These are settings that exist per install, and are index independent.

To change these, they are located on the About page in the Settings UI. They are stored in the file `INSTALL_LOCATION/preferences.json`.

The fields:
 - Data Location: the directory where the data file for every index is stored.
   - default: `INSTALL_LOCATION/data`
 - Enable Prereleases: check if you want the updater to download prereleases. **This is HIGHLY DISCOURAGED, as prereleases may result in loss of and/or corruption of data!**
   - default: disabled
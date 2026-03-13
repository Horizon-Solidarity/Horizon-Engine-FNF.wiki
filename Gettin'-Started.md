# Gettin' Started
## Create Mod Folder
in the `Content` folder, create a new folder and name it to your Mod name.

like this:
``` text
  📁assets
->📂content
    +📁myMod
  📁plugins
```
The mod folder can contain various subfolders, each enabling different functions based on its name.

### Folder Name
The following are folders that can be included in the mod folder:

Folder Name | Description
-------------|-------------|
`data` | Data folder
`fonts` | Fonts folder
`images` | Image folder
`music` | Musics folder
`songs` | Songs Music file and Chart Data folder
`sound` | Sounds folder

### in `data` folder

Folder Name | Description
-------------|-------------|
`characters` | Characters Json data folder

## Content Metadata

📁content/📁myMod/_flxcont_meta.json
``` json
{
    "modName": "Your Mod name",
    "description": "Description for the Mod",
    "iconPath": "",
    "headerPath": "",
    "contributor": [
        {
            "name": "Your Name",
            "icons": "iconImagePath",
            "about": "Section name",
            "role": "Role",
            "email": "Mail address",
            "website": "URL",
            "description": "Note"
        }
    ],
    "warningsStartSetting": {
        "settingStateVisible": false,
        "flashing": true,
        "lowQuality": false,
        "richPresence": false
    },
    "mod_version": "0.8.3",
    "global": false,
    "reload": false,
    "apiChanger": {
        "windowTitle": "Friday Noght Funkin'",
        "discordClientID": "",
        "iconFilePath": ""
    },

    "dependencies": [
        {"subModNameA": "1.0.0", "optional": false},
        {"subModNameA": "2.3.1", "optional": true}
    ],

    "api_version": "0.0.1",
    "license": ""
}
```
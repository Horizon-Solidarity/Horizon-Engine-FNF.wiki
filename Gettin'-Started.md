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

flowchart LR

  YOUR_MOD —-> DATA_DIR[data]
  YOUR_MOD —-> IMAGES[images]
  YOUR_MOD{myMod} ==> METADATA[meta.json]@{shape: card}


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

📁content/📁Zside/_flxcont_meta.json
``` json
{
    "modName": "Friday Night Funkin': Zside",
    "description": "FNF Remix mod",
    "iconPath": "game/icon",
    "headerPath": "game/header",
    "contributor": [
        {
            "name": "Youbadao",
            "icons": "youba",
            "about": "Developer",
            "role": "Director, Artist, Animator, Coder, Composer",
            "email": "Mail address",
            "website": "URL",
            "description": "Yea it's me haha."
        }
    ],
    "warningsStartSetting": {
        "settingStateVisible": true,
        "flashing": true,
        "lowQuality": false,
        "richPresence": false,
        "language": "en-US"
    },
    "mod_version": "1.0.0",
    "global": false,
    "reload": false,
    "apiChanger": {
        "windowTitle": "Friday Night Funkin': Zside",
        "discordClientID": "",
        "iconFilePath": "game/window/windIcon"
    },

    "api_version": "1.0.0",
    "license": "Apache-2.0"
}
```
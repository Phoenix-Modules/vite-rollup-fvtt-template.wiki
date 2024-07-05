# The module.json file


id: foundry module name, use dashes instead of spaces.  This is the identifier within foundry.
title: friendly title of your module
description: description of your module
```json
  "id": "my-module-name",
  "title": "My Module Title",  
  "description": "Module Description",  
```
Author information
```json
  "authors": [  
    {  
      "name": "Brandin canterbury",  
      "email": "brandincanterbury@gmail.com",  
      "patreon" : "PhoenixModules"  
    }  
  ],  
```
Chose your system, if need be
```json
  "systems": [  
    {  
      "id": "dnd5e",  
      "type": "system",  
      "compatibility": {  
        "minimum": "3.0.0"  
      }  
    }  
  ],  
```
My modules tend to require socket lib, but set requirements here
```json
  "relationships": {  
    "requires": [  
      {  
        "id": "socketlib",  
        "type": "module"  
      }  
    ]  
  },  
  "socket": true,  
```
Any compendiums you need get set here
```json
  "packs": [  
    {  
      "name": "change-or-remove",  
      "label": "Change Or Remove",  
      "type": "Item",  
      "system": "dnd5e",  
      "banner" : "modules/my-module-name/assets/images/Module Banner.png"  
    }  
  ],  
```
If you want to place your packs in a folder, do it here
```json
  "packFolders": [{  
    "name": "Change Or Remove",  
    "sorting": "a",  
    "color": "#000000",  
    "packs": ["change-or-remove"]  
  }],  
```

  "includes": [  
    "modules/my-module-name/assets/images",  
    "modules/my-module-name/assets/sounds"  
  ],
Module.js needs to be the entry point of your module, if you change the file name in vite.config, change this too  
```json 
  "esmodules": ["module.js"],  
```

Version, compatability settings and url/manifest links, don't touch the handlebar items
```json
  "version": "#{VERSION}#",  
  "compatibility": {  
    "minimum": "11",  
    "verified": "12"  
  },  
  "url": "#{URL}#",  
  "manifest": "#{MANIFEST}#",  
  "download": "#{DOWNLOAD}#",  
  "license": "LICENSE",  
  "readme": "README.md",  
```

Media is what images get used for your module, both in foundry and in the forge
```json
  "media": [  
    {  
      "type": "setup",  
      "url": "https://i.imgur.com/Gl0Smdd.png",  
      "thumbnail": ""  
    },  
    {  
      "type": "cover",  
      "url": "https://i.imgur.com/Gl0Smdd.png",  
      "thumbnail": ""  
    }  
  ]  
```
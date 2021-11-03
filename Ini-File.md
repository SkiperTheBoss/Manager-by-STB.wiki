# Ini File

### That is how the Structure looks like

```javascript
"Settings":{
    "Path/Filename.Extension":{
        "Methode":"Ini",
        "Set":{
            "Section":{
                "Key1":"Value1",
                "Key2":"Value2",
                "Key3":"Value3"
            }
        }
    }
}
```

The Result would be:
```ini
[Section]
Key1=Value1
Key2=Value2
Key3=Value3
```

### Example for the Game [Visage](https://store.steampowered.com/app/594330/Visage/)

```javascript
"Settings":{
    "C:\\Users\\USERNAME\\AppData\\Local\\Visage\\Saved\\Config\\WindowsNoEditor\\GameUserSettings.ini":{
        "Methode":"Ini",
        "Set":{
            "/Script/Engine.GameUserSettings":{
                "LastUserConfirmedResolutionSizeX":"1600",
                "LastUserConfirmedResolutionSizeY":"900",
                "DesiredScreenWidth":"1600",
                "DesiredScreenHeight":"900",
                "LastUserConfirmedDesiredScreenWidth":"1600",
                "LastUserConfirmedDesiredScreenHeight":"900",
                "FullscreenMode":"2"
            }
        }
    }
}
```
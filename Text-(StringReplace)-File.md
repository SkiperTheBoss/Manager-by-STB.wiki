# Text (StringReplace) File

### That is how the Structure looks like

```javascript
"Settings":{
    "Path/Filename.Extension":{
        "Methode":"StringReplace",
        "Set":{
            "Type":{
                "Key1":"Value1",
                "Key2":"Value2",
                "Key3":"Value3"
            }
        }
    }
}
```

The Result would be:
```text
Key1=Value1
Key2 Value2
Key3    Value4
```

### Example for the Game [Unrailed!](https://store.steampowered.com/app/1016920/Unrailed/)

```javascript
"Settings":{
    "C:\\Users\\USERNAME\\AppData\\Local\\Daedalic Entertainment GmbH\\Unrailed\\GameState\\AllPlayers\\settings.txt":{
        "Methode":"StringReplace",
        "Set":{
            "windowmode":1,
            "soundvolume":30,
            "musicvolume":10,
            "resolutionwidth":"1600",
            "resolutionheight":"900"
        }
    }
}
```
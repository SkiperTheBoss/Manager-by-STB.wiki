# [Windows Registry](https://en.wikipedia.org/wiki/Windows_Registry)

### That is how the Structure looks like

```javascript
"Settings":{
    "Root":{
        "Methode":"Register",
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
If you go to Root: HKEY_CURRENT_USER\\SOFTWARE\\WeirdBeard\\Tricky Towers
Value Data of -> Key1 is Value1
Value Data of -> Key2 is Value2
Value Data of -> Key3 is Value3
```

### Example for the Game [Tricky Towers](https://store.steampowered.com/app/437920/Tricky_Towers/)

```javascript
"Settings":{
    "HKEY_CURRENT_USER\\SOFTWARE\\WeirdBeard\\Tricky Towers":{
        "Methode":"Register",
        "Set":{
            "REG_DWORD":{
                "Screenmanager Is Fullscreen mode_h3981298716":"0",
                "Screenmanager Resolution Width_h182942802":"1600",
                "Screenmanager Resolution Height_h2627697771":"900"
            }
        }
    }
}
```
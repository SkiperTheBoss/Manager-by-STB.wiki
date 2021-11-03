# XML File

### That is how the Structure looks like

```javascript
"Settings":{
    "Path/Filename.Extension":{
        "Methode":"XML",
        "Set":{
            "Element":{
                "Value":"Text",
                "Attributes":{
                    "First": "Value1",
                    "Second": "Value2",
                    "Third": "Value3"
                }
            }
        }
    }
}
```

The Result would be:
```xml 
<Element First="Value1" Second="Value2" Third="Value3>Text</Element>
```

### Example for the Game [Distance](https://store.steampowered.com/app/233610/Distance/)

```javascript
"Settings":{
    "C:\\Users\\USERNAME\\Documents\\My Games\\Distance\\Settings\\GraphicsSettings.xml":{
        "Methode":"XML",
        "Set":{
            "Fullscreen":{
                "Value":"false"
            },
            "ResolutionWidth":{
                "Value":"1600"
            },
            "ResolutionHeight":{
                "Value":"900"
            }
        }
    }
}
```
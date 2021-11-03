# settings.json

```javascript
{
    "Debug":{
	// Enable Debug
        "Enabled":0,
	// Window of the last Session
        "LastWindow":{
            "ID":0,
            "IsAttach":0
        }
    },
    "General":{
	// Tool stays always on Top
        "AlwaysOnTop":"0",
	// Borders around the Window (works only on Debug Mode)
        "Borders":"1",
        "Debug":"0",
	// Last selected Window
        "LastSelect":"Gang Beasts",
        "LastTitle":"Starter",
	// Has no impact yet
        "Resize":"0",
        "SelectMode":2,
        "SystemCursor":{
	    // Hide Cursor
            "Enabled":"0",
	    // After 5 seconds
            "Time":5000
        }
    },
    "HotKeys":{
        "Auto_Focus":"Insert",
        "ClipCursor":"Home",
        "Hide_Cursor":"PgUp"
    },
    "OBS":{
        "Auto_Start":"1",
        "AutoStart":"0",
        "Execute":"obs64.exe",
        "Parameters":"--minimize-to-tray --multi",
	// Path to OBS Folder where the Execute is located
        "Path":"C:\\Program Files\\obs-studio\\bin\\64bit",
        "Plugins":{
            "OBSCommand":{
                "Execute":"OBSCommand.exe",
		// Local IP for Websocket
                "IP":"127.0.0.1",
                "Password":"123456789",
		// Path to OBSCommand where the Excute is located
                "Path":"C:\\Program Files\\obs-studio\\bin\\64bit\\OBSCommand",
                "Port":"4444",
                "Set":{
                    "Title":{
                        "Enabled":"1",
                        "scene_collection":"Parsec__Fullscreen",
                        "sourceName":"Game_Name"
                    }
                }
            }
        },
        "Prevent":{
            "Keys":1,
            "Rightclick":1
        },
        "Projector":{
            "Auto_Start":"1",
            "Enabled":"1",
            "Mode":"Fullscreen",
            "Monitor":0,
            "Type":"Preview"
        }
    },
    "Window":{
        "Auto_Attach":"1",
        "Auto_Focus":"0",
        "Auto_Start":"1",
        "Block_Keys":"1",
        "ClipCursor":"0",
        "Display_Mode":"1",
        "ExStyle":"1",
        "Move":"1",
        "Set":{
            "Parent":{
                "Enabled":"1"
            },
            "Pos":{
                "Enabled":"1",
                "X":6,
                "Y":90
            },
            "Size":{
                "Enabled":"1",
                "Height":900,
                "Width":1600
            },
            "Style":{
                "Enabled":"1",
                "Table":[
                    "-0x800000",
                    "-0x80000000",
                    "-0xC00000"
                ]
            }
        },
        "Size":"1",
        "Style":"1"
    }
}
```
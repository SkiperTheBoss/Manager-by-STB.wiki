# settings.json

```javascript
{
    "Debug":{
	// 0 = Disable; 1 = Enable
        "Enabled":0,
	// Window of the last Session
        "LastWindow":{
            // ID of the last Window
            "ID":0,
            // ID parent Window
            "IsAttach":0
        }
    },
    "General":{
	// Tool stays always on Top; 0 = Disable; 1 = Enable
        "AlwaysOnTop":"0",
	// Borders around the Window (works only on Debug Mode); 0 = Disable; 1 = Enable
        "Borders":"1",
        // Enable/Disable Debug; 0 = Disable; 1 = Enable
        "Debug":"0",
	// Last selected Window
        "LastSelect":"Gang Beasts",
        // Last selected Window
        "LastTitle":"Starter",
	// Has no impact yet; 0 = Disable; 1 = Enable
        "Resize":"0",
        // SelectMode 1 = Dedect Window; SelectMode 2 = Windows File
        "SelectMode":2,
        "SystemCursor":{
	    // Hide Cursor; 0 = Disable; 1 = Enable
            "Enabled":"0",
	    // After 5 seconds; Milliseconds
            "Time":5000
        }
    },
    "HotKeys":{
        // Hotkey for automatically Window Focus
        "Auto_Focus":"Insert",
        // Hotkey for restrict Mouse Area to the Window
        "ClipCursor":"Home",
        // Hotkey for Hide Cursor
        "Hide_Cursor":"PgUp"
    },
    "OBS":{
        // Automatically start OBS; 0 = Disable; 1 = Enable
        "Auto_Start":"1",
        // Automatically start OBS; 0 = Disable; 1 = Enable
        "AutoStart":"0",
        // Execute of OBS
        "Execute":"obs64.exe",
        // Parameters for OBS https://obsproject.com/wiki/Launch-Parameters
        "Parameters":"--minimize-to-tray --multi",
	// Path to OBS Folder where the Execute is located
        "Path":"C:\\Program Files\\obs-studio\\bin\\64bit",
        // Plugins
        "Plugins":{
            // OBSCommand https://obsproject.com/forum/resources/command-line-tool-for-obs-websocket-plugin-windows.615/
            "OBSCommand":{
                // Execute of OBSCommand
                "Execute":"OBSCommand.exe",
		// Local IP for OBS-Websocket (can be change)
                "IP":"127.0.0.1",
                // Password for Websocket (can be change)
                "Password":"123456789",
		// Path to OBSCommand where the Excute is located
                "Path":"C:\\Program Files\\obs-studio\\bin\\64bit\\OBSCommand",
                // Port for OBS-Websocket
                "Port":"4444",
                // Set things over OBSCommand via OBS-WebSocket
                "Set":{
                    // Change the Value of a Source to the Window Title
                    "Title":{
                        // 1 = Enable; 0 = Disable
                        "Enabled":"1",
                        // Scene Collection of OBS
                        "scene_collection":"Parsec__Fullscreen",
                        // Source ID that going to be change
                        "sourceName":"Game_Name"
                    }
                }
            }
        },
        "Prevent":{
            // 0 = Disable; 1 = Enable
            "Keys":1,
            // 0 = Disable; 1 = Enable
            "Rightclick":1
        },
        "Projector":{
            // Automatically start OBS Projector; 0 = Disable; 1 = Enable; https://github.com/Palakis/obs-websocket/blob/4.x-current/docs/generated/protocol.md#openprojector
            "Auto_Start":"1",
            // 0 = Disable; 1 = Enable
            "Enabled":"1",
            "Mode":"Fullscreen",
            // 0 = Display 1; 1 = Display 2; 2 = Dsiplay 3 and so on...
            "Monitor":0,
            // Preview, Source, Scene, StudioProgram or Multiview
            "Type":"Preview"
        }
    },
    "Window":{
        // Options for the Group Window; 0 = Disable; 1 = Enable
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
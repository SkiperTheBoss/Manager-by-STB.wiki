# settings.json

```javascript
{
    "Debug": {
        // 0 = Disable; 1 = Enable
        "Enabled": 0,
        // Window of the last Session
        "LastWindow": {
            // ID of the last Window
            "ID": 0,
            // ID parent Window
            "IsAttach": 0
        },
        // Enable/Disable Debug; 0 = Disable; 1 = Enable
        "Borders": "1"
    },
    "General": {
        // Tool stays always on Top; 0 = Disable; 1 = Enable
        "AlwaysOnTop": 0,
        // Last selected Window
        "LastSelect": "Gang Beasts",
        // Has no impact yet; 0 = Disable; 1 = Enable
        "Resize": "0",
        // SelectMode 1 = Dedect Window; SelectMode 2 = Windows File
        "SelectMode": 2,
        "SystemCursor": {
            // Hide Cursor; 0 = Disable; 1 = Enable
            "Enabled": 0,
            // After 5000 Milliseconds = 5 seconds
            "Time": 5000
        }
    },
    "HotKeys": {
        // Hotkey for automatically Window Focus
        "Auto_Focus": "Insert",
        // Hotkey for restrict Mouse Area to the Window
        "ClipCursor": "Home",
        // Hotkey for Hide Cursor
        "Hide_Cursor": "PgUp"
    },
    "OBS": {
        // Automatically start OBS; 0 = Disable; 1 = Enable
        "Auto_Start": 1,
        // Make a copy of the OBS Execute
        "Copy_Execute": 1,
        // Execute of OBS
        "Execute": "obs64.exe",
        // Parameters for OBS https://obsproject.com/wiki/Launch-Parameters
        "Parameters": "--minimize-to-tray --multi",
        // Path to OBS Folder where the Execute is located
        "Path": "C:\\Program Files\\obs-studio\\bin\\64bit",
        // Plugins for OBS
        "Plugins": {
            // OBSCommand https://obsproject.com/forum/resources/command-line-tool-for-obs-websocket-plugin-windows.615/
            "OBSCommand": {
                // 0 = Disable; 1 = Enable
                "Enabled": 1,
                // Execute of OBSCommand
                "Execute": "OBSCommand.exe",
                // Path to OBSCommand where the Excute is located
                "Path": "C:\\Program Files\\obs-studio\\bin\\64bit\\OBSCommand",
                // Set things over OBSCommand via OBS-WebSocket
                "Set": {
                    // Change the Value of a Source to the Window Title
                    "Title": {
                        // 0 = Disable; 1 = Enable
                        "Enabled": 1,
                        // Scene Collection of OBS
                        "scene_collection": "Parsec__Fullscreen",
                        // Source ID that going to be change
                        "sourceName": "Game_Name"
                    }
                }
            },
            "Websocket": {
                // Local IP for OBS-Websocket (can be change)
                "IP": "127.0.0.1",
                // Password for Websocket (can be change)
                "Password": "123456789",
                // Port for OBS-Websocket (can be change)
                "Port": "4444"
            }
        },
        "Prevent": {
            // 0 = Disable; 1 = Enable
            "Keys": 0,
            // 0 = Disable; 1 = Enable
            "Rightclick": 1
        },
        "Projector": {
            // Automatically start OBS Projector; 0 = Disable; 1 = Enable; https://github.com/Palakis/obs-websocket/blob/4.x-current/docs/generated/protocol.md#openprojector
            "Auto_Start": 1,
            // 0 = Disable; 1 = Enable
            "Enabled": "1",
            // ...
            "Mode": "Fullscreen",
            // 0 = Display 1; 1 = Display 2; 2 = Dsiplay 3 and so on...
            "Monitor": 0,
            // Preview, Source, Scene, StudioProgram or Multiview
            "Type": "Preview"
        }
    },
    "Window": {
        // Options for the Group Window; 0 = Disable; 1 = Enable
        "Options": {
            "Auto_Attach": 1,
            "Auto_Focus": 0,
            "Auto_Start": 0,
            "Block_Keys": 1,
            "ClipCursor": 0,
            "Display_Mode": 1,
            "ExStyle": 1,
            "Move": 1,
            "Settings": 1,
            "Size": 1,
            "Style": 1
        },
        "Set": {
            // https://docs.microsoft.com/en-us/windows/win32/winmsg/extended-window-styles
            "ExStyle": {
                "WS_EX_LEFT": 1,
                "WS_EX_LTRREADING": 1,
                "WS_EX_RIGHTSCROLLBAR": 1,
                "WS_EX_WINDOWEDGE": 1
            },
            // Position of Window for Select Mode 1
            "Pos": {
                // X-Coordinate of Window
                "X": 6,
                // Y-Coordinate of Window
                "Y": 90
            },
            // Size of Window for Select Mode 1
            "Size": {
                // Height of Window
                "Height": 900,
                // Width of Window
                "Width": 1600
            },
            // https://docs.microsoft.com/en-us/windows/win32/winmsg/window-styles
            "Style": {
                "WS_BORDER": 0,
                "WS_CLIPSIBLINGS": 1,
                "WS_DLGFRAME": 0,
                "WS_MINIMIZEBOX": 1,
                "WS_OVERLAPPED": 1,
                "WS_SYSMENU": 1,
                "WS_VISIBLE": 1
            }
        }
    }
}

```
### windows.json

More Details will coming soon...

```javascript
{
    "Gang Beasts":{
	// Path to the Game Folder
        "Path":..\Steam\\steamapps\\common\\Gang Beasts",
	// Execute of the Game
        "Execute":"Gang Beasts.exe",
	// Start in Window Mode
        "Parameters":"-windowed",
	// It is recommended and for some Games required to start over Steam. In this case add the AppID which you can find when you visit the Steam Store
        "Steam":{
            "AppID":"285900"
        },
	// https://docs.microsoft.com/en-us/windows/win32/winmsg/window-styles
        "Style":{
            "WS_BORDER":0,
            "WS_CLIPSIBLINGS":1,
            "WS_DLGFRAME":0,
            "WS_SYSMENU":1,
            "WS_VISIBLE":1,
            "WS_MINIMIZEBOX":1,
            "WS_OVERLAPPED":1
        },
	// https://docs.microsoft.com/en-us/windows/win32/winmsg/extended-window-styles
        "ExStyle":{
            "WS_EX_WINDOWEDGE":1,
            "WS_EX_LEFT":1,
            "WS_EX_LTRREADING":1,
            "WS_EX_RIGHTSCROLLBAR":1
        }
    }
}
```
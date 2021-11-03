# Copy & Paste

### That is how the Structure looks like

```javascript
"Settings":{
    // Path/Filename.Extension
    "C:\\Example.txt.backup":{
        "Methode":"StringReplace",
        // Path/Filename.Extension
        "Destination":"C:\\Example.txt",
        "Overwrite":"1"
    }
}
```

The Result is that the File at `C:\Example.txt.backup` gets copy to `C:\Example.txt`

### Example for the Game [Visage](https://store.steampowered.com/app/594330/Visage/)
* NOTE FOR ME - Need a Game that actually requires this Methode for example *.dat File.

```javascript
"Settings":{
    "C:\\Users\\USERNAME\\AppData\\Local\\Visage\\Saved\\Config\\WindowsNoEditor\\GameUserSettings.ini.backup":{
        "Methode":"CopyPaste",
        "Destination":"C:\\Users\\USERNAME\\AppData\\Local\\Visage\\Saved\\Config\\WindowsNoEditor\\GameUserSettings.ini",
        "Overwrite":"1"
    }
}
```
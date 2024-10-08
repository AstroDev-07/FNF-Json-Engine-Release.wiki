# Main Menu State
to edit the main menu, you can access ```modfiles/json/Menu```

# Folder Structure
```Menu``` has three json files:

```MenuImage.json```

```MenuOptions.json```

```MenuState.json```

# MenuImage.json
```MenuImage.json``` contains the data for the main menu background images:

```
{
    "BackGround": "menuBG",
    "BackGroundMagenta": "menuBGMagenta"
}
```

```BackGround```: Refers to the intial background.

```BackGroundMagenta```: refers to the flash image when an item is selected, i reccomend you keep it the same as ```BackGround```.

# MenuOptions.json
```MenuOptions.json``` has quite a few entries, here is the structure:

```
{
    "IncludeStoryMode": false,
    "IncludeFreeplay": true,
    "IncludeMods": false,
    "IncludeAwards": false,
    "IncludeCredits": true,
    "IncludeDonos": false,
    "IncludeOptions": true,
    "AllowDebug": true
}
```

```IncludeStoryMode```: Whether to include the story mode button or not.

```IncludeFreeplay```: Whether to include the freeplay button or not.

```IncludeMods```: Whether to include the mods button or not.

```IncludeAwards```: Whether to include the awards button or not.

```IncludeCredits```: Whether to include the credits button or not.

```IncludeDonos```: Whether to include the donation button or not.

```IncludeOptions```: Whether to include the options button or not.

```AllowDebug```: Whether or not the player can access the debug menu by pressing ```7```

# MenuState.json
This controls the other features of the main menu:

```
{
    "EngineName": "Json Engine BETA ",
    "EngineVer": "0.0.1",
    "BGMusic": "freakyMenu",
    "CancelSound": "cancelMenu",
    "ConfirmSound": "confirmMenu",
    "ScrollSound": "scrollMenu"
}
```

```EngineName```: The Name of the Engine

```EngineVer```: The version of the Engine

```BGMusic```: The menu music that you want to play

```CancelSound```: The sound that plays when you hit ```ESC```

```ConfirmSound```: The sound that plays whenever you hit ```ENTER```

```ScrollSound```: The sound that plays when you select menu items.

# Final words
That's everything for ```MainMenuState``` for now!

In the future i will let you customise the buttons through a json.

[Home](Home/Index)
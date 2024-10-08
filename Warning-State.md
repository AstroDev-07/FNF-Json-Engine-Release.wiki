# Warning State
The Warning state is the state that opens when you first launch a mod, which let's you know about flashing lights etc.
In this engine the text shown can be modified to your liking.

# Modding WarningState
To mod this state navigate to ```modfiles/json/WarningState``` and inside you will see two files:

```WarningState.json``` and ```WarningText.json```

# WarningState.json
This state controls whether the warning screen should be shown or not, to have it show make sure your file looks like this:

```
{
    "GoToWarnScreen": true
} 
```

This means that warning state will load every time the game is opened, similarly changing the line to ```"GoToWarnScreen": false``` will mean that it simply loads into TitleState.

# WarningText.json
This file handles the actual text you see and looks like this:

```
{
    "TextToShow": "Hey, watch out!\n This Mod contains some flashing lights!\n Press ENTER to disable them now or go to Options Menu.\n Press ESCAPE to 
     ignore this message.\n\n Please note that this engine is STILL IN BETA so there are chances things will fuck up, if they do please file a bug report 
     on the github, thx. \n\n You've been warned!"
}
```
This text can be edited quite simply by changing the text within the quotations, use ```\n``` for new line.

# Final Words
The state can be exited by pressing ```ESC```

[Home](Home-Index)

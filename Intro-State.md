# Intro State
Intro state is the intro of fnf, where you get to the title screen, most elements can be changed and i will go over the json structure here.

# Folder Structure
Inside ```modfiles/json/Intro``` there are four json files:

```IntroState.json```

```IntroText.json```

```MenuImages.json```

```ModName.json```

i will explain what these are for now.

# IntroState.json
```IntroState.json``` contains most of the data for the title screen, here is it's structure, i will then explain each json section:

```
{
    "IntroMusic": "freakyMenu",
    "EnterSound": "confirmMenu",
    "CustomBG": true,
    "BackGround": "menuDesat",
    "AllowDefaultLogo": false,
    "AllowDefaultGF": false
}
```

```IntroMusic```: This refers to the music that will play in the intro, by default it is set to ```freakyMenu```, custom menu music should be built into ```assets/shared/music``` and can use ```.ogg``` or ```.mp3``` although i reccomend ```.ogg```.

```EnterSound```: This refers to the sound that plays whenever you press enter, by default it is set to ```confirmMenu```.

```CustomBG```: This is a bool on whether to have a custom background or not, if this is set to ```false``` then the subsequent fields will not take effect.

```BackGround```: This refers to your background image, it should be located in ```assets/shared/images``` and should be a ```.png```.

```AllowDefaultLogo```: This is a bool to decide whether or not ```logoBumpin``` is displayed.

```AllowDefaultGF```: This decides whether GF will show on the main menu.

# IntroText.json
This is for the initial introText:

```
{
    "Creator": "AstroDev",
    "Credit": "Psych Engine"
}
```

```Creator```: Self explanitory, the creator of the mod

```Credit```: Please do not change this value, as it's to credit psych engine, which this engine is built off.

This will be displayed as:

```
{Creator} Presents
Built off of:
{Credit}
```

# MenuImages.json
This contains the data for ```logoBumpin``` and ```gfDanceTitle```:

```
{
    "LogoImage": "logoBumpin",
    "LogoX": 0,
    "LogoY": 0,
    "GFImage": "gfDanceTitle",
    "GFX": 175,
    "GFY": 50
}
```
This hasn't 100% been tested as i do not have any replacement files yet.

# ModName.json
This is the final part of the intro sequence before it transitions to ```TitleState.hx```:

```
{
    "LineOne": "FNF",
    "LineTwo": "JSON",
    "LineThree": "Engine"
}
```
This is easy to edit, the data in here will be displayed as:

```
{LineOne}
{LineTwo}
{LineThree}
```

# Final Words
That's everything for ```IntroState```!

[Home](Home-Index)
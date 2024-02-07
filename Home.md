# AsciiEngine Docs
**Incomplete as of 2/7/24**\
This will probably not be updated at the same speed as the code. If you notice any differences create an issue. Thanks!

## Table of Contents:
* Engine
  * Variables
  * Function
* Screen
  * Variables
  * Functions
* Debug

# Engine
All of the functions and public variables defined inside of the Engine class
## Variables
All of the public variables contained in Engine
### keyPress
`Dictionary<int,bool> keyPress`\
Items are true the first update the key is pressed.\
Example Usage:\
`bool aPressed = keyPress[(int)SDL_Keycode.SDLK_A]`
### keyRelease
`Dictionary<int,bool> keyPress`\
Items are true the first update the key is released.\
Example Usage:\
`bool aReleased = keyReleased[(int)SDL_Keycode.SDLK_A]`
### keyDown
`Dictionary<int,bool> keyPress`\
Items are true if the key is held down.\
Example Usage:\
`bool aHeld = keyDown[(int)SDL_Keycode.SDLK_A]`
### textInput
`string textInput`\
The combined string of all keyboard inputs.\
Example Usage:
```
SDL_StartTextInput(); //enables text input reading
string textBox = textInput
SDL_StopTextInput(); //disables text input reading
```
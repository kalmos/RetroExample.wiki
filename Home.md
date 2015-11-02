#Retro Example wiki

##What's this
Retro Example are small example using Retro Engine, a homemade 2D engine.
their purpose are to show how to use it and what can be done with it.

##Retro Engine
Retro Engine is project I started during 2011. First it was only for learning OpenGL basis and running the same code on a DS and Linux (you can still find part of this in SL/EngineDefine.h. SL was the old project name based on mine: Stefas Lucas).
Then it become an engine for doing snes (and other old system) like effect on computer.
It can:
* Manage sprite.
* Manage lightning using sprite (https://www.youtube.com/watch?v=ReMAsEMrvOk).
* Print text using an old font system (will be upgraded).
* Handle utf-8 string.
* Render mod 7 like effect (https://www.youtube.com/watch?v=KcKcrI7i7Nc).
* Use TileMap.
* Use Color Swapping.
* Use Shader Per Object.
* Use post treatment shader.
* Handle gravity.
* Handle Colision.

and with that, it come with his own List and Vector system.
all this was done using pure C, and I'm still working on it. so if through those example or you own usage you'll see anything that's not in the todo list, please report it.

I won't provide Retro Engine Sources for now. it's useless to ask me to. but if you want to know how some part are working, you still can ask.

##Compilation requirement
you will need CMake 2.6.0 or greater, SDL (used for the window and event system). my usage of CMake is still a bit odd, you won't have any problem with linux or window but with OS X you will need to have a static version.

##Compilation process
Run CMake as usual, if it's not installed, put SDL and Retro Engine where the CMake tell you and everything should work.

##Todo

RetroEngine:
* Add some missing function for using custom file.
* Error system.
* Add a compiled version with assert and Debug message support.
* Add OSX X86, Linux X86 and Windows X86_64.

RetroExemple:
* Change Example name by what their are instead of what game their mimic.
* Add a small description of what example are.
* Write commentary describing latest example.
* Correct the Rayman example.
* Improve this wiki.
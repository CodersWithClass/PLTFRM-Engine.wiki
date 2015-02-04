Welcome to the PLTFRM-Engine wiki!

***Important: Due to declining popularity, our game, _Flippy the Penguin_, will be suspended until further notice. PLTFRM development is delayed, but the game engine should be complete before May.

PLTFRM is a Python-based physics engine specifically geared towards platforming games. It is currently in early Alpha development and is expected to transition to Beta development around January or February 2015. It will include the ability to import custom levels, character and object sprites, music, and sound effects from a single file.

Currently, PLTFRM supports these features:
* **Realistic physics**, including accurate free-fall mechanics, friction, and acceleration
* **Smooth camera panning** that tracks the player
* **Player state machine** to quickly and easily assign different sprites and sound effects to various actions performed by the player
* **Animated player sprites** made from a sprite sheet, and assigned to different states through a "sprite palette"

The following features are planned for the near future:
* **Importing of level files** through a common file type/data structure
* **Background(s)** imported through the level file that will scroll with a parallax effect
* **User-created level objects** that can have customizable physical properties and effects on the player

The following features are tentative or planned for the far future:
* **Level editor** that gives an intuitive, graphical interface to creating game levels
* **Streamlining of the level file data structure** to allow combining the physical properties of multiple objects
* **Creating custom game objects**, which will undoubtedly come with the completion of the above item
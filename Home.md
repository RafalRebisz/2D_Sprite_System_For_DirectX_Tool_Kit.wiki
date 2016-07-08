Welcome to the 2D_Sprite_System_For_DirectX_Tool_Kit wiki!

This page is still under development and the layout may change more information and tutorials will be added soon 

This is a collection of helper classes to write 2d c++ games with DirectX Tool Kit please see 

[DirectXTK](https://github.com/Microsoft/DirectXTK/wiki) 

[Getting Started with directXTK](https://github.com/Microsoft/DirectXTK/wiki/Getting-Started)

[Basic Game Loop](https://github.com/Microsoft/DirectXTK/wiki/The-basic-game-loop)

[Adding DirectXTK](https://github.com/Microsoft/DirectXTK/wiki/Adding-the-DirectX-Tool-Kit)


This code doesn't change or limit the way DirectX Toll Kit Sprites work it's a collection of simple wrapper classes to create/load sprites, tile sheets, and animation. Everything that can be done with sprites in DirectX Toll Kit apply's to sprites created by this code

How to add this code to project:

Assuming you followed the tutorials in the links and you have at least Basic game loop and DirectXToolKit added

right click on your solution in solution explorer and select Add->NewProject
![Image](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/projectCreation1.png)

from the drop down on left select

Visual++ -> Win32 -> Win32 Console Application name your project (for this tutorial I've named it "SpriteSystem") and click "OK" at the bottom right
![Image](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/projectCreation2.png)

When Application Wizard window pops up select next
![Image](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/projectCreation3.png)

Select "Static Library" and deselect 

"Precompiled Header" 

"Security Development Lifecycle (SDL) Checks" 

click finish
![Image](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/projectCreation4.png)

You new project should be added to solution.

Next Step:

Adding 2D_Sprite_System_For_DirectX_Tool_Kit classes to "SpriteSystem" project

Right click on "SpriteSystem" and select Add-> Existing Item
![Image](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/projectCreation5.png)

Navigate to the folder with "2D_Sprite_System_For_DirectX_Tool_Kit" files, select all files and click Add
![Image](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/projectCreation6.png)


Next Step:

Adding include directories and references to "SpriteSystem", this is the same process as in adding "DirectX Tool Kit" tutorial

First add reference of "DirectX Tool Kit"

In Visual Studio 2015 right click on your "SpriteSystem" project select Add->Reference
![Image](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/projectCreation7.png)

When add reference window shows up select DirectX Tool Kit  and click "OK" in bottom right corner
![Image](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/projectCreation8.png)


In Visual Studio 2013 right click on your SpriteSystem project select properties
![Image](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/projectCreation9.png)

on the left select CommonProperties -> References click on AddReference and select DirectX Tool Kit
![Image](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/projectCreation10.png)

Click Ok button toclose window and save changes


Now set include directories in your "SpriteSystem" project

Right click on "SpriteSystem" project and select Properties

1. Expand ConfigurationProperties on the left

2. Click on C/C++ 

3.In the window on the right click on "Additional Include Directories", click on drop down button to the right
 and edit directories this is the "inc" folder of DirectX Tool Kit, just as in Adding DirectXTK tutorial [Here](https://github.com/Microsoft/DirectXTK/wiki/Adding-the-DirectX-Tool-Kit)

After setting directories click Ok to close window and save changes

Next Step:

Adding include directories and references to "BasicGameLoop" (Win32Game) project

Add reference of "SpriteSystem"

In Visual Studio 2015 right click on your Basic Game Loop (Win32Game) project select Add->Reference

When add reference window shows up select "SpriteSystem"  and click "OK" in bottom right corner


In Visual Studio 2013 right click on your "SpriteSystem" project select properties

on the left select Common Properties -> References click on AddReference but this time select your SpriteSystem project

Set include directories of "SpriteSystem"  "Basic Game Loop" (Win32Game) project

right click on Basic Game Loop (Win32Game) and select properties

1. Expand ConfigurationProperties on the left

2. Click on C/C++ 

3. in the window on the right click on Additional Include Directories click on drop down button to the right
   and edit directories, this is the folder where "2D_Sprite_System_For_DirectX_Tool_Kit" files are

Click Ok to close window and save changes

Last Step:

Adding include files to pch.h file, process is the same as adding include files in Adding DirectXTK tutorial 

Go to pch.h file and include

"Sprite.h"

"TileSheetSprite.h"

"FlipBookSprite.h"

"SpriteHelpelrs.h"

If is set correctly the project will compile


TileSheetSprite Class

This tutorial assumes you followed the [Adding Code](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/wiki/Adding-Code) and  [Sprite ](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/wiki/Sprite) tutorial

TileSheetSprite this class inherits all data members from Sprite and extends it providing interface to create and render parts "Tiles" of the texture. Tiles are defined as "Tile" structure, it contains data members such as RECT structure witch represents the desired rectangle "part" of texture to render, cached tile width and height, although this can be calculated from the RECT values it is only 8 bytes, witch is a good reason to calculate and cache this when tile is created.

There are several ways to create tiles 

1 Tile sheet "Textue" can be sliced in to tiles of equal size, member method SliceTileSheet and its overloaded version can be used for this task, here are their definitions:

Pass in desired tile size and this method will create tiles for you, the tile sheet size must be a power of two and care must be taken as Texture must be divisible by tile size, that is texture width must be divisible by tile width, and texture height must be divisible by tile height.

```c++
virtual void SliceTileSheetSprite(unsigned int tileSizeX, unsigned int tileSizeY);
```

Here is the overloaded version it does exactly the same thing, however it allows to specify number of elements to create, again care must be taken as tiles must be in range of texture

```c++
virtual void SliceTileSheetSprite(unsigned int nrOfElements, unsigned int tileSizeX, unsigned int tileSizeY);
```

2 Tiles can be created manually CreateSpriteTiles and CreateSpriteTile methods can be used for this task, here are their definitions:

Pass in the array of pre-defined source rectangles along with number of elements in array and this method will create tiles for you, again care must be taken tiles must be in range of texture

```c++
virtual void CreateSpriteTiles(RECT tileRect[], unsigned int nrOfElements);
```

similar to the above method but creates only one tile

```c++
virtual void CreateSpriteTile(const RECT& tileRect);
```

3 Tiles can be loaded from text file, you can specify number of tiles and their size in text file and call LoadSpriteTilesFromFile member method passing in file name, files can be placed in any folder as you can pass in the entire file path and file name, however the default folder is the "main entry point solution" (Win32Game) project. The file signature can be found along with SpriteSystem project files [Link](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/SpriteSystemFiles/___TileSheetSpriteTilesDataFileFormat.txt). Here is the method definition:

```c++
virtual void LoadSpriteTilesFromFile(std::string fileName);
```


How to use this code:

Creating instance and setting texture of TileSheetSprite is the same as with Sprite class, this tutorial is a continuation of Sprite tutorial [Rendering Sprite](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/wiki/Sprite)


Navigate to Game.h file and at the bottom of class in private section add:

```c++
std::unique_ptr<TileSheetSprite> m_tileSheetSprite;
```

In Game.cpp file at the bottom of CreateDevice member function add : 

```c++
m_tileSheetSprite.reset(new TileSheetSprite());
```

```c++
m_tileSheetSprite->CreateSprite(m_texture, "TileSheetSprite");
```

Remember that the texture must be loaded first !! We will use the same texture we've loaded for Sprite class to save memory

In Game.cpp file in OnDeviceLost member method add:

```c++
m_tileSheetSprite.reset();
```


To create a tiles, in Game.cpp file in CreateDevice member function below
```c++ 
m_tileSheetSprite->CreateSprite(m_texture, "TileSheetSprite");
```
 Add following code:

```c++
// The size of tiles on tile sheet provided in tutorial is 50x50 
m_tileSheetSprite->SliceTileSheetSprite(50,50); 
```

To render a TileSheetSprite in Game.cpp in Render method add 

```c++
m_tileSheetSprite->Render(m_spriteBatch.get(), SimpleMath::Vector2(300, 50));
```

compile and run the code and you will see one tile with number 0 rendered on the right of Sprite


To switch to a different tile you can call "SetSpriteTileToRender" passing in tile index remember tile indexing starts at 0.

You can also switch frames over the time, to do this in Game.cpp file in CreateDevice member function below 

```c++
m_tileSheetSprite->SliceTileSheetSprite(50,50);
``` 
Add following code:

```c++
m_tileSheetSprite->SetAnimationSpeed(1.0f); // 1.0 is one second
``` 

now in  Game.cpp in Update member function below "elapsedTime;" Add:

```c++ 
m_tileSheetSprite->UpdateAnimation(elapsedTime);
```

compile and run the code you should see now the rendered tile switch every second, tile animation will loop automatically you can switch this of by calling `m_tileSheetSprite->SetLoopAnimation(false);`


To create tiles from array of rectangles replace the
```c++ 
m_tileSheetSprite->SliceTileSheetSprite(50,50);
```

with following code:

```c++
const unsigned int numTiles = 5;

RECT tiles[numTiles];

// Define tile index 0
tiles[0].top = 0;
tiles[0].bottom = 50;
tiles[0].left = 0;
tiles[0].right = 50;

// Define tile index 1
tiles[1].top = 0;
tiles[1].bottom = 50;
tiles[1].left = 50;
tiles[1].right = 100;

// Define tile index 15
tiles[2].top = 150;
tiles[2].bottom = 200;
tiles[2].left = 150;
tiles[2].right = 200;

// Define tile index 10
tiles[3].top = 100;
tiles[3].bottom = 150;
tiles[3].left = 100;
tiles[3].right = 150;

// Define tile index 4
tiles[4].top = 50;
tiles[4].bottom = 100;
tiles[4].left = 0;
tiles[4].right = 50;

m_tileSheetSprite->CreateSpriteTiles(tiles, numTiles);
```

Compile and run the code to see the results.

You can also define one tile and call 
```c++
m_tileSheetSprite->CreateSpriteTile(tile);
```
instead.


Loading tiles from text file:

As mentioned earlier tiles can be be loaded from text file, this is very similar to creating tiles from array of rectangles but you define the rectangles in text file instead.

To begin please download text [FILE](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/TilesDefinitions.txt) and add it to the assets

Navigate to Game.cpp file and replace this code:
```c++
const unsigned int numTiles = 5;

RECT tiles[numTiles];

// Define tile index 0
tiles[0].top = 0;
tiles[0].bottom = 50;
tiles[0].left = 0;
tiles[0].right = 50;

// Define tile index 1
tiles[1].top = 0;
tiles[1].bottom = 50;
tiles[1].left = 50;
tiles[1].right = 100;

// Define tile index 15
tiles[2].top = 150;
tiles[2].bottom = 200;
tiles[2].left = 150;
tiles[2].right = 200;

// Define tile index 10
tiles[3].top = 100;
tiles[3].bottom = 150;
tiles[3].left = 100;
tiles[3].right = 150;

// Define tile index 4
tiles[4].top = 50;
tiles[4].bottom = 100;
tiles[4].left = 0;
tiles[4].right = 50;

m_tileSheetSprite->CreateSpriteTiles(tiles, numTiles);
```

with following code:
```c++
m_tileSheetSprite->LoadSpriteTilesFromFile("TilesDefinitions.txt");
```

Compile and run the code to see the same result but this time tiles are loaded from text file pew !!


The Tiles File Definition:

NOTE: 

The only white space allowed in file, is the white space separating a tile values, this may be updated in future but for now please use white space only to separate the values


The first line in file is the number of tile definitions, both must match if there is more definitions, code is going to load only the ones in range specified by this value and the rest will be discarded, if number is higher than a number of definitions the code will crash.

Second line is the Separation line "Dummy Line" this line is discarded it can be left blank or can be used as a comment but it cannot contain white spaces

At next line the first tile definition begins, tile values must be defined in two lines, 

the first line is top and bottom of tile RECT, values must be separated by white space

and the second line is left and right of tile RECT, values must be separated by white space

if you want to specify more than one tile RECT than a separation line between each tile must be presented.

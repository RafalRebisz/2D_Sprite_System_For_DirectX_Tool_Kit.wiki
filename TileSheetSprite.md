TileSheetSprite Class

This tutorial assumes you followed the [Adding Code](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/wiki/Adding-Code) and  [Sprite ](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/wiki/Sprite) tutorial

TileSheetSprite this class inherits all data members from Sprite and extends it providing interface to create and render parts "Tiles" of the texture. Tiles are defined as "Tile" structure, it contains data members such as RECT structure witch represents the desired rectangle "part" of texture to render, cached tile width and height, although this can be calculated from the RECT values it is only 8 bytes, witch is a good reason to calculate and cache this when tile is created.

There are several ways to create tiles 

1 Tile sheet "Textue" can be sliced in to tiles of equal size, member method SliceTileSheet and its overloaded version can be used for this task, here are their definitions:

pass in desired tile size and this method will create tiles for you, the tile sheet size must be a power of two and care must be taken as Texture must be divisible by tile size, that is texture width must be divisible by tile width and texture height must be divisible by tile height.

`virtual void SliceTileSheet(unsigned int tileSizeX, unsigned int tileSizeY);`

Here is the overloaded version it does exactly the same thing, however it allows to specify number of elements to create, again care must be taken as tiles must be in range of texture

`virtual void SliceTileSheet(unsigned int nrOfElements, unsigned int tileSizeX, unsigned int tileSizeY);`

2 Tiles can be created manually CreateTiles and CreateTile methods can be used for this task, here are their definitions:

Pass in the array of pre-defined source rectangles along with number of elements in array and this method will create tiles for you, again care must be taken tiles must be in range of texture

`virtual void CreateTiles(RECT tileRect[], unsigned int nrOfElements);`

similar to the above method but creates only one tile

`virtual void CreateTile(const RECT& tileRect);`

3 Tiles can be loaded from text file, you can specify number of tiles and their sizes in text file and call LoadTilesFromFile member method passing in file name, files can be placed in any folder as you can pass in the entire file path and file name, however the default folder is the "main entry point solution" (Win32Game) project. The file signature can be found along with SpriteSystem project files [Link](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/SpriteSystemFiles/___TileSheetSpriteTilesDataFileFormat.txt). Here is the method definition:

`virtual void LoadTilesFromFile(std::string fileName);`


How to use this code:

/** Future content will be added soon **/
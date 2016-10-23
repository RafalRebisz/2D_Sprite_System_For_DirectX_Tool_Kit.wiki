(This Page Is Currently Under Development And May Be Incomplete Or May Change)

GridTileMap Class

This tutorial will assume that you have followed the [TileSheetSprite](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/wiki/TileSheetSprite)tutorial


Grid tile map allows build the game world or level out of small, regular-shaped images called tiles.
Supports multiple, layers tile collisions and scrolling. It inherits from tile sheet sprite, the process of loading or creating sprite tiles is the same, tile maps are stored in text (ASCII) file, these files can be created manually, or you can create tile maps along with sprite tiles in Tile Map Editor app that I'm hosting along with sprite system on GitHub [HERE](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/tree/master/TileMapEditior).

Grid tile map is implemented as a class template this allows the use of different tile types, "GridTileMapTile" is the base class that other tile types should inherit from, it implements the minimum witch is the sprite tile index, tile position, and tile collision.

How to use:

FlipBookSprite class

The FlipBookSprite class inherits from TileSheetSprite it inherits only a part of TileSheetSprite members however it provides interface to create tiles animations. Each animation is represented by Animation structure, the structure contains the ID of animation, ID of animation to loop to, animation current frame, animation speed and a vector containing indexes of tiles comprising the animation.

Since the system is based on tile sheet there is no support for single frames, and given animation frames must be contained in one tile sheet. 

This tutorial is a continuation of [Rendering Sprite](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/wiki/Sprite) and [TileSheetSprite](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/wiki/TileSheetSprite) tutorial

How to use this code:

Navigate to Game.h file and in private section add

```c++
std::unique_ptr<FlipBookSprite>	m_flipBookSprite;
```


In Game.cpp file in CreateDevice method add

```c++
m_flipBookSprite.reset(new FlipBookSprite());
```

Since the FlipBookSprite is based on TileSheetSprite the proccess of creating tiles and sprite is the same.

In Game.cpp file in CreateDevice method add

```c++
// Remember texture must be loaded first ! Again I'm using the same texture as for Sprite and TileSheetSprite
m_flipBookSprite->CreateSprite(m_texture, "FlipBookSprite");

// I will slice entire sheet for this tutorial
m_flipBookSprite->SliceTileSheetSprite(50, 50);
```


In Game.cpp file in OnDeviceLost method add:

```c++
m_flipBookSprite.reset();
```


Loading animation definition file

The animations can only be created from text file. There are two ways to define animation I called them "Range" and "Sequence". The "Range" method should be used if animation frames are inline on the tile sheet. However it may happen that the animation frames are not inline, for that reason the "Sequence" method exist, both of these methods can be defined and mixed in one text file.

please download and place Animation Definition [FILE](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/AnimationDefinition.txt) in your (Win32Game) project folder


Navigate to Game.cpp an in CreateDevice below this code 
```c++
m_flipBookSprite->SliceTileSheetSprite(50, 50);
```

add following:

```c++
m_flipBookSprite->LoadAnimationFile("AnimationDefinition.txt");
```

now navigate to Game.cpp Render method and add
```c++
m_flipBookSprite->Render(m_spriteBatch.get(), SimpleMath::Vector2(300, 150));
```

In Game.cpp Update method add 
```c++
m_flipBookSprite->UpdateAnimation(elapsedTime);
```

compile and run the code below the tile sheet sprite you should see FlipBookSprite rendered there are only two animations defined the first animation will loop to second animation and the second animation will loop it self.


The Animation Definition File

NOTE:  The animation definition file cannot contain white spaces

The first line in file is the number of animations, second line is the separation line and after this line the first animation data is defined. multiple animations data must be separated by "Dummy line" that can contain no white spaces

If you open the AnimationDefinition file you will see two animations defined, the first animation is using the "Range" method to specify animation frames as the tiles it uses are inline, however the second animation is made of shuffled tiles and therefore it uses the "Sequence" method to define frames.

Tour of the text file:

lets look closer at first animation definition

//////////////////////////

**AnimationOne** -> this is the ID of "this" animation

**AnimationTwo** -> this is the ID of animation to loop to

**1.0**          -> this is the speed of animation 1.0 is one second

**Range**         -> This is the keyword used to specify method used when defining frames

**0**             -> this is the range minimum "First frame"

**9**            -> this is the range maximum "Last frame"


notice the keyword Range and two following values minimum and maximum. the keyword can start with capital letter or not 


now lets look at second animation 

//////////////////////////

**AnimationTwo** -> this is the ID of "this" animation

**NONE**         -> this animation doesn't loop to next animation, therefore it must be specified as capitalised NONE

**0.1**          -> this is the speed of animation 1.0 is one second

**Sequence**    -> the keyword this time is Sequence

**10,12,15,11,13,14;**  -> the sequence of frames, each frame must be separated by colon, it cannot contain white spaces and must be terminated by semicolon

Go ahead and change the NONE keyword to AnimationOne save text file and run the code you will see animations looping one to another.


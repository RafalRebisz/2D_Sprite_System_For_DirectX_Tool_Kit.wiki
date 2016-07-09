Sprite Class

Sprite class is the simplest representation of game sprite it wraps attributes such as sprite width/height, and a pointer to a texture. Aggregation is used in order to provide a way to reuse texture and save memory, external functions are provided to load textures of DDS and PNG type, these functions are declared in SpriteHelpers.h file.


This tutorial assumes you followed [Adding Code](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/wiki/Adding-Code) tutorial



Navigate to Game.h file and at the bottom of class in private section add:

`Microsoft::WRL::ComPtr<ID3D11ShaderResourceView> m_texture;`

`std::unique_ptr<Sprite> m_basicSprite;`

`std::unique_ptr<DirectX::SpriteBatch> m_spriteBatch;`

To load textures use functions declared in SpriteLoaders namespace in SpriteHelpers.h file, call "LoadDDSSprite" to load direct draw texture, call "LoadPNGSprite" to load .png texture.

For this tutorial I will use DDS texture but nothing changes for PNG textures, except the way you render it with SpriteBatch. As mentioned in [Sprites and Textures Tutorial](https://github.com/Microsoft/DirectXTK/wiki/Sprites-and-textures) png sprites uses "straight alpha" where SpriteBatch assumes you are using "premultiplied alpha" therefore you will have to make use of the CommonStates factory to provide desired blend state

Texture for this tutorial can be found [HERE](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/TestSprite.dds?raw=true) and the same texture in .png format can be found [HERE](https://github.com/RafalRebisz/2D_Sprite_System_For_DirectX_Tool_Kit/blob/master/Tutorial%20FIles/TestSprite.png)
 

There are two ways to create Sprite

1. Instantiate Sprite class with default constructor and set it's texture and ID by calling "CreateSprite" member method

2. Instantiate Sprite class passing in texture and ID to overloaded constructor. 

Both require texture to be already loaded.

Load Texture:

In Game.cpp file at the bottom of CreateDevice member function add :

`// Create SpriteBatch

m_spriteBatch.reset(new SpriteBatch(m_d3dContext.Get()));`

` // Load texture

SpriteLoaders::LoadDDSSprite(m_d3dDevice.Get(), m_texture.ReleaseAndGetAddressOf(), "TestSprite.dds");`


The first method of creating a Sprite:

` // instantiate Sprite object

m_basicSprite.reset(new Sprite());`

` // Create sprite

m_basicSprite->CreateSprite(m_texture,"ID of your sprite"));` 

Or you can use the second method instead:

`// instantiate and create sprite

m_basicSprite.reset(new Sprite(m_texture,"ID of your sprite"));`


In Game.cpp file in OnDeviceLost member method add

`m_texture.Reset();`

`m_basicSprite.reset();`

`m_spriteBatch.reset();`


In Game.cpp in Render member method under " // TODO: Add your rendering code here. " add:

`m_spriteBatch->Begin();`

`m_basicSprite->Render(m_spriteBatch.get(), SimpleMath::Vector2(50, 50));`

`m_spriteBatch->End();`


compile and run the program you should see a texture rendered to the screen
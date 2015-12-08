The `Application` class lets you set up the basic settings of your game.

The following table describes all fields you may need to change to customize your game.

| field         | description |
| :------------- | ------------- |
| **`APP_NAME`**  | The application name which will be shown as a window title  |
| **`PATH_TO_TEXTURES`** **`PATH_TO_AUDIO`** **`PATH_TO_FONTS`** | Full path to  where your textures, audios and fonts respectively are located. Should start with `./` and end with `/`. For example: `./assets/textures/`  |
| **`WIDTH`**  | The _width_ of the window (set in pixels)  |
| **`HEIGHT`**  | The _height_ of the window (set in pixels)  |
| **`targetFrameRate`**  | Normal rendering speed of your game. Note that this _does not guarantee_ the frame rate you set (for example, if the computer is too slow to handle your game, it may drop) (set in FPS)  |
| **`horizontalAxis`**  | This sets up your default horizontal movement buttons. Ordered from left to right. **Do NOT** change the length of the array, you may only modify its contents!  |
| **`verticalAxis`**  | This sets up your default vertical movement buttons. Ordered from bottom to top. **Do NOT** change the length of the array, you may only modify its contents!  |
| **`scenes`**  | An array of all scenes present in the game. Note, that you **must** explicitly add a scene to this array when you have created one! |
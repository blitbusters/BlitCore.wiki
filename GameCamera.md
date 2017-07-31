The `GameCamera` script should be attached to the **main camera** of your scene and handles setting up the right orthographic size and position. It also makes sure when moving the camera that it is placed on positions that makes sure sprites are rendered correctly.

## Properties

#### Pixels Per Unit

    public int pixelsPerUnit

The number of pixels that a unit should contain. If your game tiles are built up with 16x16 pixel tiles this value should be set to 16. If this value is not set the default value from the `BlitEngine` singleton is used.

### Target Height

    public int targetHeight

This is the target height in pixels that you want your canvas to be. The `BlitEngine` will the calculate the **closest** target height that can be set without causing sub-pixel scaling.
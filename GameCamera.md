The `GameCamera` script should be attached to the **main camera** of your scene and handles setting up the right orthographic size and position. It also makes sure when moving the camera that it is placed on positions that makes sure sprites are rendered correctly.

## Definition

    [RequireComponent(typeof(Camera))]
    public class GameCamera : MonoBehaviour 

## Properties

#### Pixels Per Unit

    public int pixelsPerUnit

The number of pixels that a unit should contain. If your game tiles are built up with 16x16 pixel tiles this value should be set to 16. If this value is not set the default value from the `BlitEngine` singleton is used.

#### Target Height

    public int targetHeight

This is the target height in pixels that you want your canvas to be. The `BlitEngine` will the calculate the **closest** target height that can be set without causing sub-pixel scaling. This means that there's no guarantee that you will get the target height you requested, instead you will get the closest height that will give you perfect rendering.

For example, with **16** `pixelsPerUnit` and **250** as `targetHeight` you will get the following setup for the most common desktop screens:

| Screen size | Width | Height | Zoom |
| ----------- | ----- | ------ | ---- |
| 1366x768    |   456 |    256 |    3 |
| 1920x1080   |   480 |    270 |    4 |
| 1280x800    |   400 |    267 |    3 |
| 1440x900    |   360 |    225 |    4 |

## Information properties

#### Screen

    public ScreenSetup screen

After the camera has setup it's current resolution you can access information regarding it from the `screen` property. Please note that the values are calculated and are not meant to be edited.

    ScreenSetup {
      public int width                 // The canvas width in pixels
      public int height                // The canvas height in pixels
      public int zoom                  // The current zoom level
      public float unitWidth           // The screen width in unity units
      public float unitHeight          // The screen height in unity units
      public float cameraWidth         // The orthographic camera width without zoom
      public float cameraHeight        // The orthographic camera height without zoom
      public float zoomedCameraWidth   // The orthographic camera width with zoom
      public float zoomedCameraHeight  // The orthographic camera height with zoom
    }
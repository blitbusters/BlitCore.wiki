This is the main singleton holding the global state of the game setup. Each scene should have a single GameObject with the `BlitEngine` script attached to it. 

## Properties

#### Pixels Per Unit

    public int pixelsPerUnit

The number of pixels that a unit should contain. If your game tiles are built up with 16x16 pixel tiles this value should be set to 16.

#### Aspect Style

    public AspectStyle aspectStyle (TopDown, Side)

This determines what aspect style the game has. `TopDown` should be used for classic Zelda-like games where the Y-axis gravity should be disabled.

#### Movement Style

    public MovementStyle movementStyle (FourWay, SixWay)

#### Search Style

    public SearchStyle searchStyle (Destroy, Search)

#### Pickup Style

    public PickupStyle pickupStyle (Auto, Manual)
This is the main singleton holding the global state of the game setup. Each scene should have a single GameObject with the `BlitEngine` script attached to it. 

## Definition

    public sealed class BlitEngine : Singleton<BlitEngine>

## Properties

#### Pixels Per Unit

    public int pixelsPerUnit

The number of pixels that a unit should contain. If your game tiles are built up with 16x16 pixel tiles this value should be set to 16.

#### Aspect Style

    public AspectStyle aspectStyle (TopDown, Side)

This determines what aspect style the game has. `TopDown` should be used for classic Zelda-like games where the Y-axis gravity should be disabled.

#### Movement Style

    public MovementStyle movementStyle (FourWay, SixWay)

Sets if character movement animations is based on **four** directions (up, down, left, right) or **six** directions (up, down, left, right, top-left, top-right)

#### Search Style

    public SearchStyle searchStyle (Destroy, Search)

Sets if container objects should be searched manually with an actions or if destroying the container will reveal the item. If `searchStyle` is set to `Search`, items within containers are destroyed together with the container if they haven't been picked up.

#### Pickup Style

    public PickupStyle pickupStyle (Auto, Manual)

Sets if items should be picked up automatically when the player passes over them or picking up an item should be done with a specific action.
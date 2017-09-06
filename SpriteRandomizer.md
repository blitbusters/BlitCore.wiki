The `SpriteRandomizer` is a script that lets you add an array of sprites to your GameObject (or `prefab`). When the GameObject is created it randomizes a sprite to use by the `SpriteRenderer`. This is very convenient for objects that have a single behaviour but have several visual variations.

## Definition

    [ExecuteInEditMode]
    [RequireComponent(typeof(SpriteRenderer))]
    public class SpriteRandomizer : MonoBehaviour 

## Properties

#### Threshold

The threshold for when one of the sprite variations should be used.

#### Sprites

The sprites available to randomize from. 
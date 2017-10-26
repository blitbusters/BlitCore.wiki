The `SpriteRandomizer` is a script that lets you add an array of sprites to your GameObject (or `prefab`). When the GameObject is created it randomizes a sprite to use by the `SpriteRenderer`. This is very convenient for objects that have a single behaviour but have several visual variations.

## Definition

    [ExecuteInEditMode]
    [RequireComponent(typeof(SpriteRenderer))]
    public class SpriteRandomizer : MonoBehaviour 

## Properties

#### Threshold

    [Range(0, 1)]
    public float threshold

The threshold for when one of the sprite variations should be used.

#### noDefault

    public bool noDefault

If the object should be destroyed if the threshold is not met. This can be used if there shouldn't be a default representation of the object.

#### Sprites

    public Sprite[] sprites

The sprites available to randomize from. 
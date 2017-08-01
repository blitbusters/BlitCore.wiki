Simple script for a GameObject with a `SpriteRenderer` that needs to fade in/out. The script uses co-routines to change that gamma value of the **color** of the `SpriteRenderer`.

## Definition

    [RequireComponent(typeof(SpriteRenderer))]
    public class FadingObject : MonoBehaviour

## Methods

#### FadeIn

    public void FadeIn ();

Fades in the `GameObject`. This method assumes that the gamma value of the sprite color is set to 0 before making the call.

#### FadeOut

    public void FadeOut ();

Fades out the `GameObject`. This method assumes that the gamma value of the sprite color is set to 1.0 before making the call.
Static class with extension methods to make working with the `BlitCore` classes simpler.

## Definition

    public static class GameExtensions

## GameObject Extensions

#### IsContainer

    public static bool IsContainer (this GameObject go)

Checks if the current `GameObject` has the [[ContainerObject]] script attached to it.

#### IsDestructible

    public static bool IsDestructible (this GameObject go)

Checks if the current `GameObject` has the [[DestructibleObject]] script attached to it.

#### IsDevice

    public static bool IsDevice (this GameObject go)

Checks if the current `GameObject` has a script implementing the [[IDevice]] interface attached to it.

#### GetContainer

    public static ContainerObject GetContainer (this GameObject go)

Gets the [[ContainerObject]] component of the current `GameObject`.

#### GetDestructible

    public static DestructibleObject GetDestructible (this GameObject go)

Gets the [[DestructibleObject]] component of the current `GameObject`.

#### GetDevice

    public static IDevice GetDevice (this GameObject go)

Gets the component implementing the [[IDevice]] interface of the current `GameObject`.

#### FadeIn

    public static void FadeIn (this GameObject go)

Fades in the current `GameObject` given that it has a [[FadingObject]] component attached to it.

#### FadeOut

    public static void FadeOut (this GameObject go)

Fades out the current `GameObject` given that it has a [[FadingObject]] component attached to it.

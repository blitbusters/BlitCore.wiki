Script for objects that move, for example NPC's and player objects.

## Definition

    [RequireComponent(typeof(Rigidbody2D))]
    public class MovingObject : MovableObject 

## Properties

#### Speed

    public float speed

The speed at which the object should move in the game.

#### External Movement

    public bool externalMovement

If the objects movement is controller by an external script, like a navigation or AI component.

## Virtual Methods

#### FixedUpdate

    protected virtual FixedUpdate ()

Takes the current value from the `protected` movement member and applies it to the objects `RigidBody2D`. This method can be overridden to change the default movement behavior.

#### TriggerAnimation

    protected virtual TriggerAnimation (Direction dir)

Triggers the animation for the given direction. As the `MovingObject` is a non animated object per default the base implementation is empty. For a script with build in animation triggering, please refer to [[MovingAnimatorObject]].
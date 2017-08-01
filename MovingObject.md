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
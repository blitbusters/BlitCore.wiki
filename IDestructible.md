Interface for objects that can be destroyed by players or NPC's.

## Definition

    public interface IDestructible

## Methods

#### Damage

    void Damage (int damage)

Causes the given amount of damage to the object. This may cause that the object calls the `Destroy` method internally.

#### Destroy

    void Destroy ()

Destroys the object.
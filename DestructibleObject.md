Script for an object that can be destroy by players or NPC's.

## Definition

    public class DestructibleObject : MonoBehaviour, IDestructible

## Properties

#### Hit Points

    public int hitPoints

Sets how much damage the object can take before being destroyed.

#### Current Hit Points

    public int currentHitPoints

Gets how much hit points the object has left before being destroyed. When instatiated this is set to the same value as `hitPoints`.

## Methods

#### Damage

See interface description for [[IDestructible]].

#### Destroy

See interface description for [[IDestructible]].
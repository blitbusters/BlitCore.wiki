Script for GameObjects that can be moved around in the scene.

## Definition

    [RequireComponent(typeof(SpriteRenderer))]
    public class MovableObject : MonoBehaviour

## Properties

#### Simulate Z Axis

    public bool simulateZAxis

Sets if the property `OrderInLayer` should be updated in regards to the objects current Y position. This is to make sure that objects get "behind" or "in front" of each other in the right way when rendered in the game.
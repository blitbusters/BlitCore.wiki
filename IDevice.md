Interface for an object that the player can perform an action on, this can for example be a door that needs to be opened or a general device that can be used by the player in any way. By having a single interface for things that the player can perform actions on the game scripts are kept simple and clean.

## Definition

    public interface IDevice

## Properties

#### CanUse

    bool CanUse { get; }

Gets if the device can be operated by the player. A locked door could for example return false until the player has found the right key for it.

#### Time

    float Time { get; }

Gets the time needed to operated device.

## Methods

#### Use

    void Use (Action onCompleted = null)

Uses the device and calls the optional callback method `onCompleted` when the action has been completed.
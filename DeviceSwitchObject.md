Script for objects that should be used as switches to operate other devices. For example a couple of doors could have a common switch that opens them.

## Definition

    public class DeviceSwitchObject : MonoBehaviour, IDevice

## Properties

#### Devices

    public Transform[] devices

The devices that should be operated by the switch. Please not that the selected objects need to have a behavior that implements the `IDevice` interface for them to be operated.
Script for `GameObjects` that should act as a container that can hold items.

## Definition

    public class ContainerObject : MonoBehaviour

## Properties

#### Items

    public IList<IItem> items

The items currently positioned in the container.

## Methods

#### Add

    public virtual void Add (IItem item)

Adds a new item to the container.

#### Remove

    public virtual void Remove (IItem item)

Removes the given item from the container.
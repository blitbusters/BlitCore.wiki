The `MaterialRandomizer` is a script that lets you add an array of materials to your GameObject (or `prefab`). When the GameObject is created it randomizes a material to use by the `MeshRenderer`. This is very convenient for objects that have a single behaviour but have several visual variations.

## Definition

    [ExecuteInEditMode]
    [RequireComponent(typeof(MeshRenderer))]
    public class MaterialRandomizer : MonoBehaviour 

## Properties

#### Materials

The materials available to randomize from. 
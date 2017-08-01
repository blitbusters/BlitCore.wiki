Template class for creating those hard to understand singleton objects :)

## Definition

    public abstract class Singleton<T> : MonoBehaviour where T : Singleton<T>

## Properties

#### Instance

    public static T Instance

Gets the singleton instance of the object.

## Usage

    public class MySingleton : BlitCore.Singleton<MySingleton>
    {
      // Add your custom code here
    }
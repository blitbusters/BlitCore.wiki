Static class for loading binary files from disc.

## Methods

#### LoadFile

    public T LoadFile<T> (string path) where T : class;

Loads the binary file from the specified path and deserializes it into the specified type.

#### LoadResource

    public T LoadResource<T> (string path) where T : class;

Loads the binary resource from the specified path and deserializes it into the specified type.
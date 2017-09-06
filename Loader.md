Static class for loading binary data from disc.

## Methods

#### LoadFile

    public T LoadFile<T> (string path) where T : class;

Loads the binary file from the specified path and deserializes it into the specified type.

#### Load String

    public string LoadString (string path);

Loads the string content from the file at the specified path.

#### LoadResource

    public T LoadResource<T> (string path) where T : class;

Loads the binary resource from the specified path and deserializes it into the specified type.
# Java Foreign Linker and Memory API

* https://blog.termian.dev/posts/java-foreign-linker-api-setsockopt/

# Bug references

* [Shebang classpath](https://bugs.openjdk.java.net/browse/JDK-8242911)

# Advanced resource management

Pattern is that resources need to be managed explicitly.

```
    /**
     * @return The raw bytes that were received.  Note that this operation
     * resets the content.
     */
    public byte[] contentRaw()
    {
        _outBufferPs.flush();

        try {
            return _outBuffer.toByteArray();
        }
        finally {
            _outBuffer.reset();
        }
    }
```

# Inline instance creation ([Sample Code](https://github.com/michab66/lab/blob/master/src/main/java/de/michab/lab/FunctionalAnonymousInit.java))

## First try
The goal is to construct an object in the source code without polluting the current scope with additional temporary variables.

An example source snippet looks like:

```
    ...
    var sphereMaterial = new PhongMaterial();
    sphereMaterial.setDiffuseColor(Color.BISQUE);
    sphereMaterial.setSpecularColor(Color.LIGHTBLUE);
    sphereMaterial.setBumpMap(bumpMap);
    ...
```

This structure can be circumvented by an architectural modification of the PhongMaterial interface.  If all operations are formulated as fluid operations, the resulting code directly reaches the declared goal:

```
    ...
    var sphereMaterial = new PhongMaterial()
            .setDiffuseColor(Color.BISQUE)
            .setSpecularColor(Color.LIGHTBLUE)
            .setBumpMap(bumpMap);
    ...
```
This is clearly the recommended way:  If you design an interface, prefer the fluid API convention to allow your code's users a simple and elegant option of initialising objects.

One solution is based on an additional, but reusable, interface Init<O>.  This can be used to form an inline lambda expression that initialises end returns the result object.

```
    // A functional interface supporting inline object creation and initialisation.
    private interface Init<O> {
        public O init(O chars);
    }

    ...
        ((Init<PhongMaterial>)(c) -> {
            c.setDiffuseColor(Color.GREEN);
            c.setSpecularColor(Color.WHITESMOKE);
            return c;
        }).init( new PhongMaterial() );
    ...
```

While we were able to reach the goal we defined, the solution is far from elegant. If we compare the original source code and the solution's source code, the latter is much less readable.  So this pattern makes senso only for very complex cases of object creation and initialisation, and in this situation it seems the better approach to move this code enirely into a private support operation.

So this is a bummer.

## Second try

```
 /**
     * Initialize and return an object.
     *
     *     private static JTextArea ghEditWnd = init(
            new JTextArea(),
            n -> {
                n.setEditable(
                        false );
                n.setFont( new Font(
                        Font.MONOSPACED,
                        n.getFont().getStyle(),
                        n.getFont().getSize() ) );
                return n;
            } );

     *
     * @param <T> The object type.
     * @param t The initial instance.
     * @param makeit A function that initializes the object.
     * @return The initialized instance.
     */
    public static <T> T init( T t, Function<T, T> makeit )
    {
        return makeit.apply( t );
    }
```


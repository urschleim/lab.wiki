# Inline instance creation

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

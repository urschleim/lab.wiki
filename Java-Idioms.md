# Inline creation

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
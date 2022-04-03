This section explains how to display glTF in Rhodonite.
Rhodonite supports glTF1 and glTF2 and VRM.

## Minimum code description

The easiest way is to use the GltfImporter class.
This class automatically determines glTF1 and glTF2 and VRM and loads them appropriately.
The import method of this class returns an expression when called using await. This expression can be passed directly to the process method of the System class for drawing.

```typescript
const importer = Rn.GltfImporter.getInstance();
const expressionMain = await importer.import(gltfUrl, loadOption);
```

## Sample for reference

- [glTFImporter](https://github.com/actnwit/RhodoniteTS/tree/master/samples/test_e2e/GltfImporter-draco-extension)
- [glTF1Importer Sample](https://github.com/actnwit/RhodoniteTS/tree/master/samples/test_e2e/Gltf1Importer)
- [glTF2Importer Sample](https://github.com/actnwit/RhodoniteTS/tree/master/samples/test_e2e/Gltf2Importer)


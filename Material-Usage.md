## Create Material

Rhodonite has many material classes. To generate them, use the MaterialHelper class.

```typescript
const material = MaterialHelper.createPbrUberMaterial()
```

## Setting shader parameters to Material

Shader parameters are done for the Material class that holds the shader.

```typescript
material.setParameter(ShaderSemantics.BaseColorFactor, Vector4.fromCopy4(1, 1, 1, 1));
````

To pass the texture to the shader, do the following

```typescript
material.setTextureParameter(ShaderSemantics.BaseColorTexture, rnTexture);
```

## Apply Material

The created materials can be used in Primitive and MeshHelper class methods.

```typescript
const primitive = Primitive.createPrimitive({
  indices: indices,
  attributeSemantics: [VertexAttribute.Position.XYZ],
  attributes: [positions],
  primitiveMode: PrimitiveMode.Lines,
});
primitive.material = mateiral;
````

````typescript
const sphere = MeshHelper.createSphere({
    radius: 1,
    widthSegments: 10,
    heightSegments: 10,
    material: material
  })
````
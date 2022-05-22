## Get Components

Rhodonite is a component-oriented library.
Operations on Entity (an object in 3D space) are actually performed on the various components of Entity.

Therefore, it is necessary to first obtain components from Entity.

```typescript
const cubeEntity = Rn.MeshHelper.createCube();
const cubeTransformComponent = cubeEntity.getTransform();
```

## Transform component

The transform component allows the user to manipulate translation, scale, and rotation in local coordinates for that Entity.

```typescript
const cubeTransformComponent = cubeEntity.getTransform();
cubeTransformComponent.translate = Rn.Vector3.fromCopy3(0, 3, 0);
cubeTransformComponent.rotate = Rn.Vector3.fromCopy3(90, 0, 0);
cubeTransformComponent.scale = Rn.Vector3.fromCopy3(2, 2, 2);
```

## SceneGraph component

The SceneGraph component allows for parent-child relationships between Entities.

```typescript
const groupEntity = Rn.EntityHelper.createSceneGraphEntity();
const cubeEntity = Rn.MeshHelper.createCube();
const groupSceneGraphComponent = groupEntity.getSceneGraph();
groupSceneGraphComponent.addChild(cubeEntity.getSceneGraph());
```

## Shortcut methods for Transform and SceneGraph components

Thus, essentially, for any operation on Entity, it is necessary to first obtain the component of the corresponding function.
However, for the Transform and SceneGraph components, since they are often used, the main methods exist in Entity itself as shortcuts.

```typescript
const cubeEntity = Rn.MeshHelper.createCube();
cubeEntity.translate = Rn.Vector3.fromCopy3(0, 3, 0);
cubeEntity.rotate = Rn.Vector3.fromCopy3(90, 0, 0);
cubeEntity.scale = Rn.Vector3.fromCopy3(2, 2, 2);

const groupEntity = Rn.EntityHelper.createSceneGraphEntity();
groupEntity.addChild(cubeEntity.getSceneGraph());
```

Each of the shortcut methods provided can be found in the following file.

https://github.com/actnwit/RhodoniteTS/blob/master/src/foundation/components/Transform/ITransformEntity.ts
https://github.com/actnwit/RhodoniteTS/blob/master/src/foundation/components/SceneGraph/ISceneGraphEntity.ts
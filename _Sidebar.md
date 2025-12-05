# API Reference

- See: [API Reference](https://actnwit.github.io/RhodoniteTS/api/modules.html)

# Status

- [[glTF Extensions]]

# RhodoniteTS Document (English)

## [[Introduction]]

## Design

1. [[Code of Identifiers]]
2. [[Entities and Components]]
3. [[Memory Models]]
4. [[Frame, Expression and RenderPass]]
5. [[Geometory]]
6. [[Shader Design]]

## Tutorial

1. [[Install]]
2. [[Initialization]]
3. [[Displaying Geometory]]
4. [[Transform and SceneGraph]]
5. [[Displaying glTF]]
6. [[Material Usage]]
7. [[Render Pipeline]]
8. [[Other Samples]]

## Sample

* [Damaged Helmet](https://editor.librn.com/?datatexture=1&gltfoption=%7B%0A%20%20%20%20%22fileType%22%3A%20null%2C%0A%20%20%20%20%22loaderExtensionName%22%3A%20null%2C%0A%20%20%20%20%22isNeededToMultiplyAlphaToColorOfPixelOutput%22%3A%20true%2C%0A%20%20%20%20%22isTextureImageToLoadPreMultipliedAlphaAsDefault%22%3A%20false%2C%0A%20%20%20%20%22isExistJointGizmo%22%3A%20false%2C%0A%20%20%20%20%22isBlend%22%3A%20true%2C%0A%20%20%20%20%22isDepthTest%22%3A%20true%2C%0A%20%20%20%20%22isMeshTransparentAsDefault%22%3A%20true%2C%0A%20%20%20%20%22extendedJson%22%3A%20null%2C%0A%20%20%20%20%22ignoreMeshList%22%3A%20%5B%22%22%5D%2C%0A%20%20%20%20%22autoDetectTextureTransparency%22%3A%20false%2C%0A%20%20%20%20%22autoResizeTexture%22%3A%20false%2C%0A%20%20%20%20%22tangentCalculationMode%22%3A%201%2C%0A%20%20%20%20%22defaultMaterialHelperArgumentArray%22%3A%20%5B%7B%0A%20%20%20%20%20%20%22isSkinning%22%3A%20true%2C%0A%20%20%20%20%20%20%22isMorphing%22%3A%20true%0A%20%20%20%20%7D%5D%0A%20%20%7D&gltfUrl=https%3A%2F%2Fcdn.rawgit.com%2FKhronosGroup%2FglTF-Sample-Models%2Fa7942b82%2F2.0%2FDamagedHelmet%2FglTF%2FDamagedHelmet.gltf&simple=0)
* [Sponza](https://editor.librn.com/?datatexture=1&gltfoption=%7B%0A%20%20%20%20%22fileType%22%3A%20null%2C%0A%20%20%20%20%22loaderExtensionName%22%3A%20null%2C%0A%20%20%20%20%22isNeededToMultiplyAlphaToColorOfPixelOutput%22%3A%20true%2C%0A%20%20%20%20%22isTextureImageToLoadPreMultipliedAlphaAsDefault%22%3A%20false%2C%0A%20%20%20%20%22isExistJointGizmo%22%3A%20false%2C%0A%20%20%20%20%22isBlend%22%3A%20true%2C%0A%20%20%20%20%22isDepthTest%22%3A%20true%2C%0A%20%20%20%20%22isMeshTransparentAsDefault%22%3A%20true%2C%0A%20%20%20%20%22extendedJson%22%3A%20null%2C%0A%20%20%20%20%22ignoreMeshList%22%3A%20%5B%22%22%5D%2C%0A%20%20%20%20%22autoDetectTextureTransparency%22%3A%20false%2C%0A%20%20%20%20%22autoResizeTexture%22%3A%20false%2C%0A%20%20%20%20%22tangentCalculationMode%22%3A%201%2C%0A%20%20%20%20%22defaultMaterialHelperArgumentArray%22%3A%20%5B%7B%0A%20%20%20%20%20%20%22isSkinning%22%3A%20true%2C%0A%20%20%20%20%20%20%22isMorphing%22%3A%20true%0A%20%20%20%20%7D%5D%0A%20%20%7D&gltfUrl=https%3A%2F%2Frawcdn.githack.com%2FKhronosGroup%2FglTF-Sample-Models%2F5bbe0b378d703a506ce8ae12c7dc829e42546d3b%2F2.0%2FSponza%2FglTF%2FSponza.gltf&simple=0)
* [Polly](https://editor.librn.com/?datatexture=1&fastest=1&gltfoption=%7B%0A%20%20%20%20%22fileType%22%3A%20null%2C%0A%20%20%20%20%22loaderExtensionName%22%3A%20null%2C%0A%20%20%20%20%22isNeededToMultiplyAlphaToColorOfPixelOutput%22%3A%20true%2C%0A%20%20%20%20%22isTextureImageToLoadPreMultipliedAlphaAsDefault%22%3A%20false%2C%0A%20%20%20%20%22isExistJointGizmo%22%3A%20false%2C%0A%20%20%20%20%22isBlend%22%3A%20true%2C%0A%20%20%20%20%22isDepthTest%22%3A%20true%2C%0A%20%20%20%20%22isMeshTransparentAsDefault%22%3A%20true%2C%0A%20%20%20%20%22extendedJson%22%3A%20null%2C%0A%20%20%20%20%22ignoreMeshList%22%3A%20%5B%22%22%5D%2C%0A%20%20%20%20%22autoDetectTextureTransparency%22%3A%20false%2C%0A%20%20%20%20%22autoResizeTexture%22%3A%20false%2C%0A%20%20%20%20%22tangentCalculationMode%22%3A%201%2C%0A%20%20%20%20%22defaultMaterialHelperArgumentArray%22%3A%20%5B%7B%0A%20%20%20%20%20%20%22isSkinning%22%3A%20true%2C%0A%20%20%20%20%20%20%22isMorphing%22%3A%20true%0A%20%20%20%20%7D%5D%0A%20%20%7D&gltfUrl=https%3A%2F%2Frawcdn.githack.com%2FKhronosGroup%2FglTF-Blender-Exporter%2Fdd7a3dbd8f43a79d572e7c45f4215f770bb92a37%2Fpolly%2Fproject_polly.glb&simple=0&simplest=0)

# Contribute

1. [[Contoribute Example]]


# RhodoniteTS Document (Japanese)

## [[イントロダクション]]

## 設計

1. [[ID規則]]
2. [[エンティティとコンポーネント]]
3. [[メモリモデル]]
4. [[FrameとExpressionとRenderPass]]
5. [[ジオメトリ]]
6. [[シェーダー設計]]

## チュートリアル

1. [[インストール]]
2. [[初期化]]
3. [[ジオメトリの表示]]
4. [[トランスフォームとシーングラフ]]
5. [[glTFの表示]]
6. [[マテリアルの利用]]
7. [[レンダーパイプラインの利用]]
8. [[その他のサンプルコード]]

## サンプル

* [Damaged Helmet](https://editor.librn.com/?datatexture=1&gltfoption=%7B%0A%20%20%20%20%22fileType%22%3A%20null%2C%0A%20%20%20%20%22loaderExtensionName%22%3A%20null%2C%0A%20%20%20%20%22isNeededToMultiplyAlphaToColorOfPixelOutput%22%3A%20true%2C%0A%20%20%20%20%22isTextureImageToLoadPreMultipliedAlphaAsDefault%22%3A%20false%2C%0A%20%20%20%20%22isExistJointGizmo%22%3A%20false%2C%0A%20%20%20%20%22isBlend%22%3A%20true%2C%0A%20%20%20%20%22isDepthTest%22%3A%20true%2C%0A%20%20%20%20%22isMeshTransparentAsDefault%22%3A%20true%2C%0A%20%20%20%20%22extendedJson%22%3A%20null%2C%0A%20%20%20%20%22ignoreMeshList%22%3A%20%5B%22%22%5D%2C%0A%20%20%20%20%22autoDetectTextureTransparency%22%3A%20false%2C%0A%20%20%20%20%22autoResizeTexture%22%3A%20false%2C%0A%20%20%20%20%22tangentCalculationMode%22%3A%201%2C%0A%20%20%20%20%22defaultMaterialHelperArgumentArray%22%3A%20%5B%7B%0A%20%20%20%20%20%20%22isSkinning%22%3A%20true%2C%0A%20%20%20%20%20%20%22isMorphing%22%3A%20true%0A%20%20%20%20%7D%5D%0A%20%20%7D&gltfUrl=https%3A%2F%2Fcdn.rawgit.com%2FKhronosGroup%2FglTF-Sample-Models%2Fa7942b82%2F2.0%2FDamagedHelmet%2FglTF%2FDamagedHelmet.gltf&simple=0)
* [Sponza](https://editor.librn.com/?datatexture=1&gltfoption=%7B%0A%20%20%20%20%22fileType%22%3A%20null%2C%0A%20%20%20%20%22loaderExtensionName%22%3A%20null%2C%0A%20%20%20%20%22isNeededToMultiplyAlphaToColorOfPixelOutput%22%3A%20true%2C%0A%20%20%20%20%22isTextureImageToLoadPreMultipliedAlphaAsDefault%22%3A%20false%2C%0A%20%20%20%20%22isExistJointGizmo%22%3A%20false%2C%0A%20%20%20%20%22isBlend%22%3A%20true%2C%0A%20%20%20%20%22isDepthTest%22%3A%20true%2C%0A%20%20%20%20%22isMeshTransparentAsDefault%22%3A%20true%2C%0A%20%20%20%20%22extendedJson%22%3A%20null%2C%0A%20%20%20%20%22ignoreMeshList%22%3A%20%5B%22%22%5D%2C%0A%20%20%20%20%22autoDetectTextureTransparency%22%3A%20false%2C%0A%20%20%20%20%22autoResizeTexture%22%3A%20false%2C%0A%20%20%20%20%22tangentCalculationMode%22%3A%201%2C%0A%20%20%20%20%22defaultMaterialHelperArgumentArray%22%3A%20%5B%7B%0A%20%20%20%20%20%20%22isSkinning%22%3A%20true%2C%0A%20%20%20%20%20%20%22isMorphing%22%3A%20true%0A%20%20%20%20%7D%5D%0A%20%20%7D&gltfUrl=https%3A%2F%2Frawcdn.githack.com%2FKhronosGroup%2FglTF-Sample-Models%2F5bbe0b378d703a506ce8ae12c7dc829e42546d3b%2F2.0%2FSponza%2FglTF%2FSponza.gltf&simple=0)
* [Polly](https://editor.librn.com/?datatexture=1&fastest=1&gltfoption=%7B%0A%20%20%20%20%22fileType%22%3A%20null%2C%0A%20%20%20%20%22loaderExtensionName%22%3A%20null%2C%0A%20%20%20%20%22isNeededToMultiplyAlphaToColorOfPixelOutput%22%3A%20true%2C%0A%20%20%20%20%22isTextureImageToLoadPreMultipliedAlphaAsDefault%22%3A%20false%2C%0A%20%20%20%20%22isExistJointGizmo%22%3A%20false%2C%0A%20%20%20%20%22isBlend%22%3A%20true%2C%0A%20%20%20%20%22isDepthTest%22%3A%20true%2C%0A%20%20%20%20%22isMeshTransparentAsDefault%22%3A%20true%2C%0A%20%20%20%20%22extendedJson%22%3A%20null%2C%0A%20%20%20%20%22ignoreMeshList%22%3A%20%5B%22%22%5D%2C%0A%20%20%20%20%22autoDetectTextureTransparency%22%3A%20false%2C%0A%20%20%20%20%22autoResizeTexture%22%3A%20false%2C%0A%20%20%20%20%22tangentCalculationMode%22%3A%201%2C%0A%20%20%20%20%22defaultMaterialHelperArgumentArray%22%3A%20%5B%7B%0A%20%20%20%20%20%20%22isSkinning%22%3A%20true%2C%0A%20%20%20%20%20%20%22isMorphing%22%3A%20true%0A%20%20%20%20%7D%5D%0A%20%20%7D&gltfUrl=https%3A%2F%2Frawcdn.githack.com%2FKhronosGroup%2FglTF-Blender-Exporter%2Fdd7a3dbd8f43a79d572e7c45f4215f770bb92a37%2Fpolly%2Fproject_polly.glb&simple=0&simplest=0)

## コントリビュートについて

1. [[コントリビュートの例]]

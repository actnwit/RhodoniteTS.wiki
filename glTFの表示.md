RhodoniteでのglTFの表示のやり方を説明します。
RhodoniteはglTF1とglTF2、VRMをサポートしています。

## 最小限のコードの説明

### GltfImporterを使う
一番簡単な方法は、GltfImporterクラスを使うことです。
このクラスはglTF1とglTF2、VRMを自動的に判定して適切にロードします。
このクラスのimportメソッドはawaitを使って呼び出すとexpressionを返します。このexpressionはそのままSystemクラスのprocessメソッドに渡して描画できます。

```typescript
const importer = Rn.GltfImporter.getInstance();
const expression = await importer.import(gltfUrl, loadOption);
```

## Gltf1ImporterまたはGltf2Importerを使う

バージョンを決めうちしたImporterもあります。Gltf1ImporterまたはGltf2Importerです。これらはexpressionではなく、[RnM2](https://github.com/actnwit/RhodoniteTS/blob/master/src/types/RnM2.ts)という独自形式のデータを返します。
RnMはglTF2の各項目のインデックスで結ばれた論理的な接続関係を、実際のオブジェクトの参照として解決した状態のglTFデータです。
これをModelConverterに渡すことで読み込んだglTFのシーングラフのルートのEntityを得ます。

```typescript
    const rnm = await importer.import(
      '../../../assets/gltf/glTF-Sample-Models/2.0/BoxAnimated/glTF/BoxAnimated.gltf'
    );
    const modelConverter = Rn.ModelConverter.getInstance();
    const rootGroup = modelConverter.convertToRhodoniteObject(rnm);

    const expression = new Rn.Expression();
    const renderPass = new Rn.RenderPass();
    renderPass.addEntities([rootGroup]);
    expression.addRenderPasses([renderPass]);
```

## 参考サンプル

- [glTFImporter](https://github.com/actnwit/RhodoniteTS/tree/master/samples/test_e2e/GltfImporter-draco-extension)
- [glTF1Importer Sample](https://github.com/actnwit/RhodoniteTS/tree/master/samples/test_e2e/Gltf1Importer)
- [glTF2Importer Sample](https://github.com/actnwit/RhodoniteTS/tree/master/samples/test_e2e/Gltf2Importer)


# glTFの表示

RhodoniteでのglTFの表示のやり方を説明します。
RhodoniteはglTF1とglTF2の両方をサポートしています。

# 最小限のコードの説明

一番簡単な方法は、GltfImporterクラスを使うことです。
このクラスはglTF1とglTF2のバージョンを自動的に判定してどちらも適切にロードします。
このクラスのimportメソッドはawaitを使って呼び出すとexpressionを返します。このexpressionはそのままSystemクラスのprocessメソッドに渡して描画できます。

```
const importer = Rn.GltfImporter.getInstance();
const expressionMain = await importer.import(gltfUrl, loadOption);
```

## 参考サンプル

- [glTF1Importer Sample](https://github.com/emadurandal/RhodoniteTS/tree/master/samples/simple/Gltf1Importer)
- [glTF2Importer Sample](https://github.com/emadurandal/RhodoniteTS/tree/master/samples/simple/Gltf2Importer)


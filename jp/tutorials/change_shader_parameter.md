# シェーダーパラメータの変更

シェーダーパラメータは、そのシェーダーを保持しているMaterialクラスに対して行います。

```
material.setParameter(ShaderSemantics.BaseColorFactor, new Vector4(1, 1, 1, 1));
```

テクスチャをシェーダーに渡す場合は、以下のようにします。

```
material.setTextureParameter(ShaderSemantics.BaseColorTexture, rnTexture);
```


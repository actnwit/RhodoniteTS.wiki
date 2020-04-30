# Rhodoniteの導入方法

Rhodoniteは、2通りの方法で導入できます。

## npmリポジトリからインストールする場合

### インストール

```bash
npm install rhodonite
```

### コーディングまで

```js:main.js
import Rn from 'rhodonite';

document.body.onload = async function load() {
  await Rn.ModuleManager.getInstance().loadModule('webgl');
  await Rn.ModuleManager.getInstance().loadModule('pbr');
  const system = Rn.System.getInstance();
  const gl = system.setProcessApproachAndCanvas(Rn.ProcessApproach.UniformWebGL1, document.getElementById('world'));

}
```


## GitHubリポジトリのdistディレクトリ以下のjsファイルを使用する場合

Rhodoniteは、利用したいプロジェクトフォルダーにランタイムをコピーして参照することでも利用できます。

### インストール

RhodoniteのGitHubリポジトリにはdistディレクトリが存在します。
このディレクトリにはビルド済みのRhodoniteランタイムが入っています。

distフォルダー
![image.png](../../assets/images/dist_dir.png)

`rhodonite.js`、またはそのminify版の`rhodonite.min.js`をプロジェクトフォルダー以下にコピーします。以下では`rhodonite.js`を用いますが、`rhodonite.min.js`に置き換えても問題ありません。

プロジェクトフォルダー例
![image.png](../../assets/images/use_runtime_directory.png)

### コーディング

上記のプロジェクトフォルダー例の`index.html`から`rhodonite.js`を参照することで、以下のようにグローバルオブジェクトの`Rn`プロパティからRhodoniteを利用できます。

```html:index.html
<body>
  <canvas id="world"></canvas>
  <script src="./rhodonite.js"></script>
  <script>
    document.body.onload = async function load() {
      await Rn.ModuleManager.getInstance().loadModule('webgl');
      await Rn.ModuleManager.getInstance().loadModule('pbr');
      const system = Rn.System.getInstance();
      const gl = system.setProcessApproachAndCanvas(Rn.ProcessApproach.UniformWebGL1, document.getElementById('world'));

      // 3Dモデルの読み込みやdrawコールなど
    }
  </script>
</body>
```

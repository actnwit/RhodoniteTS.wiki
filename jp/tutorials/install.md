# Rhodoniteの導入方法

Rhodoniteは、以下の2通りの方法で導入できます。

## GitHubリポジトリ内のランタイムを使用する場合

Rhodoniteは、導入したいプロジェクトフォルダーにランタイム（実行用のjsファイル）をコピーして参照することで利用できます。

### Rhodoniteランタイムのコピー

RhodoniteのGitHubリポジトリには`dist`ディレクトリが存在します。
このディレクトリにはビルド済みのRhodoniteランタイムが入っています。

![image.png](../../assets/images/dist_dir.png)

`dist`ディレクトリ内の`rhodonite.js`、またはそのminify版の`rhodonite.min.js`をプロジェクトフォルダー以下にコピーします。以下では`rhodonite.js`を用いた例を扱いますが、`rhodonite.min.js`に置き換えても問題ありません。

### JavaScriptを用いたコーディング例

htmlファイルから`rhodonite.js`を参照することで、グローバルオブジェクトの`Rn`プロパティからRhodoniteの機能を使えるようになります。

たとえば、プロジェクトフォルダーが次の画像のように構成されているとします。

![image.png](../../assets/images/use_runtime_directory.png)

このとき、`index.html`から次のようにRhodoniteを利用できます。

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

## npmリポジトリを利用する場合

Rhodoniteは、大規模開発などを想定してnpmを用いて導入することもできます。こちらはwebpackまたはBrowserifyなどのモジュールバンドラとの併用とその知識が必須です。

### npmを用いたRhodoniteのインストール

ターミナルから以下のコマンドでRhodoniteをインストールできます。

<!-- markdownlint-disable MD014 -->
```bash
$ npm install rhodonite
```
<!-- markdownlint-enable MD014 -->

### webpackと併用した場合のコーディング例

`src`ディレクトリ以下のJavaScript/TypeScriptファイルから、Rhodoniteをインポートして使うことができます。以下はTypeScriptを用いた一例です。

```ts:main.ts
import Rn from 'rhodonite';

document.body.onload = async function load() {
  await Rn.ModuleManager.getInstance().loadModule('webgl');
  await Rn.ModuleManager.getInstance().loadModule('pbr');
  const system = Rn.System.getInstance();
  const gl = system.setProcessApproachAndCanvas(Rn.ProcessApproach.UniformWebGL1, document.getElementById('world') as HTMLCanvasElement);

  // 3Dモデルの読み込みやdrawコールなど
}
```

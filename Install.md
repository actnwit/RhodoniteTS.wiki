Rhodoniteは以下の2通りの方法で導入できます。

## npmリポジトリを利用する方法

Rhodoniteはnpmを用いて導入することができます。

### npmを用いたRhodoniteのインストール

ターミナルから以下のコマンドでRhodoniteをインストールできます。

```bash
$ npm install rhodonite
```

### webpackと併用した場合のコーディング例

RhodoniteにはCommonJS版があり、Webpackなどのバンドラーを用いて利用することができます。
（ブラウザはCommonJSを直接扱えないためです。）

以下はTypeScriptを用いた一例です。

```ts
// main.ts
import Rn from 'rhodonite'; // CommonJSとして利用

document.body.onload = async function load() {
  const gl = await Rn.System.init({
    approach: Rn.ProcessApproach.UniformWebGL1,
    canvas: document.getElementById('world') as HTMLCanvasElement,
  });

  // 3Dモデルの読み込みやdrawコールなど
}
```

### ESModuleとして使う場合

ESModuleとして利用することもできます。以下はTypeScriptでの例です。
Webpackなどのバンドラーの利用が難しい場合は、ESModule版の利用を推奨します。

```
<!-- index.html -->
...
<script type="module" src="main.js">
...
```

```ts
// main.ts
import Rn from 'rhodonite/dist/esm/index.js'; // ESModuleとして利用

document.body.onload = async function load() {
  const gl = await Rn.System.init({
    approach: Rn.ProcessApproach.UniformWebGL1,
    canvas: document.getElementById('world') as HTMLCanvasElement,
  });

  // 3Dモデルの読み込みやdrawコールなど
}
```

```
// tsconfig.json
{
  ...
  "compilerOptions": {
    "module": "ESNext",
    ...
  }
  ...
}
```

## GitHubリポジトリ内のランタイムを使用する方法

この方法では、導入したいプロジェクトフォルダーにRhodoniteランタイム（実行用のjsファイル）をコピーし、それを参照して利用します。

### Rhodoniteランタイムのコピー

RhodoniteのGitHubリポジトリには`dist`ディレクトリが存在します。
リポジトリをCloneしてbuildを行うと、dist/umdディレクトリ以下にRhodoniteランタイムが生成されます。

![dist_dir](https://user-images.githubusercontent.com/3821214/161363331-ff417948-228b-460e-a11a-2cc8481f6df0.png)

または、CI(自動テスト)結果ページ([https://github.com/actnwit/RhodoniteTS/actions/workflows/test.yml](https://github.com/actnwit/RhodoniteTS/actions/workflows/test.yml))のテストが成功したリンク先のArtifactの欄からdistフォルダの内容をZipダウンロードして入手することも可能です。
![image](https://user-images.githubusercontent.com/3821214/161414183-1d070606-771a-47e4-b5c3-330bcd5170d9.png)

`dist`ディレクトリ内の`rhodonite.js`、またはそのminify版の`rhodonite.min.js`をプロジェクトフォルダー以下にコピーします。以下では`rhodonite.js`を用いた例を扱いますが、`rhodonite.min.js`に読み換えても問題ありません。

### JavaScriptを用いたコーディング例

htmlファイルから`rhodonite.js`を参照することで、グローバルオブジェクト(window)のRnプロパティからRhodoniteを使えます。
この場合、RhodoniteのUMD版を利用していることになります。

たとえば、プロジェクトフォルダーが次の画像のように構成されているとします。

![use_runtime_directory](https://user-images.githubusercontent.com/3821214/161363360-26add3ca-54b2-4173-bf2c-aeb4add8168e.png)

このとき、`index.html`から次のようにRhodoniteを利用できます。

```html
// index.html
<body>
  <canvas id="world"></canvas>
  <script src="./rhodonite.js"></script>
  <script>
    document.body.onload = async function load() {
      const gl = await Rn.System.init({
        approach: Rn.ProcessApproach.UniformWebGL1,
        canvas: document.getElementById('world'),
      });

      // 3Dモデルの読み込みやdrawコールなど
    }
  </script>
</body>
```

TypeScriptを使う場合は次のようにします。
UMD版ではRhodoniteの型の運用が通常よりも変則的になります。
TypeScriptでコーディングする場合は、ESModule版かCommonJS版の利用を推奨します。

```ts
import _Rn from 'rhodonite'; // Use this for adding type annotations to window.Rn in this sample
import { CameraComponent, RenderPass } from 'rhodonite'; // for type annotations for umd usage

declare const window: any;
declare const Rn: typeof _Rn; // Use the window.Rn as Rn


async function load() {
  const gl = Rn.System.init({
    approach: Rn.ProcessApproach.UniformWebGL2,
    canvas: document.getElementById('world') as HTMLCanvasElement
  });

  // Camera
  const cameraEntity = Rn.EntityHelper.createCameraControllerEntity();
  const cameraComponent: CameraComponent = cameraEntity.getCamera();

  ...
  (After that, please refer to the sample codes.)
  ...

```
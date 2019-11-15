
# Rhodonite Document

## Rhodoniteとは

Rhodonite（ロードナイト）はTypeScriptで書かれた新世代のWeb3Dライブラリです。

## Rhodoniteの特徴

### コンポーネント指向
　Unityゲームエンジンなどにもみられるコンポーネント指向設計を採用しています。３D空間上における実体であるエンティティに各種コンポーネントを搭載させることにより、「物体」に機能をもたせます。コンポーネントは「物体」に能力を与える、各種機能の最小限の単位であり、TypeScirptのクラスで表されます。
　機能の単位であるコンポーネントを、入れ物であるエンティティに搭載させることで機能を増やすこのアプローチは、古典的なクラス継承プログラミングよりも柔軟性やコードメンテナンス性においてより優れています。今日のゲームエンジンで主流の設計アプローチです。

### ブリッタブルメモリアーキテクチャ

 Rhodoniteのコンポーネントクラスの各フィールドメンバー（メンバ変数）は、メモリ的に連続しています。Rhodoniteは最初に巨大なArrayBufferのメモリプールを取得し、そのプールからコンポーネントの各フィールドメンバーにメモリをアサインします。各フィールドメンバーは、エンティティ間でメモリ連続である（他のメモリレイアウトを取ることも潜在的には可能です）ため、CPUのキャッシュメモリのヒット率向上に貢献しています。

 また、この巨大なメモリプールをレンダリング前にGPUに一気にテクスチャとして送信し、複数メッシュをインスタンス描画することで、高速なシーン描画を行うことができます。各エンティティが描かれる位置情報やマテリアル情報などは、シェーダーがそのテクスチャから取得します。これをRhodoniteではブリッタブルメモリアーキテクチャと呼んでいます。
　WebGLではUnform変数の更新が常に性能上の大きなボトルネックになります。ブリッタブルメモリアーキテクチャでは、setUniformを使わずに全てのデータをテクスチャとしてGPUに一気に送りこむため、このボトルネックを回避することができます。その効果は驚くべきものです。WebGPUが主流になれば話は別ですが、WebGL時代においてはこの描画アプローチは極めて有効だと私達は信じています。

 　この仕組みは、比較的少ないポリゴン数で、多くのジオメトリバッチを大量に描画（インスタンス描画）しなければならない場合に特に高い性能を発揮します。非インスタンス描画の場合でも、重たいsetUniform系の処理を回避できるため、通常の描画方法よりも多くのケースで高性能です。また、ゲームなどのように、複雑かつ大量のデータにシェーダーがアクセスしなければならない場合にも適しています。
  唯一の懸念点は、テクスチャアクセスはGPUにおいて比較的重いデータアクセスであるため、ポリゴン数や描画されるピクセル数が大量である場合は、テクスチャアクセスがボトルネックになる場合があるということです。その場合は、通常のレンダリングアプローチを併用することができます。

 ### Rhodoniteことはじめ

 次のリスト1-1は、現時点でのRhodoniteにおけるポリゴン表示のための最小コードです。

```javascript
async function main() {
    // WebGLモジュールをロード
    await Rn.ModuleManager.getInstance().loadModule('webgl');

    // Systemインスタンスの取得と、描画処理方法（今回はUniformWebGL1）と描画先canvasを指定
    const system = Rn.System.getInstance();
    const gl = system.setProcessApproachAndCanvas(Rn.ProcessApproach.UniformWebGL1, document.getElementById('world'));

    // Component搭載済みEntityの作成
    function generateEntity() {
        const repo = EntityRepository.getInstance();
        const entity = repo.createEntity([TransformComponent, SceneGraphComponent, MeshComponent, MeshRendererComponent]);
        return entity;
    }

    const firstEntity = generateEntity();

    // 頂点データの作成
    const indices = new Float32Array([
        0, 1, 3, 3, 1, 2
    ]);

    const positions = new Float32Array([
        -1.5, -0.5, 0.0,
        -0.5, -0.5, 0.0,
        -0.5, 0.5, 0.0,
        -1.5, 0.5, 0.0
    ]);

    const colors = new Float32Array([
        0.0, 1.0, 1.0,
        1.0, 1.0, 0.0,
        1.0, 0.0, 0.0,
        0.0, 0.0, 1.0
    ]);

    // 頂点データを指定してPrimitiveオブジェクトを作成
    const primitive = Primitive.createPrimitive({
        indices: indices,
        attributeCompositionTypes: [CompositionType.Vec3, CompositionType.Vec3],
        attributeSemantics: [VertexAttribute.Position, VertexAttribute.Color0],
        attributes: [positions, colors],
        material: void 0,
        primitiveMode: PrimitiveMode.Triangles
    });

    // EntityのMeshコンポーネントにPrimitiveを追加
    const meshComponent = firstEntity.getComponent(MeshComponent) as MeshComponent;
    meshComponent.addPrimitive(primitive);


    // 描画する。
    // Entityの存在は作成した時点でRhodoniteが内部的に把握しているため、プログラマが明示的にシステムにEntityを登録する必要はありません。
    const draw = function(time) {
        system.process();
        requestAnimationFrame(draw);
    }

    draw();
}
 ```
  List 1-1

 Primitiveクラスの設計はglTF2フォーマットに概念的に合うように設計されています。

 ## コンポーネント一覧

 ### Transformコンポーネント

平行移動（translate）、回転（rotate）、スケール（scale）の設定値を元に、物体の姿勢を示す変換行列を内部的に生成するコンポーネントです。

### SceneGraphコンポーネント

物体の親子関係（シーングラフ）を形成するコンポーネントです。Transformコンポーネントが持つ姿勢の変換行列を積算してワールド行列を生成します。

### Meshコンポーネント

ポリゴンメッシュのデータを保持するコンポーネントです。

### MeshRendererコンポーネント

Meshコンポーネントからメッシュデータを受け取り、WebGLなどの３DAPIを用いてメッシュの描画を行うコンポーネントです。

### Skeletalコンポーネント

スキニング処理を行うコンポーネントです。

### Cameraコンポーネント

カメラの機能を担うコンポーネントです。

### Lightコンポーネント

ライトの機能を担うコンポーネントです。現在はポイントライト、ディレクショナルライト、スポットライトをサポートします。

### Effekseerコンポーネント

オープンソースエフェクトツール`Effekseer`のエフェクトを再生するためのコンポーネントです。

### SparkGearコンポーネント

商業エフェクトツール`SparkGear`のエフェクトを再生するためのコンポーネントです。

# メモリモデル

　Rhodoniteで使用するメモリーの多くは、Bufferと呼ばれる巨大なメモリプールとして確保されており、各コンポーネントに対して、以下のように割り振られています。

![image.png](../assets/images/memorylayout.png)

BufferはBufferViewという領域に区分され、BufferViewはさらにAccessorという区分に分けられて管理されます。このRhodoniteのメモリモデルは、glTFフォーマットのメモリモデルにヒントを得ています。ライブラリ内のメモリ配置の殆どがこの仕組みで厳密に管理されています。GPUにテクスチャとして送信されてから、シェーダーで適切にデータフェッチすることが可能なのは、このメモリ管理の仕組みのおかげです。シェーダーで効率よくフェッチできるように、各データ間のbyteStrideやbyte Alignmentは適切に調整されています。

# シェーダーについて

こちらに詳細があります→[[shader]]

## サンプル

* [Damaged Helmet](https://bit.ly/2WIB6pV)
* [Mayuri] (in Rhodonite Editor)
* https://bit.ly/2PjGQbf (Mayuri in Rhodonite Editor Fastest Mode)
* https://bit.ly/2L7RJYm (Sponza in Rhodonite Editor)




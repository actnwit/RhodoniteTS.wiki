# Rhodoniteのコンポーネントシステム

RhodoniteではUnityやUnreal Engineでも見られる、コンポーネントシステムを採用しています。
３D空間上のオブジェクトを意味するEntityに１つ以上のコンポーネントを搭載させることで、そのEntityは搭載したコンポーネントの機能を獲得します。


## 代表的なコンポーネント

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

## EntityとComponent

### Entityの作成時にComponentも作成・搭載する

コードサンプルを示します。
まず、全てのEntityを管理するリポジトリクラスEntityRepositoryのインスタンスを取得します。
そして、entityRepository.createEntity()メソッドに、作成するEntityに予め搭載させておきたい１つ以上のコンポーネントを配列で指定します。

```javascript
const entityRepository = Rn.EntityRepository.getInstance();
const meshEntity = entityRepository.createEntity(
  [Rn.TransformComponent, Rn.SceneGraphComponent, Rn.MeshComponent, Rn.MeshRendererComponent])
```

### Entityに後からコンポーネントを追加する

```javascript
entityRepository.addComponentsToEntity([AnimationComponent], meshEntity.entityUID);
```

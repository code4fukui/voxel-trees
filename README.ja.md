以下は英語のREADMEを日本語に翻訳したものです:

# voxel-trees
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

様々なタイプの体素（ボクセル）ツリーを生成するスタンドアロンジェネレーター。

@substackによる[voxel-forest](https://github.com/substack/voxel-forest)をベースにしています。

## 機能
- "subspace"、"guybrush"、"fractal"などの様々なボクセルツリーを生成します
- 高さ、半径、樹皮、葉ブロックなどのツリーパラメーターをカスタマイズできます
- ボクセルエンジンやその他のシステムとインターフェースするための"setBlock"関数を使用できます

## 使い方

パッケージをインストールします:

```
npm install voxel-trees
```

`tree`関数を使って木を生成します:

```javascript
import tree from "voxel-trees";

tree({
  position: { x: 0, y: 0, z: 0 },
  setBlock: (pos, type) => {
    console.log("set", pos, type);
  },
  treeType: "fractal",
});
```

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。

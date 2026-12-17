# IgxGrid ドラッグアンドドロップで行の位置を入れ替える

IgxGrid の行をドラッグアンドドロップして、行の位置を入れ替えるサンプルです。
グリッドの `rowDraggable` を有効にすると行をドラッグできるようになり、`igxDrop` ディレクティブを付けると行のドロップを受け取れます。
ドロップ時に、ドラッグした行をグリッドから削除して、ドロップ位置の行のインデックスに挿入し直しています。

詳しい解説は、KB 記事「[IgxGrid ドラッグアンドドロップで行の位置を入れ替える](https://kb.jp.infragistics.com/?p=825)」を参照してください。
このサンプルは、作成時点の版のまま保存してあります。

## フォルダー構成

`igxDrop` ディレクティブのイベント名が製品のバージョンによって異なるため、2 つのバージョンのサンプルを収録しています。

| フォルダー | Ignite UI for Angular | ドロップのイベント |
| --- | --- | --- |
| [igx-grid-drag-and-drop 8.1.0](<igx-grid-drag-and-drop 8.1.0>) | 8.1.0 | `onDrop` |
| [igx-grid-drag-and-drop 8.2.0](<igx-grid-drag-and-drop 8.2.0>) | 8.2.0 | `dropped` |

## ポイント

- [`app.component.html` (8.1.0)](<igx-grid-drag-and-drop 8.1.0/src/app/app.component.html>)、[`app.component.html` (8.2.0)](<igx-grid-drag-and-drop 8.2.0/src/app/app.component.html>): `rowDraggable` と `igxDrop` を指定しています。
- [`app.component.ts` (8.1.0)](<igx-grid-drag-and-drop 8.1.0/src/app/app.component.ts>)、[`app.component.ts` (8.2.0)](<igx-grid-drag-and-drop 8.2.0/src/app/app.component.ts>): ドロップ時のハンドラー `onDropAllowed` で、行の入れ替えを行っています。

## 実行方法

Node.js と npm が必要です。各フォルダーで、以下のコマンドを実行します。

```powershell
npm install
npm start
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。

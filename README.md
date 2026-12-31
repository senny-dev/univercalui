# Central UI

どのアプリにも持ち込める、日本語の UI 部品集です。ビルド工程は不要で、CDN から読み込むか、ファイルを直接置けば使えます。

- 既定はダークテーマ。ライトにも切り替えられます。
- 外部ライブラリは使いません。
- 見た目と動きの方針は `DESIGN.md` にまとめています。

## 構成

```
dist/central-ui.css   色・形・余白の変数と、部品のスタイル
dist/central-ui.js    共通の動き（data-* 属性で宣言する部品と、CentralUI の API）
template/index.html   新しいアプリの出発点（CDN から読み込む最小の例）
index.html など       部品の見本ページ（機能ごとに分けてある）
```

## 他のアプリで使う（CDN）

`template/index.html` を複製し、次の2行を読み込みます。バージョンは固定してください。

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/senny-dev/univercalui@main/dist/central-ui.css">
<script src="https://cdn.jsdelivr.net/gh/senny-dev/univercalui@main/dist/central-ui.js" defer></script>
```

`npm publish` すると上の URL で読み込めます。手元のファイルを使うなら `dist/` への相対パスに書き換えます。

## 部品の使い方

部品は HTML の属性で宣言します。JavaScript を書く必要はありません。

| 部品 | 書き方 |
|---|---|
| プルダウン | ボタンに `aria-controls="id" data-menu-toggle`、続けて `<div class="menu" id="id">` を置く |
| 通知 | ボタンに `data-toast="文言"`（`data-type="info"` などで種類を変える） |
| ダイアログ | ボタンに `data-open-dialog="id"`、閉じるボタンに `data-close-dialog` |
| ボトムシート | ボタンに `data-open-sheet="id"` |
| タブ | 親に `data-tabs` |
| フォルダー（ツリー） | `<div class="tree">` の中に `<details>` と `<summary class="tree__row">`、中身は `<div class="tree__kids">`。開閉は自動でなめらかに動く |
| コードブロック | `.code` の中に `.code__bar`（言語とコピーボタン `data-copy="id"`）と `<pre><code id="id">` |

プルダウンは画面に収まるように自動で向きを決めます。下に入らなければ上へ開き、どちらにも入らなければ高さを抑えてスクロールさせます。`data-place="up"` や `data-place="down"` で優先する向きを指定できます。`data-align="start"` / `"end"` で左右のそろえ方も変えられます。

## プラスボタンを JavaScript で作る

```js
CentralUI.fab({
  label: '作成',
  position: 'bottom-right',          // 'bottom-left' も可。省略すると置いた場所に出す
  items: [
    { label: '新しいメモ', icon: 'edit', onSelect: () => CentralUI.showToast('メモを作成しました') },
    { label: '画像を追加', icon: 'image', onSelect: () => {} },
    { separator: true },
    { label: '削除', icon: 'trash', danger: true, onSelect: () => {} }
  ]
});
```

`icon` には `CentralUI.icons` にある名前（`edit`、`image`、`calendar`、`file`、`trash`、`share` など）を指定します。

## CentralUI の API

| 項目 | 内容 |
|---|---|
| `CentralUI.fab(options)` | プラスボタンとメニューを作る |
| `CentralUI.showToast(文言, 種類)` | 通知を出す（種類: `success` / `info` / `warn` / `danger`） |
| `CentralUI.showSnack(文言)` | 成功扱いの通知を出す |
| `CentralUI.placeMenu(トリガー, メニュー)` | メニューの位置を決め直す |
| `CentralUI.theme.toggle()` | ダーク/ライトを切り替える |
| `CentralUI.account` | アカウントの切り替え（`list`、`current`、`switchTo`、`onChange`） |
| `CentralUI.icons` | 線画アイコンの一覧 |

## 動きのルール

- ホバーで要素を動かさない。色と背景の変化だけで示す。
- ボトムシートは、上へ開いた位置より先に動かさない。下や中に空白は出さない。

## 資料（wiki）

`wiki.html` に、このデザイン方針を目次と検索つきでまとめています。

## 画面の枠（サイドバーと上部バー）

`<body data-shell>` を付けると、サイドバー、上部バー、検索、アカウントメニュー、コマンドパレット（Ctrl K）を組み立てます。見本ページはすべてこの形です。新しいアプリでは、必要なら付けるだけで使えます。

## 色とデザインの変更

色や形は `dist/central-ui.css` の先頭の変数（`:root` と `[data-theme="dark"]`）を変えます。部品ごとに値を直接書かないでください。

## 注意

- 認証コードの正解（123456）はデモ用です。実際のサービスではサーバー側で検証してください。
- 利用規約の本文はダミーです。
- 書体は Noto Sans JP を優先し、無ければシステムの書体を使います。
- メニューは画面の上に固定して表示します。ただし `transform` を付けた要素（一部のボトムシートなど）の中では、その要素を基準に位置が決まります。

# saxuw

saxuw は、バージョン文字列の peer map に関する問題を調べ、正確な終了コードを返す TypeScript 製ユーティリティです。

saxuw - バージョン文字列のための peer map(TypeScript 製)


## リンク

- [リリース](https://github.com/fehoz/behif/releases)と[Wiki](https://github.com/fehoz/behif/wiki)

## 動機

背景として、キャレット範囲は 0.x のバージョンを 1.x 以上とは違う扱いにします。さらに、プレリリース版は、同じコアバージョンの正式版より前に並びます。

## 入手方法

```sh
npm install github:fehoz/behif
```

単一ファイルで、標準ライブラリだけを使います。Node 20 以降で動きます。

## 実行方法

```sh
npx saxuw sample.semver
```

コードから呼び出す場合:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

終了コード: 0 は問題なし、1 は指摘あり、2 は入力を読み込めないことを示します。

## フラグ

| オプション | 効果 |
|---|---|
| `--silent` | 出力を抑え、終了コードで判断する |
| `--format ndjson` | 指摘ごとに 1 つの JSON オブジェクト |
| `--limit N` | 調べるバージョンを最大 N 件にする |
| `--fail-fast` | 最初の指摘で停止する |
| `--write` | 修復したコピーを <input>.fixed として保存する |

## 検出できるもの

- + の後ろのビルドメタデータは、優先順位の判定では無視されます。
- 数値フィールドの先頭のゼロは無効です。
- 数値のプレリリース識別子は数値として、それ以外は辞書順で比較されます。

## よくある質問

**バージョン文字列は書き換えられますか?**
いいえ。`--write` は別のファイルを作り、元のファイルには手を付けません。

**なぜ 1 ファイルなのですか?**
リポジトリに取り込んで、数分でレビューできるようにするためです。


## 既知の不足

速度よりも、正しく再現できる結果を優先します。

## 協力のお願い

誤った報告があれば、その入力を添付してください。必要なのはそれだけです。

## バージョン文字列に関する注記

キャレット範囲は 0.x のバージョンを 1.x 以上とは違う扱いにします。プレリリース版は、同じコアバージョンの正式版より前に並びます。+ の後ろのビルドメタデータは、優先順位の判定では無視されます。数値フィールドの先頭のゼロは無効です。数値のプレリリース識別子は数値として、それ以外は辞書順で比較されます。先頭の v はタグではよく使われますが、semver の文法には含まれません。

## 出力例

```
saxuw [repair] version #1: caret ranges treat 0.x versions differently from 1.x and abo
saxuw [pass] version #2: pre-release versions sort before the release with the same c
saxuw [pass] version #3: build metadata after + is ignored for precedence
saxuw [note] version #4: leading zeros in numeric fields are invalid
saxuw [pass] version #5: numeric pre-release identifiers compare numerically, others 
```

## テスト

各ルールには tests/ 配下のフィクスチャと期待レポートがあり、ランナーが厳密に差分を取ります。修正したバグには新しいフィクスチャを追加します。

## 選んだ方針

既定は厳格で、フラグで緩めます。出力は順序が定まり、再現できます。指摘は stdout へ、診断は stderr へ出力します。

## 履歴

- v0.1.0: 最初のタグ付きリリース。

## 対象範囲

saxuw が扱うのは、バージョン文字列の peer map だけです。形式の変換や無関係な問題の修正といったそれ以外のことは他のツールに任せ、出力を小さく予測可能に保ちます。

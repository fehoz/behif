# nehun

地理座標の lonlat lint が原因でリリースが壊れるのが 3 度目になったとき、私は nehun を書きました。中身は Python ファイル 1 つです。

nehun - 地理座標のための lonlat lint(Python 製)


## リンク

- [リリース](https://github.com/fehoz/behif/releases)と[Wiki](https://github.com/fehoz/behif/wiki)

## 入手方法

```sh
pip install git+https://github.com/fehoz/behif
```

単一ファイルで、標準ライブラリだけを使います。Python 3.10 以降で動きます。

## 実行方法

```sh
python -m nehun sample.geo
```

コードから呼び出す場合:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

終了コード: 0 は問題なし、1 は指摘あり、2 は入力を読み込めないことを示します。

## フラグ

| オプション | 効果 |
|---|---|
| `--fail-fast` | 最初の指摘で停止する |
| `-` | stdin から読み込む |
| `--write` | 修復したコピーを <input>.fixed として保存する |
| `--limit N` | 調べる地点を最大 N 件にする |

## 動機

手短に言うと、対蹠子午線をまたぐポリゴンには特別な処理が必要です。また、GeoJSON の RFC 7946 ではリングの巻き方向が重要です。

## 検出できるもの

- 球面上の距離はユークリッド距離ではなく、通常は haversine で近似します。
- GeoJSON は経度を緯度より先に書き、多くの地図とは逆です。
- 度分秒の文字列には、複数の記号の流儀があります。
- WGS84 と Web メルカトルの座標は似て見えますが、相互に置き換えることはできません。

## よくある質問

**出力順は決定的ですか?**
指摘は位置の順、次にルール名の順に並びます。

**なぜ 1 ファイルなのですか?**
リポジトリに取り込んで、数分でレビューできるようにするためです。

**パイプラインで使えますか?**
それが主な用途です。終了コードを確認するか、ndjson を解析してください。

**地理座標のデータは書き換えられますか?**
いいえ。`--write` は別のファイルを作り、元のファイルには手を付けません。


## 協力のお願い

フィクスチャ付きのパッチは簡単に取り込めます。

## 地理座標に関する注記

対蹠子午線をまたぐポリゴンには特別な処理が必要です。GeoJSON の RFC 7946 ではリングの巻き方向が重要です。球面上の距離はユークリッド距離ではなく、通常は haversine で近似します。GeoJSON は経度を緯度より先に書き、多くの地図とは逆です。度分秒の文字列には、複数の記号の流儀があります。WGS84 と Web メルカトルの座標は似て見えますが、相互に置き換えることはできません。

## 出力例

```
nehun [note] point #1: polygons that cross the antimeridian need special handling
nehun [note] point #2: ring winding order matters in GeoJSON RFC 7946
nehun [pass] point #3: distance on a sphere is not Euclidean; haversine is the usua
nehun [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
nehun [pass] point #5: degrees-minutes-seconds strings use several symbol conventio
```

## テスト

各ルールには tests/ 配下のフィクスチャと期待レポートがあり、ランナーが厳密に差分を取ります。修正したバグには新しいフィクスチャを追加します。

## 選んだ方針

フラグのみで、設定ファイルはありません。指摘は stdout へ、診断は stderr へ出力します。出力は順序が定まり、再現できます。

## 履歴

- v0.1.0: 最初のタグ付きリリース。

## 対象範囲

nehun が扱うのは、地理座標の lonlat lint だけです。形式の変換や無関係な問題の修正といったそれ以外のことは他のツールに任せ、出力を小さく予測可能に保ちます。

# penuj

penuj は、地理座標の ring diff に関する問題を調べ、正確な終了コードを返す Python 製ユーティリティです。

penuj - 地理座標のための ring diff(Python 製)


## リンク

- [リリース](https://github.com/fehoz/behif/releases)と[Wiki](https://github.com/fehoz/behif/wiki)

## 実行方法

```sh
python -m penuj sample.geo
```

コードから呼び出す場合:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

終了コード: 0 は問題なし、1 は指摘あり、2 は入力を読み込めないことを示します。

## 動機

解決済みの話だと思われがちですが、そうではありません。度分秒の文字列には複数の記号の流儀があり、WGS84 と Web メルカトルの座標は似て見えても相互に置き換えられません。

## 入手方法

```sh
pip install git+https://github.com/fehoz/behif
```

単一ファイルで、標準ライブラリだけを使います。Python 3.10 以降で動きます。

## 検出できるもの

- GeoJSON は経度を緯度より先に書き、多くの地図とは逆です。
- GeoJSON の RFC 7946 ではリングの巻き方向が重要です。
- 対蹠子午線をまたぐポリゴンには特別な処理が必要です。
- 球面上の距離はユークリッド距離ではなく、通常は haversine で近似します。

## フラグ

| オプション | 効果 |
|---|---|
| `--write` | 修復したコピーを <input>.fixed として保存する |
| `-` | stdin から読み込む |
| `--fail-fast` | 最初の指摘で停止する |

## 既知の不足

対応しているのは一般的な方言だけで、特殊なものは不明として報告します。

## よくある質問

**なぜ 1 ファイルなのですか?**
リポジトリに取り込んで、数分でレビューできるようにするためです。

**出力順は決定的ですか?**
指摘は位置の順、次にルール名の順に並びます。

**パイプラインで使えますか?**
それが主な用途です。終了コードを確認するか、ndjson を解析してください。

**どのくらい大きな入力を扱えますか?**
地点を 1 件ずつ処理するため、上限はメモリではなくディスクで決まります。


## 協力のお願い

再現できる小さな地点データを添えたバグ報告は、優先して修正します。

## 地理座標に関する注記

度分秒の文字列には、複数の記号の流儀があります。WGS84 と Web メルカトルの座標は似て見えますが、相互に置き換えることはできません。GeoJSON は経度を緯度より先に書き、多くの地図とは逆です。GeoJSON の RFC 7946 ではリングの巻き方向が重要です。対蹠子午線をまたぐポリゴンには特別な処理が必要です。球面上の距離はユークリッド距離ではなく、通常は haversine で近似します。

## 出力例

```
penuj [note] point #1: degrees-minutes-seconds strings use several symbol conventio
penuj [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
penuj [repair] point #3: GeoJSON puts longitude before latitude, the reverse of most 
penuj [note] point #4: ring winding order matters in GeoJSON RFC 7946
penuj [note] point #5: polygons that cross the antimeridian need special handling
penuj [note] point #6: distance on a sphere is not Euclidean; haversine is the usua
penuj [note] point #7: degrees-minutes-seconds strings use several symbol conventio
penuj [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
```

## テスト

各ルールには tests/ 配下のフィクスチャと期待レポートがあり、ランナーが厳密に差分を取ります。修正したバグには新しいフィクスチャを追加します。

## 選んだ方針

既定は厳格で、フラグで緩めます。出力は順序が定まり、再現できます。曖昧な点は推測せず、必ず報告します。

## 履歴

- v0.1.0: 最初のタグ付きリリース。

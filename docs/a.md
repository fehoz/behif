# gimoz

gimoz は、金額データを negative trace の観点から検証し、安定していて並べ替えも可能な形式で問題点を報告します。

金額向けの negative trace チェック(python、単一ファイル、依存なし)


## リンク集

- [リリース](https://github.com/fehoz/behif/releases)、[ウィキ](https://github.com/fehoz/behif/wiki)

## セットアップ

```sh
pip install git+https://github.com/fehoz/behif
```

依存パッケージはゼロで、Python 3.10 かそれより新しいバージョンが必要です。

## クイックスタート

```sh
python -m gimoz sample.money
```

コードから実行する場合:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

何も見つからなければ 0、いずれかのチェックが失敗すれば 1、入力を読み取れなければ 2 を返します。

## コマンドラインオプション

| オプション | 効果 |
|---|---|
| `--from-stdin` | 標準入力から入力を受け取ります |
| `--apply` | 修正結果を新しいファイルに書き込みます |
| `--first N` | 先頭の N 件の金額だけを検査します |
| `--stop` | 最初にチェックが失敗した時点で停止します |
| `--json` | 指摘事項を JSON 配列として出力します |

## 取り組んでいる課題

このプロジェクトの原動力はエッジケースです。一つ目の例として、ある金額を三等分するときは、余った 1 セントをどこかに割り当てなければなりません。二つ目の例として、$ のような記号は多くの通貨で共用されています。

## チェック項目

- ISO 4217 のコードは、通貨の呼称単位が変更されると改定されます。
- 補助単位の桁数は通貨ごとに異なり、JPY には補助単位がなく、KWD は 3 桁です。
- 丸め規則(偶数丸めか四捨五入か)によって合計値が変わります。
- 浮動小数点演算では、ほとんどの小数のセント値を正確に表現できません。

## よくある質問

**同じ入力なら出力も同じですか?**
はい、バイト単位で一致します。

**本格的なフレームワークにしないのはなぜですか?**
依存関係のツリーを増やさずに、スクリプトへそのまま入れて使えることを狙っているからです。

**大きな入力にも対応できますか?**
金額を少しずつ読み込むため、メモリ使用量は低く抑えられます。

**元の金額データに手を加えますか?**
決して加えません。修正を依頼された場合は、新しいファイルに出力します。


## 問題の報告

不具合が再現する最小の金額を添えて、Issue を作成してください。

## 参考情報

三つに割った金額の端数の 1 セントは、どれか一つに寄せる必要があります。$ という記号だけでは、どの通貨かは特定できません。通貨のデノミネーションが行われると、ISO 4217 コードは変わります。最小単位も一様ではなく、JPY にはなく、KWD には三桁あります。half-even と half-up のどちらで丸めるかは、総額に影響します。浮動小数点数では、大半の十進セント値に誤差が生じます。

## 実行例

```
[WARN] gimoz amount=1 splitting an amount three ways must place the leftover cent 
[OK] gimoz amount=2 a symbol like $ is shared by many currencies
[WARN] gimoz amount=3 ISO 4217 codes change when currencies are redenominated
[OK] gimoz amount=4 currencies have different minor units: JPY has none, KWD has
[FIXABLE] gimoz amount=5 rounding rules (half-even vs half-up) change totals
[WARN] gimoz amount=6 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] gimoz amount=7 splitting an amount three ways must place the leftover cent 
[OK] gimoz amount=8 a symbol like $ is shared by many currencies
[OK] gimoz amount=9 ISO 4217 codes change when currencies are redenominated
```

## テスト方法

テストは小さな入力に対してすべてのチェックを実行し、結果をゴールデンファイルと比較します。退行が見つかった場合は、ゴールデンファイルを新たに追加します。

## 基本原則

結果は stdout に、エラーは stderr に出します。失敗時は閉じる側に倒し、オプションで緩めます。結果の並び順は安定しています。

## リリース情報

- 0.1.0 を GitHub のリリースとして公開しました。

## gimoz の使い方

この手引きでは、金額データに対する gimoz の実行方法を、一回きりの negative trace 確認から CI ジョブ内の一ステップまで示します。

Python から呼び出すときの書き方:

終了コードの意味は、検出なしが 0、失敗したチェックがある場合が 1、読み込めない入力が 2 です。

## 利用できるコマンドライン引数

| 引数 | はたらき |
| --- | --- |
| `--from-stdin` | データを標準入力経由で読み込みます |
| `--apply` | 直した内容を別の新規ファイルとして保存します |
| `--first N` | 最初から数えて N 件分の金額のみを調べます |
| `--stop` | 一件でもチェックに失敗したら、そこで中断します |
| `--json` | 検出結果の一覧を JSON の配列形式で書き出します |

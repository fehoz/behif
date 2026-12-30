# dijiw

dijiw は、ログファイルの latency guard を扱うためにプロジェクト間で何度もコピーしていたスクリプトから生まれました。

dijiw: latency guard のための小型のログユーティリティ(Python)


## リンク

- [リリース](https://github.com/fehoz/behif/releases)と[Wiki](https://github.com/fehoz/behif/wiki)

## 理由

ここでのバグの大半は 2 つの細部が原因です。1 つ目に、トレース ID はトレーサーによって 16 進数、UUID、base64 のいずれにもなります。2 つ目に、タイムゾーンは明記されず暗黙にされることがよくあります。

## インストール

```sh
pip install git+https://github.com/fehoz/behif
```

実行時の依存はありません。Python 3.10 以降で動作確認しています。

## 使い方

```sh
python -m dijiw input.log
```

コードから呼び出す場合:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

終了ステータスは、すべての行が通れば 0、確認が必要なものがあれば 1、入力が不正なら 2 です。

## オプション

| フラグ | 動作 |
|---|---|
| `--max N` | N 行で停止する |
| `--quiet` | 何も出力せず、終了コードだけを設定する |
| `--stdin` | ファイルではなく標準入力から読み込む |

## 対応しているエッジケース

- ログのローテーションによって、1 つのイベントが 2 つのファイルに分かれることがあります。
- サービスが混在すると、同じファイル内に複数のタイムスタンプ形式が現れます。
- TTY を誤検出すると、ANSI のカラーコードがファイルに混入します。
- 複数行のスタックトレースは、行単位のツールを壊します。

## FAQ

**CI で実行できますか?**
はい。終了コードが取り決めになっており、`--report json` を使えば機械で読める詳細も得られます。

**非常に大きな入力はどうなりますか?**
形式が許す範囲で行をストリーム処理するので、メモリ使用量はほぼ一定に保たれます。


## 制限事項

極端な入力に対しては、速度よりも予測できる動作を優先します。

## コントリビュート

失敗を再現する最小の入力を添えた Issue が、いちばん役に立つ報告です。

## 背景

トレース ID はトレーサーによって 16 進数、UUID、base64 のいずれにもなります。タイムゾーンは明記されず暗黙にされることがよくあります。ログのローテーションによって、1 つのイベントが 2 つのファイルに分かれることがあります。サービスが混在すると、同じファイル内に複数のタイムスタンプ形式が現れます。TTY を誤検出すると、ANSI のカラーコードがファイルに混入します。複数行のスタックトレースは、行単位のツールを壊します。

## レポート例

```
dijiw: line 1: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
dijiw: line 2: fix - time zones are often implied rather than written
dijiw: line 3: warn - log rotation can split one event across two files
dijiw: line 4: warn - timestamps come in several formats in the same file once ser
dijiw: line 5: fix - ANSI colour codes end up in files when a TTY is detected wro
dijiw: line 6: ok - multi-line stack traces break line-oriented tools
dijiw: line 7: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
dijiw: line 8: warn - time zones are often implied rather than written
dijiw: line 9: fix - log rotation can split one event across two files
```

## テスト

テストスイートは、上に挙げた各エッジケースを main.py のエントリポイントに通し、レポートを保存済みの期待値とバイト単位で比較します。バグを修正するたびに、フィクスチャと期待レポートを追加してください。

## 設計方針

パーサーは黙って推測することはなく、曖昧さは報告します。エラーは stderr へ、指摘は stdout へ出力します。既定は厳格で、フラグで緩めます。

## 変更履歴

- 0.1.0: 最初のリリース。

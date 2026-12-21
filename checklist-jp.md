# DuckDB 2.0.1 に統計関数(集約関数)を組み込むときのチェックリスト

[English](checklist.md) | 日本語

DuckDB のソースに統計関数を直接書き込んで追加するときに確認する項目の一覧.
手順そのものは [README-jp.md](README-jp.md) を参照する.

- 対象は1変数 `f(x)` または2変数 `f(y, x)` の数値を受け取る統計の集約関数
  (分散, 歪度, 相関など. 戻り値は数値)
- 各項目の根拠は, 下の公式資料に限る. 括弧内の略記で示す
- 公式資料に記載がなく, 自分で決める必要がある事項は最後の節にまとめた

## 根拠とした公式資料

2026-12-21 に内容を確認した. Web はすべて DuckDB 2.0 版.

<!-- markdownlint-disable MD013 -->
| 略記 | 資料 |
| --- | --- |
| W-AGG | [Aggregate Functions](https://duckdb.org/docs/2.0/sql/functions/aggregates)(特に Statistical Aggregates の節) |
| W-WIN | [Window Functions](https://duckdb.org/docs/2.0/sql/functions/window_functions) |
| W-NUM | [Numeric Types](https://duckdb.org/docs/2.0/sql/data_types/numeric) |
| W-NULL | [NULL Values](https://duckdb.org/docs/2.0/sql/data_types/nulls) |
| W-CAST | [Typecasting](https://duckdb.org/docs/2.0/sql/data_types/typecasting) |
| W-BUILD | [Building DuckDB from Source](https://duckdb.org/docs/2.0/dev/building/overview) |
| W-CONF | [Build Configuration](https://duckdb.org/docs/2.0/dev/building/build_configuration) |
| W-MAC | [Building on macOS](https://duckdb.org/docs/2.0/dev/building/macos) |
| W-TRB | [Troubleshooting](https://duckdb.org/docs/2.0/dev/building/troubleshooting) |
| W-ERR | [Internal Errors](https://duckdb.org/docs/2.0/dev/internal_errors) |
| W-TEST | [sqllogictest Introduction](https://duckdb.org/docs/2.0/dev/sqllogictest/intro), [Writing Tests](https://duckdb.org/docs/2.0/dev/sqllogictest/writing_tests) |
| W-RES | [Result Verification](https://duckdb.org/docs/2.0/dev/sqllogictest/result_verification) |
| W-DBG | [Debugging](https://duckdb.org/docs/2.0/dev/sqllogictest/debugging) |
| W-CATCH | [Catch C/C++ Tests](https://duckdb.org/docs/2.0/dev/sqllogictest/catch) |
| CF | ソースの `extension/core_functions/README.md` |
| AGG | ソースの `extension/core_functions/aggregate/README.md` |
| WIN | ソースの `src/function/window/README.md` |
| CONTRIB | ソースの `CONTRIBUTING.md` |
| AGENTS | ソースの `AGENTS.md` |
<!-- markdownlint-enable MD013 -->

## 1. 関数の仕様を決める

### 既存の統計関数との関係

- [ ] 同じ統計量が既存の統計関数にないことを確かめた. 2.0 の統計関数は次のとおり(W-AGG).
  `corr`, `covar_pop`, `covar_samp`, `entropy`, `kurtosis`, `kurtosis_pop`,
  `mad`, `median`, `mode`, `quantile_cont`, `quantile_disc`, `regr_*`, `sem`,
  `skewness`, `stddev_pop`, `stddev_samp`, `var_pop`, `var_samp`
- [ ] 名前は既存の慣例に合わせた. バイアス補正ありは `_samp`, 補正なしは `_pop`
  (例 `var_samp` / `var_pop`, `kurtosis` / `kurtosis_pop`. W-AGG)
- [ ] 説明文(`description`)に, 何を計算するかとバイアス補正の有無を書いた.
  既存の例: "The population variance, which does not include bias correction."(W-AGG)
- [ ] 2変数の関数は既存と同じく `(y, x)` の順にした
  (`covar_pop(y, x)`, `regr_slope(y, x)` など. W-AGG)
- [ ] 既存の関数との関係式を確かめた. 新しい関数の検算に使える.
  例 `var_pop(x) = var_samp(x) * (1 - 1 / count(x))`(W-AGG)

### NULL と空の入力

- [ ] NULL を無視する. 1変数なら NULL の値を, 2変数ならどちらかが NULL の組を無視する
  (統計関数はすべてそうなっている. W-AGG, W-NULL)
- [ ] 空のグループでは NULL を返す(`count` 以外の集約関数の共通の規則. W-AGG)

### 浮動小数点

- [ ] DOUBLE は IEEE 754 の倍精度で, 精度は少なくとも 15 桁(W-NUM)
- [ ] 入力に `Infinity`, `-Infinity`, `NaN` が含まれる場合の結果を決めた.
  DuckDB は IEEE 754 に従うが, `NaN` どうしは等しいとみなす点だけ異なる(W-NUM)
- [ ] 範囲, 無限大, アンダーフロー, 不正な演算の場合を検討した.
  W-NUM は "evaluate your implementation carefully for corner cases" と求めている
- [ ] 誤差の小さい算法を選んだ. 浮動小数点の演算は近似にすぎない(W-NUM).
  既存の `fsum` / `favg` は誤差を抑えるため Kahan の総和法を使う(W-AGG)

### 入力の型

- [ ] 引数を `DOUBLE` で宣言した場合に受け付ける型を把握した. 整数型, `FLOAT`, `DECIMAL` は
  `DOUBLE` へ暗黙に変換される. `VARCHAR` と `BOOLEAN` は明示的な変換が必要(W-CAST)
- [ ] 幅の大きい整数や `DECIMAL` を `DOUBLE` に変換すると精度を失うことがある(W-CAST).
  問題になるなら型ごとに実装を持つ `*_set` を検討する(CF)

### SQL の構文との組み合わせ

- [ ] `FILTER` 句, `DISTINCT`, 引数の中の `ORDER BY` と組み合わせられる.
  `DISTINCT` はどの集約関数にも使え, 重複を除いた値だけで計算する(W-AGG)
- [ ] 順序に依存するかを決めた. 多くの集約関数は順序に依存せず,
  引数の中の `ORDER BY` は解析されて捨てられる. 統計関数で順序に依存するのは `mode` だけ(W-AGG)
- [ ] 窓関数として使える. すべての集約関数は窓関数として使え,
  統計関数も含まれる(W-WIN). `FILTER`, `DISTINCT`, `ORDER BY` 引数, `EXCLUDE` 句も対象(W-WIN)
- [ ] 窓関数の API で新しく作る必要はない. その API は,
  窓付きの集約関数では実現できないものだけに使う(WIN)

## 2. functions.json に定義を書く

- [ ] 統計関数の `functions.json`(`extension/core_functions/aggregate/` の下)に要素を追加した(CF)
- [ ] `name`(SQL での名前), `parameters`, `description`, `example`, `type` を書いた.
  集約関数の `type` は `aggregate_function`(CF)
- [ ] 構造体名は `name` から決まる(例 `date_diff` → `DateDiffFun`). 重なるなら `struct` で指定する(CF)
- [ ] 別名が必要なら `aliases` に書いた(CF)

## 3. 登録コードを生成する

- [ ] `python3 scripts/generate_functions.py` を実行した(CF)
- [ ] 生成されたファイルを手で編集していない. 定義を変えたら生成し直す(AGENTS の Modifying Generated Files)

## 4. C++ で実装する

### 集約関数の部品(AGG)

- [ ] 1つの結果ごとに1つの状態(State)を持つ. `GROUP BY` ならグループごとに状態ができる
- [ ] 必須の演算を定義した: `size`, `initialize`, `update`, `finalize`.
  `combine` も必須(AGG の表では任意だが, 本文に "The `combine` operation is required.")
- [ ] テンプレート(`AggregateExecutor`)を使う場合は, 1行ずつの `Operation`, 同じ値をまとめて渡す
  `ConstantOperation`, `Combine`, `Finalize` を書く
- [ ] `Combine` は `source` を変更しない(呼び出し側が同じ状態を何度も使う. 窓関数の計算など)
- [ ] `IgnoreNull` を定義した. テンプレートが要求する
- [ ] 順序に依存しない関数なら `order_dependent` を `NOT_ORDER_DEPENDENT` にする.
  設定しないと順序に依存するとみなされ, 引数に `ORDER BY` があると値を並べ替えてから渡される
- [ ] `window`, `bind`, `statistics`, `serialize` は任意. 窓関数は通常
  `update`, `combine`, `finalize` で計算されるので, それで遅すぎる場合だけ `window` を書く
- [ ] `GetFunction()` を定義した. 型ごとに実装を持つ `*_set` なら `GetFunctions()`(CF)

### エラーの扱い

- [ ] 例外はクエリを止めるエラーにだけ使う. 想定内の状況は戻り値で扱う(CONTRIB)
- [ ] `D_ASSERT` はプログラムの誤りだけに使い, ユーザーの入力で発生させない(CONTRIB).
  内部エラーが起きるとデータベースは制限モードに入り, 以後の操作が失敗する(W-ERR)

### コードの書き方(CONTRIB, AGENTS)

- [ ] インデントはタブ, 1行 120 列以内. clang-format 11.0.1 で整形する(`make format-fix`)
- [ ] 型と関数は PascalCase, 変数とファイル名は snake_case
- [ ] `duckdb` 名前空間の中に書き, `using namespace` を使わない
- [ ] `int` などではなく `int64_t` などの幅を指定した型を使い, 件数や添字には `idx_t` を使う
- [ ] 名前のない定数を使わず `constexpr` にする
- [ ] コメントは短く, 変更の経緯は書かない(AGENTS)

## 5. ビルドする

- [ ] C++17 のコンパイラと CMake がある. Ninja を推奨(W-BUILD).
  macOS は Xcode と Homebrew を入れ, `brew install git cmake ninja`(W-MAC)
- [ ] ビルドの種類を選んだ(W-CONF).
  - `release`(既定): アサーションを除いて最適化. 動作確認だけならこれで足りる
  - `relassert`: `D_ASSERT` を検査する
  - `debug`: すべてのデバッグ情報とアサーション. 25 GB 以上のディスクが必要(W-BUILD)
- [ ] バージョンを指定した. `OVERRIDE_GIT_DESCRIBE` で上書きでき,
  未指定で git もない場合は仮のバージョンになる(ビルドは成功する. W-CONF の Building without Git)
- [ ] 並列ビルドは `GEN=ninja make`(W-BUILD). メモリ不足なら `GEN= make`(W-TRB)
  か `CMAKE_BUILD_PARALLEL_LEVEL=4 GEN=ninja make`(CONTRIB)
- [ ] 再ビルドを速くするなら ccache を入れる(W-BUILD)
- [ ] 新しいファイルを追加した場合, `DISABLE_UNITY=1` でもビルドできることを確かめた.
  unity ビルドは include の漏れを隠すことがある(W-CONF)
- [ ] macOS の `debug` ビルドで malloc の警告が出るなら `MallocNanoZone=0`(W-MAC)

## 6. SQL で動作を確かめる

1 で決めた仕様どおりに動くかを, ビルドした `duckdb` で確かめる.

- [ ] 手計算できる値, または既存の関数との関係式(1 の「既存の統計関数との関係」)と一致する
- [ ] 既存の統計関数の結果が変わっていない
- [ ] NULL を含む入力, NULL だけの入力, 空の入力(W-AGG)
- [ ] `Infinity`, `NaN` を含む入力, 極端に大きい値(W-NUM)
- [ ] 整数型, `DECIMAL` の入力と, 受け付けない型(`VARCHAR` など)の入力(W-CAST)
- [ ] `GROUP BY`, `FILTER`, `DISTINCT`, 引数の中の `ORDER BY`(W-AGG)
- [ ] 窓関数としての呼び出し: `OVER ()`, `PARTITION BY`, `ROWS BETWEEN ...` のような枠の指定(W-WIN)
- [ ] 引数の数を間違えた呼び出しがエラーになる(W-TEST: 誤った使い方もテストする)

## 7. テストを書く(公開や継続利用をするとき)

- [ ] SQL のテスト(sqllogictest)で書いた. C++ のテストは SQL だけでは足りない場合に限る(W-CATCH, CONTRIB)
- [ ] `test/sql` の下に `.test` ファイルを作った. 時間がかかるテストは `.test_slow`(W-TEST)
- [ ] 先頭に名前とグループのコメントを書いた(`# name:`, `# group:`. W-TEST)
- [ ] 正常系だけでなく, 境界の値と誤った使い方もテストした(W-TEST)
- [ ] 型を変えてテストした. 特に数値型(CONTRIB). `test_all_types()` が使える(W-TEST)
- [ ] 結果の列は `query I` で表す. `R` と `T` は古い書き方で, `I` だけを使う(W-RES)
- [ ] エラーは `statement error` の `----` の下に, メッセージの一部を書く(部分一致で判定. W-RES)
- [ ] 結果の行の順序は `rowsort` などより `ORDER BY` で固定する(W-RES)
- [ ] 1ファイルだけ実行して通った: `build/release/test/unittest test/sql/<パス>.test`(W-TEST, W-DBG)
- [ ] 既存のテストを壊していない. 速いテストは `make unit`, すべては `make allunit`(CONTRIB)
- [ ] 失敗の調査は debug ビルドで行う(W-DBG)

## 8. 公式資料どうしで食い違う点

<!-- markdownlint-disable MD013 -->
| 項目 | 資料ごとの記述 | 扱い |
| --- | --- | --- |
| `PRAGMA enable_verification` | W-TEST は最適化の有無で結果が一致するかを検証できると説明している. AGENTS は "it should no longer be used in new tests" | ソースの版に合う AGENTS に従い, 新しいテストには書かない |
| `combine` | AGG の表では任意, 本文では必須 | 必須として実装する |
<!-- markdownlint-enable MD013 -->

## 9. 公式資料に記載がなく, 自分で決める事項

<!-- markdownlint-disable MD013 -->
| 事項 | 状況 | 参考 |
| --- | --- | --- |
| 行数が足りない, 分散が 0 などで値が定義できないときの戻り値 | W-AGG は空のグループで NULL を返すことしか書いていない | 既存の `skewness` のテスト(`test/sql/aggregate/aggregates/test_skewness.test`)では NULL を返す |
| 結果が有限の値にならないとき | 記載なし | 既存の `skewness` は `Out of Range Error` になる(同じテストファイル) |
| 統計関数の戻り値の型 | 記載なし | 既存の統計関数のシグネチャは `duckdb_functions()` で確かめられる |
| DOUBLE の結果をテストで比べるときの許容誤差 | 記載なし(W-RES は `I` の使い方だけ) | `round()` などで桁をそろえてから比べる |
| `duckdb_functions()` に出る引数名 | 記載なし | README-jp.md の手順 3 |
| 新しい `.cpp` を追加するときのビルド設定 | 記載なし | README-jp.md の手順 3(`add_library_unity`) |
| `make generate-files` | AGENTS は勧めているが, tarball のソースでは最後の処理が動かない | README-jp.md の「参照するときの注意」. 生成スクリプトを直接実行する |
<!-- markdownlint-enable MD013 -->

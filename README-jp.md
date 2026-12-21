# DuckDB 2.0.1 に統計関数を1つ追加する最短手順

[English](README.md) | 日本語

DuckDB のソースに自作の統計関数を組み込み, ビルドして SQL で呼び出すまでの
最小の手順. 関数をどう書けば追加できるかを調べる PoC 用.

- テスト(unittest)の作成と実行, R での検算は省く.
- 題材は母集団の歪度 `skewness_pop(x)`(バイアス補正なし). DuckDB にはない
- duckdb-2.0.1.tar.gz を展開し修正・追記したソースでこの手順どおりに実行して確認した(結果は最後)
- 仕様, 実装, ビルド, テストの確認漏れを防ぐには [checklist-jp.md](checklist-jp.md) を使う.
  公式資料だけを根拠にした, 統計の集約関数を前提とするチェックリスト

## 全体像

関数1つの追加に必要なのは次の3つだけ. 登録処理は手で書かない.

| # | 作業 | ファイル |
| --- | --- | --- |
| 1 | 関数の定義(名前, 引数, 説明)を書く | `functions.json` |
| 2 | 生成スクリプトで登録コードを作る | ヘッダと `function_list.cpp`(自動) |
| 3 | 計算処理と `GetFunction()` を書く | `skew.cpp` |

あとは `make` でビルドし, `duckdb` で SQL を実行する.

## この方法の位置づけ

実用上は「拡張機能ではなく, DuckDB のソースに直接書いて関数を追加する方法」と考えてよい.

- DuckDB 自身のソースツリーの `functions.json` と `.cpp` を書き換え, DuckDB 全体と一緒にビルドする.
  別のリポジトリや extension-template は使わない
- できた `duckdb` に最初から組み込まれ, `INSTALL` / `LOAD` なしで SQL から呼べる
- 別にビルドした拡張機能を後から読み込む, 一般的な意味での拡張機能とは違う

ただし仕組みとしては, 書き込み先の `extension/core_functions` は
ソースの中に置かれた拡張機能(in-tree extension)で, 本体に静的リンクされている.

- `extension/core_functions/core_functions_extension.cpp` で
  `CoreFunctionsExtension` として定義され, ロード時に `ExtensionLoader` を通して関数を登録する
- `extension/extension_config.cmake` の
  `duckdb_extension_statically_link(core_functions)` で常に本体へ静的リンクされる
- ビルドした `duckdb` で確認すると, `core_functions` は `STATICALLY_LINKED` でロード済み
  (次のコマンドはソースのルートで実行する)

```bash
./build/release/duckdb -c "
SELECT extension_name, loaded, install_mode
FROM duckdb_extensions() WHERE extension_name = 'core_functions';"
```

本体の `src/function/` の下にも `functions.json` があり
(`aggregate/distributive`, `window/*` など),
`count`, `min`, `max`, `first`, `any_value` などの基本の関数はこちらにある. 登録は同じ生成スクリプトで行う.
統計関数を足すなら, 既存の分け方に合わせて `extension/core_functions/aggregate/` に書く.

本体のソースを変える方法は, DuckDB を更新するたびに変更をやり直す必要がある.
自作の関数を使い続けるなら,
extension-template(<https://github.com/duckdb/extension-template>)で独立した拡張機能にする方が保守しやすい.

## 前提

- macOS, Apple Clang, CMake, Ninja, Python 3
- ソースは GitHub の v2.0.1 の tarball. 以降のパスはソースのルートからの相対パス

```bash
mkdir -p ~/duckdb && cd ~/duckdb
curl -L -o duckdb-2.0.1.tar.gz \
  https://github.com/duckdb/duckdb/archive/refs/tags/v2.0.1.tar.gz
tar xzf duckdb-2.0.1.tar.gz
cd duckdb-2.0.1
```

## 手順 1: functions.json に定義を書く

`extension/core_functions/aggregate/distributive/functions.json` の
`skewness` の要素の直後に追加する.

<!-- markdownlint-disable MD013 -->
```json
    {
        "name": "skewness_pop",
        "parameters": "x",
        "description": "Returns the population skewness of all input values, without bias correction",
        "example": "skewness_pop(A)",
        "type": "aggregate_function"
    },
```
<!-- markdownlint-enable MD013 -->

<!-- markdownlint-disable MD013 -->
| キー | 意味 |
| --- | --- |
| `name` | SQL での関数名. C++ の構造体名はここから自動で決まる(`skewness_pop` → `SkewnessPopFun`) |
| `parameters` | 引数名(複数ならカンマ区切り). `duckdb_functions()` ではシグネチャ側の名前(既定 `col0`)が優先され, ここは引数の数が合わないときだけ使われる(下記) |
| `description`, `example` | 説明と使用例. `duckdb_functions()` の `description` と `examples` 列に出る |
| `type` | `aggregate_function`(集約関数). スカラー関数なら `scalar_function`. 型ごとに実装を持つ場合は `*_set` で, `GetFunction()` の代わりに `GetFunctions()` を定義する |
<!-- markdownlint-enable MD013 -->

## 手順 2: 生成スクリプトを実行する

```bash
python3 scripts/generate_functions.py
```

次の2か所が自動で生成される. 生成されたファイルは手で編集しない.

- `extension/core_functions/include/core_functions/aggregate/distributive_functions.hpp`
  に `struct SkewnessPopFun`(名前などの定数と `GetFunction()` の宣言)
- `extension/core_functions/function_list.cpp` に
  `DUCKDB_AGGREGATE_FUNCTION(SkewnessPopFun),`(この1行で起動時に関数が登録される.
  中身の `GetFunction()` は手順 3 で書く)

## 手順 3: 計算処理を書く

`extension/core_functions/aggregate/distributive/skew.cpp` に2か所追加する.
実際のファイルはタブでインデントする(以下は表示のためスペース).

### 3-1. 演算の構造体

無名名前空間の閉じ括弧 `} // namespace` の直前に追加する.

<!-- markdownlint-disable MD013 -->
```cpp
struct SkewnessPopOperation : public SkewnessOperation {
    template <class TARGET_TYPE, class STATE>
    static void Finalize(STATE &state, TARGET_TYPE &target, AggregateFinalizeData &finalize_data) {
        if (state.n == 0 || state.m2 <= 0) {
            finalize_data.ReturnNull();
            return;
        }
        const double n = static_cast<double>(state.n);
        target = std::sqrt(n) * (state.m3 / state.m2) / std::sqrt(state.m2);
    }
};
```
<!-- markdownlint-enable MD013 -->

### 3-2. GetFunction()

ファイル末尾の `} // namespace duckdb` の直前に追加する.

<!-- markdownlint-disable MD013 -->
```cpp
AggregateFunction SkewnessPopFun::GetFunction() {
    return AggregateFunction::UnaryAggregate<SkewState, double, double, SkewnessPopOperation>(LogicalType::DOUBLE,
                                                                                              LogicalType::DOUBLE);
}
```
<!-- markdownlint-enable MD013 -->

### 書き方の要点

集約関数は「状態(State)」と「演算(Operation)」の組で書く.

| 部品 | 役割 | 今回 |
| --- | --- | --- |
| 状態 `SkewState` | 途中結果を持つ構造体(n, 平均, m2, m3) | 既存をそのまま使う |
| `Operation` | 1行ずつ値を取り込み, 状態を更新する(`aggregate/README.md` の `update`) | 継承元を使う |
| `Combine` | 並列処理で分けて集計した状態を1つにまとめる | 継承元を使う |
| `Finalize` | 状態から最終結果を計算する. NULL を返すなら `ReturnNull()` | ここだけ書く |
| `GetFunction()` | 上の部品を組み立てて関数を返す | 新規 |

- `UnaryAggregate<状態, 入力型, 出力型, 演算>(引数の型, 戻り値の型)` で
  1引数の集約関数ができる. C++ の `double` と SQL の `DOUBLE` を対応させる
- 既存の `SkewnessOperation` を継承し, `Finalize` だけを定義し直すのが最も簡単.
  並列処理(`Combine`)と窓関数(`OVER`)にも自動で対応する
- 計算式: g1 = sqrt(n) × m3 / m2^1.5(m2, m3 は平均からの偏差の2乗和と3乗和)
- `duckdb_functions()` の引数名は, 何もしないと `col0` になる
  (`src/include/duckdb/function/function.hpp` の既定名 `col%d`).
  `x` と表示したいときは次のように書く(実測で `[x]` になる)

<!-- markdownlint-disable MD013 -->
```cpp
AggregateFunction SkewnessPopFun::GetFunction() {
    auto fun = AggregateFunction::UnaryAggregate<SkewState, double, double, SkewnessPopOperation>(LogicalType::DOUBLE,
                                                                                                  LogicalType::DOUBLE);
    fun.GetSignature().GetParameter(0).SetName("x");
    return fun;
}
```
<!-- markdownlint-enable MD013 -->

- 新しい `.cpp` ファイルに書く場合は, 同じディレクトリの `CMakeLists.txt` の
  `add_library_unity(...)` にファイル名を足す(今回は既存ファイルなので不要)

## 手順 4: ビルドする

```bash
OVERRIDE_GIT_DESCRIBE=v2.0.1 make
```

- 成果物は `build/release/duckdb`
- `OVERRIDE_GIT_DESCRIBE` を付けないとバージョンが dev 版扱いになり,
  `INSTALL` による拡張機能のダウンロードが失敗する(配布サーバに該当するバージョンがなく 404 になる).
  付けずにビルドした場合の関数の動作は確認していないので, 付けておく
- 以前に拡張機能(`BUILD_EXTENSIONS` や vcpkg)付きでビルドした
  `build/release` があり, CMake の構成段階で失敗する場合は,
  `rm -rf build/release` してからやり直す(設定がキャッシュに残るため)

## 手順 5: SQL で動作確認する

```bash
./build/release/duckdb -c "
SELECT skewness_pop(x), skewness(x)
FROM (VALUES (1), (2), (3), (10)) t(x);"
```

期待値: `skewness_pop` = 1.0182337649086284, `skewness` = 1.763632614803888.
(平均 4, m2 = 50, m3 = 180 なので g1 = 2 × 180 / 50^1.5)

関数が登録されているかも確認できる.

```bash
./build/release/duckdb -c "
SELECT function_name, function_type, parameters, description
FROM duckdb_functions() WHERE function_name = 'skewness_pop';"
```

## 実行結果

2026-12-20, tarball を一時フォルダに展開し直し, 手順 1〜5 をこの文書のとおりに実行した.

<!-- markdownlint-disable MD013 -->
| 確認 | 結果 |
| --- | --- |
| 生成スクリプト | ヘッダに `SkewnessPopFun`, `function_list.cpp` に1行が追加された |
| ビルド | 成功(652 ステップ, 新規ビルドで 3 分 33 秒, Ninja 並列). エラー・警告 0 件(release ビルドは `-Wall` 等の警告オプションを付けない) |
| `select version()` | v2.0.1 |
| `skewness_pop`(1, 2, 3, 10) | 1.0182337649086284(期待値と一致) |
| `skewness`(同じデータ) | 1.763632614803888(既存関数は変化なし) |
| 定数(5, 5) / NULL のみ | NULL / NULL |
| GROUP BY(g=1: 1, 2, 3, 10 / g=2: 4) | 1.0182337649086284 / NULL |
| 窓関数 `skewness_pop(x) OVER ()` | 1.0182337649086284 |
| `duckdb_functions()` | `skewness_pop`, aggregate, 引数名 `[col0]`, 説明文あり |
<!-- markdownlint-enable MD013 -->

差分ビルドは短い. 上のビルド後に `GetFunction()` を `SetName` 付きに書き換えて
`make` し直したところ, 7 ステップ, 35 秒だった(引数名は `[x]` になった).

## 元に戻す

展開したディレクトリ(`duckdb-2.0.1`)を削除し, tarball を展開し直すのが最も簡単.

## 参考

ソースに同梱の README(公式の説明. パスはソースのルートから).
duckdb.org のドキュメントには, ソースに関数を追加する手順のページはない(2026-12-20 確認).

<!-- markdownlint-disable MD013 -->
| ファイル | 内容 |
| --- | --- |
| `extension/core_functions/README.md` | 関数の追加方法. `functions.json` の各キー(省略可能な `struct`, `aliases` を含む)と生成スクリプト, 定義する `GetFunction()`. 本体に静的リンクされる拡張機能のソースに書く方法 |
| `extension/core_functions/aggregate/README.md` | 集約関数の仕組み. 状態(State)と演算(`initialize`, `update`, `combine`, `finalize`, `window` など)の役割, `AggregateExecutor`. 書く場所に関係なく使える説明で, 別の拡張機能で作る場合にも当てはまる |
| `src/function/window/README.md` | 本体(`src/`)の窓関数の仕組みと登録方法. 拡張機能から窓関数を追加する API にも触れている |
<!-- markdownlint-enable MD013 -->

## ソースにコードを書いて拡張するための資料

拡張機能(extension-template)を作るのではなく, DuckDB のソースを直接変更して機能を追加するときに参照する公式の資料.
関数の追加そのものは, 上の「参考」の README を参照する.
いずれも DuckDB 2.0.1 のソースと duckdb.org で確認した(2026-12-20).

ソースに同梱の資料(パスはソースのルートから).

<!-- markdownlint-disable MD013 -->
| ファイル | 内容 |
| --- | --- |
| `CONTRIBUTING.md` | 開発の約束事. ビルド(`make`, `make debug`, `GEN=ninja make`), テストの方針(sqllogictest 形式を推奨, `make unit` / `make allunit`, 遅いテストは `.test_slow`), 書式(タブ, 120 列, clang-format 11.0.1, `make format-fix`), C++ のガイドライン, エラー処理, 命名規則 |
| `AGENTS.md` | ソース全体の案内. ビルドとテストのコマンド, テストファイルの書式, 処理の流れ(parser → planner → optimizer → execution), ディレクトリ構成, Vector API, 生成されるファイルの扱い |
| `src/README.md` | 本体の構成要素(parser, planner, optimizer, execution, catalog, storage, transaction)の概要 |
| `extension/README.md` | 拡張機能の種類(in-tree / out-of-tree)と, 本体への静的リンクの仕組み. `core_functions` のような in-tree 拡張の位置づけが分かる |
| `test/README.md` | unittest の実行方法と, テストで使える環境変数 |
| `test/sqlite/README.md` | テストランナー(sqllogictest)に DuckDB が加えた機能(`test_env`, `require-env`, `tags`) |
| `scripts/generate_functions.py` | `functions.json` から登録コードを生成するスクリプト本体(手順 2 で実行するもの) |
<!-- markdownlint-enable MD013 -->

duckdb.org の開発者向けページ(DuckDB 2.0 版).

<!-- markdownlint-disable MD013 -->
| ページ | 内容 |
| --- | --- |
| [Overview](https://duckdb.org/docs/2.0/dev/overview) | 開発者向けドキュメントの入口 |
| [Building DuckDB from Source](https://duckdb.org/docs/2.0/dev/building/overview) | ソースからのビルド方法 |
| [sqllogictest Introduction](https://duckdb.org/docs/2.0/dev/sqllogictest/intro) | テストの枠組み(sqllogictest)の概要 |
| [Writing Tests](https://duckdb.org/docs/2.0/dev/sqllogictest/writing_tests) | テストファイルの書き方 |
<!-- markdownlint-enable MD013 -->

参照するときの注意(2026-12-20 確認).

- `AGENTS.md` にあるビルドの案内のリンク
  <https://duckdb.org/docs/dev/building/overview> は 404 になる.
  上の表の Building DuckDB from Source(2.0 版)を使う
- `CONTRIBUTING.md` と `AGENTS.md` にあるテストの案内のリンク
  <https://duckdb.org/dev/testing> は,
  2.0 版の sqllogictest の Overview(<https://duckdb.org/docs/2.0/dev/sqllogictest/overview>)に転送される
- `AGENTS.md` が勧める `make generate-files` は, 最後の処理(生成で変わったファイルの一覧を作る)が
  バージョン管理されていない tarball のソースでは動かない(処理の中身から判断. 実行はしていない).
  関数の登録コードは, 手順 2 のように `scripts/generate_functions.py` を直接実行して作る

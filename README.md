# Shortest Steps to Add One Statistical Function to DuckDB 2.0.1

English | [日本語](README-jp.md)

The minimum steps to build your own statistical function into the DuckDB source,
build it, and call it from SQL. This is a PoC to learn how a function is written
and added.

- Writing and running tests (unittest) and cross-checking with R are omitted
- The example is the population skewness `skewness_pop(x)` (no bias
  correction). DuckDB does not have it
- Verified by extracting duckdb-2.0.1.tar.gz, modifying the source, and running
  these steps exactly as written (results at the end)
- To make sure nothing is missed (specification, implementation, build, tests),
  see [checklist.md](checklist.md). It is based only on the official documents
  and assumes a statistical aggregate function

## Overview

Adding one function takes only these three steps. You do not write any
registration code by hand.

<!-- markdownlint-disable MD013 -->
| # | Task | File |
| --- | --- | --- |
| 1 | Write the function definition (name, parameters, description) | `functions.json` |
| 2 | Generate the registration code with a script | header and `function_list.cpp` (generated) |
| 3 | Write the computation and `GetFunction()` | `skew.cpp` |
<!-- markdownlint-enable MD013 -->

Then build with `make` and run SQL with `duckdb`.

## What kind of method this is

In practice, you can think of it as "adding a function by writing it directly
into the DuckDB source, not as an extension".

- You edit `functions.json` and a `.cpp` file in DuckDB's own source tree and
  build them together with the whole of DuckDB. No separate repository or
  extension-template is used
- The function is built into the resulting `duckdb` and can be called from SQL
  without `INSTALL` / `LOAD`
- This differs from an extension in the usual sense, which is built separately
  and loaded later

Under the hood, however, the target directory `extension/core_functions` is an
extension placed inside the source tree (in-tree extension) and statically
linked into the core.

- It is defined as `CoreFunctionsExtension` in
  `extension/core_functions/core_functions_extension.cpp`, and registers its
  functions through `ExtensionLoader` when loaded
- `duckdb_extension_statically_link(core_functions)` in
  `extension/extension_config.cmake` always links it statically into the core
- In the built `duckdb`, `core_functions` shows as `STATICALLY_LINKED` and
  already loaded (run the following command at the source root)

```bash
./build/release/duckdb -c "
SELECT extension_name, loaded, install_mode
FROM duckdb_extensions() WHERE extension_name = 'core_functions';"
```

The core's `src/function/` also has `functions.json` files
(`aggregate/distributive`, `window/*`, and others), and basic functions such as
`count`, `min`, `max`, `first`, and `any_value` live there. They are registered
by the same generator script. To add a statistical function, follow the existing
layout and write it under `extension/core_functions/aggregate/`.

Changing the core source means redoing your changes every time you update
DuckDB. If you keep using your own functions, a standalone extension built from
extension-template (<https://github.com/duckdb/extension-template>) is easier to
maintain.

## Prerequisites

- macOS, Apple Clang, CMake, Ninja, Python 3
- The source is the v2.0.1 tarball from GitHub. Paths below are relative to the
  source root

```bash
mkdir -p ~/duckdb && cd ~/duckdb
curl -L -o duckdb-2.0.1.tar.gz \
  https://github.com/duckdb/duckdb/archive/refs/tags/v2.0.1.tar.gz
tar xzf duckdb-2.0.1.tar.gz
cd duckdb-2.0.1
```

## Step 1: Write the definition in functions.json

Add the entry right after the `skewness` element in
`extension/core_functions/aggregate/distributive/functions.json`.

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
| Key | Meaning |
| --- | --- |
| `name` | Function name in SQL. The C++ struct name is derived from it (`skewness_pop` → `SkewnessPopFun`) |
| `parameters` | Parameter names (comma-separated if several). In `duckdb_functions()` the names from the signature (default `col0`) take precedence; these are used only when the counts do not match (see below) |
| `description`, `example` | Description and usage example. Shown in the `description` and `examples` columns of `duckdb_functions()` |
| `type` | `aggregate_function`. Use `scalar_function` for a scalar function. If you have one implementation per type, use `*_set` and define `GetFunctions()` instead of `GetFunction()` |
<!-- markdownlint-enable MD013 -->

## Step 2: Run the generator script

```bash
python3 scripts/generate_functions.py
```

It generates the following two pieces. Do not edit generated files by hand.

- `struct SkewnessPopFun` (constants such as the name, and the `GetFunction()`
  declaration) in
  `extension/core_functions/include/core_functions/aggregate/distributive_functions.hpp`
- `DUCKDB_AGGREGATE_FUNCTION(SkewnessPopFun),` in
  `extension/core_functions/function_list.cpp` (this line registers the function
  at startup. The body of `GetFunction()` is written in step 3)

## Step 3: Write the computation

Add two pieces to `extension/core_functions/aggregate/distributive/skew.cpp`.
The real file is indented with tabs (spaces are used below for display).

### 3-1. The operation struct

Add it right before `} // namespace`, the closing brace of the anonymous
namespace.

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

Add it right before `} // namespace duckdb` at the end of the file.

<!-- markdownlint-disable MD013 -->
```cpp
AggregateFunction SkewnessPopFun::GetFunction() {
    return AggregateFunction::UnaryAggregate<SkewState, double, double, SkewnessPopOperation>(LogicalType::DOUBLE,
                                                                                              LogicalType::DOUBLE);
}
```
<!-- markdownlint-enable MD013 -->

### Key points

An aggregate function is written as a pair of a state and an operation.

<!-- markdownlint-disable MD013 -->
| Part | Role | This time |
| --- | --- | --- |
| State `SkewState` | Struct holding intermediate results (n, mean, m2, m3) | Reuse the existing one |
| `Operation` | Takes in values one row at a time and updates the state (`update` in `aggregate/README.md`) | Inherited |
| `Combine` | Merges states aggregated separately in parallel into one | Inherited |
| `Finalize` | Computes the final result from the state. Use `ReturnNull()` to return NULL | Only this is written |
| `GetFunction()` | Assembles the parts above and returns the function | New |
<!-- markdownlint-enable MD013 -->

- `UnaryAggregate<STATE, INPUT, OUTPUT, OP>(arg_type, return_type)` creates a
  one-argument aggregate function from the state, input type, output type and
  operation. Map C++ `double` to SQL `DOUBLE`
- The simplest way is to inherit the existing `SkewnessOperation` and redefine
  only `Finalize`. Parallel execution (`Combine`) and window functions (`OVER`)
  are then supported automatically
- Formula: g1 = sqrt(n) × m3 / m2^1.5 (m2 and m3 are the sums of squared and
  cubed deviations from the mean)
- If you do nothing, the parameter name in `duckdb_functions()` is `col0` (the
  default name `col%d` in `src/include/duckdb/function/function.hpp`). To show
  `x`, write it as follows (measured to show `[x]`)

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

- If you write in a new `.cpp` file, add the file name to
  `add_library_unity(...)` in the `CMakeLists.txt` of the same directory (not
  needed here because the file already exists)

## Step 4: Build

```bash
OVERRIDE_GIT_DESCRIBE=v2.0.1 make
```

- The output is `build/release/duckdb`
- Without `OVERRIDE_GIT_DESCRIBE` the version is treated as a dev build, and
  downloading extensions with `INSTALL` fails (the download server has no such
  version and returns 404). The behavior of the function in a build without it
  has not been checked, so set it
- If you have an existing `build/release` built with extensions
  (`BUILD_EXTENSIONS` or vcpkg) and the CMake configure step fails, run
  `rm -rf build/release` and build again (the settings remain in the cache)

## Step 5: Check it with SQL

```bash
./build/release/duckdb -c "
SELECT skewness_pop(x), skewness(x)
FROM (VALUES (1), (2), (3), (10)) t(x);"
```

Expected: `skewness_pop` = 1.0182337649086284, `skewness` = 1.763632614803888.
(The mean is 4, m2 = 50, m3 = 180, so g1 = 2 × 180 / 50^1.5)

You can also check that the function is registered.

```bash
./build/release/duckdb -c "
SELECT function_name, function_type, parameters, description
FROM duckdb_functions() WHERE function_name = 'skewness_pop';"
```

## Results

On 2026-12-20, the tarball was extracted again into a temporary folder and steps
1–5 were run exactly as written here.

<!-- markdownlint-disable MD013 -->
| Check | Result |
| --- | --- |
| Generator script | `SkewnessPopFun` added to the header, one line added to `function_list.cpp` |
| Build | Succeeded (652 steps, 3 min 33 s for a fresh build, Ninja in parallel). 0 errors and 0 warnings (release builds do not use warning options such as `-Wall`) |
| `select version()` | v2.0.1 |
| `skewness_pop` (1, 2, 3, 10) | 1.0182337649086284 (matches the expected value) |
| `skewness` (same data) | 1.763632614803888 (existing function unchanged) |
| Constant (5, 5) / NULL only | NULL / NULL |
| GROUP BY (g=1: 1, 2, 3, 10 / g=2: 4) | 1.0182337649086284 / NULL |
| Window function `skewness_pop(x) OVER ()` | 1.0182337649086284 |
| `duckdb_functions()` | `skewness_pop`, aggregate, parameter name `[col0]`, description present |
<!-- markdownlint-enable MD013 -->

Incremental builds are short. After the build above, `GetFunction()` was changed
to the `SetName` version and `make` was run again: 7 steps, 35 s (the parameter
name became `[x]`).

## Reverting

The simplest way is to delete the extracted directory (`duckdb-2.0.1`) and
extract the tarball again.

## References

READMEs bundled with the source (the official explanations; paths are from the
source root). The duckdb.org documentation has no page on adding a function to
the source (checked on 2026-12-20).

<!-- markdownlint-disable MD013 -->
| File | Contents |
| --- | --- |
| `extension/core_functions/README.md` | How to add a function. Each key of `functions.json` (including the optional `struct` and `aliases`), the generator script, and the `GetFunction()` to define. Describes writing into the source of an extension statically linked into the core |
| `extension/core_functions/aggregate/README.md` | How aggregate functions work. The roles of the state and the operations (`initialize`, `update`, `combine`, `finalize`, `window`, and others), and `AggregateExecutor`. Applies regardless of where you write the code, including a separate extension |
| `src/function/window/README.md` | How window functions in the core (`src/`) work and how they are registered. Also covers the API for adding window functions from an extension |
<!-- markdownlint-enable MD013 -->

## Documents for extending DuckDB by writing code in the source

Official documents to consult when you add features by changing the DuckDB
source directly, rather than by creating an extension (extension-template).
For adding a function itself, see the READMEs in "References" above.
All were checked against the DuckDB 2.0.1 source and duckdb.org (2026-12-20).

Documents bundled with the source (paths are from the source root).

<!-- markdownlint-disable MD013 -->
| File | Contents |
| --- | --- |
| `CONTRIBUTING.md` | Development conventions. Building (`make`, `make debug`, `GEN=ninja make`), testing policy (sqllogictest format preferred, `make unit` / `make allunit`, slow tests as `.test_slow`), formatting (tabs, 120 columns, clang-format 11.0.1, `make format-fix`), C++ guidelines, error handling, naming conventions |
| `AGENTS.md` | Guide to the whole source tree. Build and test commands, test file format, the processing pipeline (parser → planner → optimizer → execution), directory layout, the Vector API, handling of generated files |
| `src/README.md` | Overview of the core components (parser, planner, optimizer, execution, catalog, storage, transaction) |
| `extension/README.md` | Types of extensions (in-tree / out-of-tree) and how they are statically linked into the core. Explains where an in-tree extension such as `core_functions` fits |
| `test/README.md` | How to run unittest, and the environment variables available in tests |
| `test/sqlite/README.md` | Features DuckDB added to the test runner (sqllogictest): `test_env`, `require-env`, `tags` |
| `scripts/generate_functions.py` | The script that generates registration code from `functions.json` (the one run in step 2) |
<!-- markdownlint-enable MD013 -->

Developer pages on duckdb.org (DuckDB 2.0).

<!-- markdownlint-disable MD013 -->
| Page | Contents |
| --- | --- |
| [Overview](https://duckdb.org/docs/2.0/dev/overview) | Entry point of the developer documentation |
| [Building DuckDB from Source](https://duckdb.org/docs/2.0/dev/building/overview) | How to build from source |
| [sqllogictest Introduction](https://duckdb.org/docs/2.0/dev/sqllogictest/intro) | Overview of the testing framework (sqllogictest) |
| [Writing Tests](https://duckdb.org/docs/2.0/dev/sqllogictest/writing_tests) | How to write test files |
<!-- markdownlint-enable MD013 -->

Notes when consulting them (checked on 2026-12-20).

- The build guide link in `AGENTS.md`,
  <https://duckdb.org/docs/dev/building/overview>, returns 404. Use Building
  DuckDB from Source (2.0) in the table above
- The testing link in `CONTRIBUTING.md` and `AGENTS.md`,
  <https://duckdb.org/dev/testing>, redirects to the sqllogictest Overview for
  2.0 (<https://duckdb.org/docs/2.0/dev/sqllogictest/overview>)
- `make generate-files`, recommended in `AGENTS.md`, ends with a step (listing
  the files changed by the generators) that does not work on tarball source
  without version control (judged from the Makefile; not actually run).
  Generate the registration code by running `scripts/generate_functions.py`
  directly, as in step 2

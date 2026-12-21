# Checklist for adding a statistical (aggregate) function to DuckDB 2.0.1

English | [日本語](checklist-jp.md)

Items to check when you add a statistical function by writing it directly
into the DuckDB source. For the steps themselves, see [README.md](README.md).

- Scope: statistical aggregate functions that take numbers, with one argument
  `f(x)` or two arguments `f(y, x)` (variance, skewness, correlation, and so on).
  They return a number
- Every item is based only on the official documents listed below.
  The abbreviation in parentheses names the source
- Matters that the official documents do not cover, and that you must decide
  yourself, are collected in the last section

## Official documents used as sources

Contents checked on 2026-12-21. All web pages are the DuckDB 2.0 versions.

<!-- markdownlint-disable MD013 -->
| Abbreviation | Document |
| --- | --- |
| W-AGG | [Aggregate Functions](https://duckdb.org/docs/2.0/sql/functions/aggregates) (especially the Statistical Aggregates section) |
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
| CF | `extension/core_functions/README.md` in the source |
| AGG | `extension/core_functions/aggregate/README.md` in the source |
| WIN | `src/function/window/README.md` in the source |
| CONTRIB | `CONTRIBUTING.md` in the source |
| AGENTS | `AGENTS.md` in the source |
<!-- markdownlint-enable MD013 -->

## 1. Decide the function's specification

### Relation to existing statistical functions

- [ ] Confirmed that no existing statistical function computes the same
  statistic. The statistical functions in 2.0 are (W-AGG):
  `corr`, `covar_pop`, `covar_samp`, `entropy`, `kurtosis`, `kurtosis_pop`,
  `mad`, `median`, `mode`, `quantile_cont`, `quantile_disc`, `regr_*`, `sem`,
  `skewness`, `stddev_pop`, `stddev_samp`, `var_pop`, `var_samp`
- [ ] Followed the existing naming convention: `_samp` with bias correction,
  `_pop` without (for example `var_samp` / `var_pop`, `kurtosis` /
  `kurtosis_pop`. W-AGG)
- [ ] The `description` states what is computed and whether bias correction is
  applied. Existing example: "The population variance, which does not include
  bias correction." (W-AGG)
- [ ] A two-argument function takes `(y, x)` in that order, like the existing
  ones (`covar_pop(y, x)`, `regr_slope(y, x)`, and so on. W-AGG)
- [ ] Checked the relations to existing functions. They are useful for
  verifying the new function. For example
  `var_pop(x) = var_samp(x) * (1 - 1 / count(x))` (W-AGG)

### NULL and empty input

- [ ] NULLs are ignored: NULL values for one argument, and pairs where either
  value is NULL for two arguments (all statistical functions behave this way.
  W-AGG, W-NULL)
- [ ] An empty group returns NULL (the common rule for all aggregate functions
  except `count`. W-AGG)

### Floating point

- [ ] DOUBLE is IEEE 754 double precision, with a precision of at least
  15 digits (W-NUM)
- [ ] Decided the result when the input contains `Infinity`, `-Infinity` or
  `NaN`. DuckDB follows IEEE 754, with one exception: `NaN` compares equal to
  `NaN` (W-NUM)
- [ ] Considered ranges, infinities, underflows and invalid operations.
  W-NUM asks you to "evaluate your implementation carefully for corner cases"
- [ ] Chose an algorithm with small rounding error. Floating-point operations
  are only approximate (W-NUM). The existing `fsum` / `favg` use Kahan
  summation to reduce error (W-AGG)

### Input types

- [ ] Know which types are accepted when the argument is declared as `DOUBLE`.
  Integer types, `FLOAT` and `DECIMAL` are implicitly cast to `DOUBLE`.
  `VARCHAR` and `BOOLEAN` need an explicit cast (W-CAST)
- [ ] Casting wide integers or `DECIMAL` to `DOUBLE` can lose precision
  (W-CAST). If that matters, consider a `*_set` with an implementation per
  type (CF)

### Combination with SQL syntax

- [ ] The function can be combined with the `FILTER` clause, `DISTINCT` and
  `ORDER BY` inside the arguments. `DISTINCT` can be used with any aggregate
  function and computes over distinct values only (W-AGG)
- [ ] Decided whether the function depends on input order. Most aggregate
  functions do not, and `ORDER BY` inside their arguments is parsed and
  discarded. Among the statistical functions only `mode` depends on order
  (W-AGG)
- [ ] The function can be used as a window function. All aggregate functions,
  including the statistical ones, can be used as window functions (W-WIN).
  This also covers `FILTER`, `DISTINCT`, `ORDER BY` arguments and the
  `EXCLUDE` clause (W-WIN)
- [ ] No new window function needs to be created through the window function
  API. That API is only for functions that cannot be implemented as windowed
  aggregates (WIN)

## 2. Write the definition in functions.json

- [ ] Added an entry to the statistical `functions.json`
  (under `extension/core_functions/aggregate/`) (CF)
- [ ] Wrote `name` (the SQL name), `parameters`, `description`, `example` and
  `type`. For an aggregate function, `type` is `aggregate_function` (CF)
- [ ] The struct name is derived from `name` (for example `date_diff` →
  `DateDiffFun`). If it collides, set it with `struct` (CF)
- [ ] If aliases are needed, listed them in `aliases` (CF)

## 3. Generate the registration code

- [ ] Ran `python3 scripts/generate_functions.py` (CF)
- [ ] Did not edit the generated files by hand. After changing the definition,
  generate them again (Modifying Generated Files in AGENTS)

## 4. Implement it in C++

### Parts of an aggregate function (AGG)

- [ ] There is one state (State) per result. With `GROUP BY`, each group gets
  its own state
- [ ] Defined the required operations: `size`, `initialize`, `update` and
  `finalize`. `combine` is also required (the table in AGG marks it optional,
  but the text says "The `combine` operation is required.")
- [ ] When using the template (`AggregateExecutor`), wrote `Operation` for one
  row, `ConstantOperation` for the same value repeated, `Combine` and
  `Finalize`
- [ ] `Combine` does not modify `source` (the caller may use the same state
  several times, for example in window computations)
- [ ] Defined `IgnoreNull`. The template requires it
- [ ] For an order-insensitive function, set `order_dependent` to
  `NOT_ORDER_DEPENDENT`. Otherwise the function is treated as order-sensitive,
  and with `ORDER BY` in the arguments the values are sorted before they are
  passed in
- [ ] `window`, `bind`, `statistics` and `serialize` are optional. Window
  results are normally computed with `update`, `combine` and `finalize`.
  Write `window` only when that is too slow
- [ ] Defined `GetFunction()`, or `GetFunctions()` for a `*_set` with an
  implementation per type (CF)

### Error handling

- [ ] Exceptions are used only for errors that terminate the query. Expected
  situations are handled with return values (CONTRIB)
- [ ] `D_ASSERT` is used only for programmer errors and is never triggered by
  user input (CONTRIB). After an internal error, the database enters a
  restricted mode and later operations fail (W-ERR)

### Coding style (CONTRIB, AGENTS)

- [ ] Tabs for indentation, at most 120 columns per line. Format with
  clang-format 11.0.1 (`make format-fix`)
- [ ] Types and functions in PascalCase, variables and file names in snake_case
- [ ] Code is inside the `duckdb` namespace, without `using namespace`
- [ ] Fixed-width types such as `int64_t` instead of `int` and the like, and
  `idx_t` for counts and indices
- [ ] No unnamed magic numbers. Use `constexpr` instead
- [ ] Comments are short and do not describe the history of a change (AGENTS)

## 5. Build

- [ ] A C++17 compiler and CMake are available. Ninja is recommended (W-BUILD).
  On macOS, install Xcode and Homebrew, then `brew install git cmake ninja`
  (W-MAC)
- [ ] Chose the build type (W-CONF):
  - `release` (default): assertions stripped, optimized. Enough for a
    functional check
  - `relassert`: checks `D_ASSERT`
  - `debug`: all debug information and assertions. Needs at least 25 GB of
    disk space (W-BUILD)
- [ ] Set the version. It can be overridden with `OVERRIDE_GIT_DESCRIBE`.
  If it is not set and git is not available, a placeholder version is used
  (the build still succeeds. Building without Git in W-CONF)
- [ ] For parallel builds use `GEN=ninja make` (W-BUILD). If memory runs out,
  use `GEN= make` (W-TRB) or `CMAKE_BUILD_PARALLEL_LEVEL=4 GEN=ninja make`
  (CONTRIB)
- [ ] To speed up rebuilds, install ccache (W-BUILD)
- [ ] If a new file was added, confirmed that the build also succeeds with
  `DISABLE_UNITY=1`. The unity build can hide missing includes (W-CONF)
- [ ] If a macOS `debug` build prints a malloc warning, use
  `MallocNanoZone=0` (W-MAC)

## 6. Check the behavior with SQL

Check with the built `duckdb` that the function behaves as specified in 1.

- [ ] Matches a value you can compute by hand, or a relation to an existing
  function ("Relation to existing statistical functions" in 1)
- [ ] The results of existing statistical functions have not changed
- [ ] Input with NULLs, input of only NULLs, and empty input (W-AGG)
- [ ] Input with `Infinity` or `NaN`, and extremely large values (W-NUM)
- [ ] Integer and `DECIMAL` input, and input of types that are not accepted
  (such as `VARCHAR`) (W-CAST)
- [ ] `GROUP BY`, `FILTER`, `DISTINCT` and `ORDER BY` inside the arguments
  (W-AGG)
- [ ] Calls as a window function: `OVER ()`, `PARTITION BY`, and frames such
  as `ROWS BETWEEN ...` (W-WIN)
- [ ] A call with the wrong number of arguments fails with an error
  (W-TEST: also test incorrect usage)

## 7. Write tests (when publishing or using it long-term)

- [ ] Wrote the tests in SQL (sqllogictest). C++ tests only when SQL alone is
  not enough (W-CATCH, CONTRIB)
- [ ] Created a `.test` file under `test/sql`. Slow tests use `.test_slow`
  (W-TEST)
- [ ] Wrote name and group comments at the top (`# name:`, `# group:`. W-TEST)
- [ ] Tested boundary values and incorrect usage, not only the normal case
  (W-TEST)
- [ ] Tested with different types, especially numeric types (CONTRIB).
  `test_all_types()` can help (W-TEST)
- [ ] Result columns are written as `query I`. `R` and `T` are legacy, and only
  `I` should be used (W-RES)
- [ ] For an error, wrote part of the message under `----` after
  `statement error` (it is matched as a substring. W-RES)
- [ ] Fixed the row order with `ORDER BY` rather than `rowsort` and the like
  (W-RES)
- [ ] Ran the single file and it passed:
  `build/release/test/unittest test/sql/<path>.test` (W-TEST, W-DBG)
- [ ] Existing tests still pass. `make unit` for the fast tests, `make allunit`
  for all of them (CONTRIB)
- [ ] Investigate failures with a debug build (W-DBG)

## 8. Points where the official documents disagree

<!-- markdownlint-disable MD013 -->
| Item | What each document says | How it is handled here |
| --- | --- | --- |
| `PRAGMA enable_verification` | W-TEST explains that it verifies that results are identical with and without optimization. AGENTS says "it should no longer be used in new tests" | Follow AGENTS, which matches the source version, and do not write it in new tests |
| `combine` | Optional in the AGG table, required in the AGG text | Implement it as required |
<!-- markdownlint-enable MD013 -->

## 9. Matters the official documents do not cover, to decide yourself

<!-- markdownlint-disable MD013 -->
| Matter | Status | Reference |
| --- | --- | --- |
| The result when a value is undefined, for example too few rows or zero variance | W-AGG only says that an empty group returns NULL | The existing `skewness` test (`test/sql/aggregate/aggregates/test_skewness.test`) expects NULL |
| When the result is not finite | Not stated | The existing `skewness` raises an `Out of Range Error` (same test file) |
| The return type of statistical functions | Not stated | The signatures of existing statistical functions can be checked with `duckdb_functions()` |
| Tolerance when comparing DOUBLE results in tests | Not stated (W-RES only covers the use of `I`) | Round the digits with `round()` or similar before comparing |
| Parameter names shown by `duckdb_functions()` | Not stated | Step 3 of README.md |
| Build settings when adding a new `.cpp` file | Not stated | Step 3 of README.md (`add_library_unity`) |
| `make generate-files` | Recommended by AGENTS, but its last step does not work on tarball source | "Notes when consulting them" in README.md. Run the generator script directly |
<!-- markdownlint-enable MD013 -->

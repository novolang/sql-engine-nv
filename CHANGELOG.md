# Changelog

Newest first.  Below `1.0.0` a breaking change bumps the **minor**
number and a compatible one the **patch**; see [Version numbers in the
Orbit package registry](https://novo-lang.org/docs/registry/semver.html).

## 0.1.1 — 2026-11-29

### Changed

- `sqltok` calls `ascii.is_digit`, `ascii.is_ident_start` and `ascii.is_hex_digit` in place of its private `is_digit`, `is_alpha` and `hex_value`; `sqlast` calls `ascii.hex_value` in place of its private `hex_digit`; `sqlplan` calls `math.min` in place of its private `smaller`. No signature or answer changes. The `novo` floor is `>= 0.26.3`.

## 0.1.0 — 2026-11-03

### Changed

- Internal: ladders rewritten as match. The SQL scanner, the parser's keyword and punctuation dispatch, the expression evaluator and the cell ordering read as one match on the byte, the word, the enum or the storage class, and a failed step is propagated with `!`. The column lookup and the first-matching-row search answer an optional. No public signature or behaviour changed.

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-10

The package is implemented.  Every body behind the 0.0.1 interface is
written — the lexer, the recovering parser, the plan IR with its
rewrites and its row estimate, and the executor that runs a plan by
asking the host for pages — and that interface is unchanged, so a
consumer of 0.0.6 compiles against this release as it stands.

- **Stability moves from `draft` to `experimental`.**  A draft release
  is one whose bodies are `todo()`s; this one has none, and what stays
  provisional is the surface rather than the implementation.
- **Toolchain floor moves to `>= 0.20.2`**, the version the bodies are
  verified against.  0.8.9 was enough for the signatures and says
  nothing about the code behind them.
- New test suite `tests/sql_engine_edge_tests.nv`: 125 tests that drive
  the engine against a page store held in memory, so a statement can
  insert a row, read it back, and be checked on what it wrote.  182
  tests over five suites, all green.
- `tests/sqlengine_tests.nv` gains a one-table fixture: its `prepared`
  helper opened the empty schema, so the four tests that prepare
  through it could not reach the engine at all.  The fixture is
  `t(a INTEGER, b TEXT)` rooted at page 4, and it reaches the two
  tests that open their own engine as well, which otherwise stalled on
  the unknown-table refusal and passed for the wrong reason.  Filed
  and closed as
  `orbit/sql-engine-nv-sqlengine-tests-prepared-helper-uses-an-empty-schema`.
- **One workaround, in a test file, and it is not a behaviour this
  package chose.**  `prepared` panics through `give_up` instead of
  `todo("…" + x.message())`, because a panic argument read from an arm
  local leaks the value its match answers under 0.20.2 — which
  `novo test` runs as a failure.  The defect was reduced out of the
  package to a standalone program and filed as
  `memory-perceus/a-panic-argument-read-from-a-local-still-leaks-the-matchs-payload`;
  the message text is unchanged, and reverting the wrapper is the whole
  of the fix when the toolchain has one.
- `sqlplan_tests.nv` is untouched and its constant-folding expectation
  is implemented rather than argued with: `fold_constants` folds a
  constant comparison to `<truth value> = 1`, so `2 + 3 = 5` folds to
  the text `1 = 1`.  The filing that called that expectation impossible
  (`orbit/sql-engine-nv-sqlplan-tests-expect-a-folded-comparison-to-keep-its-operands`)
  is withdrawn.

### Fixed

- **Expression nesting and LIKE patterns are bounded.** The parser had no depth guard, so a statement of parentheses, `NOT` or unary operators nested a hundred thousand deep exhausted the stack; it now stops at 1000 levels with an `SeSyntax` error. `LIKE` and `GLOB` matched by recursive backtracking, which was exponential on `'%a%a%a%a%a%a%a%a%a%b'`; the matcher is now two cursors with no recursion, and a pattern past 50000 bytes answers `SeUnsupported`. The README states both limits.

## 0.0.7 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.6 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- btree-nv: `^0.0.3` to `^0.1.0`.

## 0.0.5 — 2026-09-16

- README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.4 — 2026-09-12

- **BREAKING — `cell.Cell` is `btcell.Cell`.**  btree-nv's value module was named `cell`, which is a standard library module name and no longer builds, so btree-nv 0.0.3 renamed it to `btcell`.  Nothing in this package's own surface changed: the type is the same type, and a consumer that names it replaces `use cell` with `use btcell`.
- Depends on `btree-nv = "^0.0.3"`.  0.0.2 does not build, so a resolution that lands on it is a build that fails.

## 0.0.3 — 2026-09-10

- **Toolchain floor is 0.8.9**: the bodies and signatures use what 0.8.9 added (`todo()`, a bound effect parameter, the four layers), and the manifest says so instead of letting an older toolchain fail on an undefined function.  No signature changed.

## 0.0.2 — 2026-09-09

- **Dependencies are registry ranges**, not paths: the interface release 0.0.1 shipped a manifest whose dependencies pointed at sibling directories that exist only in the monorepo, so a consumer resolved the closure and then could not load the dependency.  No signature changed.

## 0.0.1 — 2026-09-09

- First interface release: every public signature and effect row, every body a `todo()`.  **NOT IMPLEMENTED — interface only.**

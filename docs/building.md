# Building from source

## Layout

- `src/OneMath/` the library
- `tests/OneMath.Tests/` xUnit v3 tests; `tests/AotSmoke/` and `tests/WasmSmoke/` publish-and-run checks
- `tools/HashMatrix/` scenario runner; `tools/hash-matrix.sh` runs it across platforms ([hash-matrix.md](hash-matrix.md))
- `bench/Micro/` BenchmarkDotNet
- `docs/` normative notes

## Commands

```
dotnet build -c Release
dotnet test -c Release
dotnet build -c Checked     # Release optimisations plus the CHECKED define
```

Build output goes to `$ONEMATH_ARTIFACTS` (or `~/.cache/onemath-artifacts`), never into the tree.

A change must not alter any existing result: every line of the previous release's hash-matrix manifest has to appear unchanged ([determinism.md](determinism.md)).

# OneMath

[Website](https://recursiveai.org/onemath/) · [Docs](https://recursiveai.org/onemath/docs/) · [Cookbook](https://recursiveai.org/onemath/cookbook/)

**Deterministic math for .NET: vectors, matrices, quaternions, correctly
rounded functions and exact geometric predicates that give the same bits on
every OS, CPU, runtime, WebAssembly mode and thread count.** `Math.Sin` and
friends may differ in the last bit between platforms and runtimes, and the JIT
may fuse a multiply and an add on one machine and not on another; that is
enough to make a lockstep game, a replay or a simulation drift. OneMath uses
only IEEE-exact `+ - * /` and `sqrt` and implements everything else itself, so
a result depends on its inputs and nothing else. No dependencies beyond .NET;
NativeAOT and trimming compatible.

[![NuGet](https://img.shields.io/nuget/v/RecursiveAI.OneMath)](https://www.nuget.org/packages/RecursiveAI.OneMath)
[![CI](https://github.com/recursive-ai-oss/onemath-csharp/actions/workflows/ci.yml/badge.svg)](https://github.com/recursive-ai-oss/onemath-csharp/actions/workflows/ci.yml)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4)](#install)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

## Install

```sh
dotnet add package RecursiveAI.OneMath
```

Target framework `net10.0`, on Linux, macOS, Windows and browser WebAssembly.

## Quick start

```csharp
using RecursiveAI.OneMath;
using RecursiveAI.OneMath.Predicates;

double s = Math64.Sin(1e300);                                  // correctly rounded, same on every platform
int side = ExactPredicates.Orient2D(0, 0, 1, 0, 0.5, 1e-10);   // sign of the exact determinant: +1, -1 or 0
long raw = FixedBridge.FromDouble(1.5);                        // Q31.32 fixed point, exact within +-2^21
```

`s` is `-0.8178819121159085` on x64, arm64 and WebAssembly alike, `side` is
`1` (the point is just left of the line), and `raw` is `6442450944`.

## Why OneMath

- **The same bits everywhere.** Not dependent on the OS, the CPU or its
  features (SIMD or scalar, with or without FMA hardware), the runtime
  version, the JIT tier, NativeAOT or WebAssembly, or the thread count. The
  library never calls `Math.Sin` and never uses fused multiply-add; an analyzer
  enforces it at build time, and a [hash matrix](docs/hash-matrix.md) compares
  fixed scenarios across x64 JIT, scalar, no-AVX2, one thread and all cores,
  NativeAOT, browser-wasm (interpreted and AOT) and macOS arm64.
- **The same bits in every 1.x release.** No minor or patch release changes an
  existing result, even to make it more accurate, so a host can update within
  1.x without breaking replays, saved games or lockstep peers on another 1.x
  release ([the promise](docs/determinism.md)).
- **Correctly rounded functions.** `Math32` and `Math64` (sin, cos, tan,
  inverse trig, exp, log, pow, cbrt, hypot, hyperbolics) return the float or
  double nearest to the exact value; every one-argument float32 function is
  checked over all 2^32 inputs ([how it is checked](docs/functions.md)).
- **Exact geometric predicates.** `Orient2D`, `Orient3D`, `InCircle`,
  `InSphere` and segment classification return the sign of the exact
  determinant, so meshing and collision code never takes an inconsistent branch.
  Coordinates must be finite and either zero or of magnitude in
  [2^-140, 2^200]; out-of-range input may throw
  ([predicates](docs/predicates.md)).
- **A full geometry toolkit.** `Vector2/3/4`, `Matrix2x2/3x3/4x4`,
  `Quaternion`, `Affine3`, `RigidTransform` and `Bounds2/3` in float and
  double, with each operation's evaluation order written down
  ([evaluation order](docs/evaluation-order.md)); exact conversion to and from
  Q31.32 fixed point, for hosts that keep positions as 64-bit integers;
  inertia tensors and symmetric eigen decomposition for physics.

**The cost.** Correct rounding takes time: single-thread, against the
platform's `Math`, sin is about 2.8 times slower, cos 4.3, atan2 5.5, exp 12,
log 15 and pow 16 ([full table](docs/functions.md)).

**Coming from System.Numerics:** OneMath matrices use column vectors, the
opposite of System.Numerics, although the field names are the same. Convert
with `FromSystemNumerics` / `ToSystemNumerics` rather than copying fields
([matrix convention](docs/matrix-convention.md)).

## Where to go

- **Using it:** [matrix convention](docs/matrix-convention.md),
  [elementary functions](docs/functions.md),
  [exact predicates](docs/predicates.md) and their input range,
  [interval arithmetic](docs/intervals.md),
  [fixed-point bridge](docs/fixed-bridge.md),
  [physics math](docs/physics.md). The API reference is the XML documentation
  your IDE shows.
- **The guarantee:** [what determinism covers](docs/determinism.md),
  [evaluation order](docs/evaluation-order.md) (enough to reproduce the bits in
  another implementation), [the hash matrix](docs/hash-matrix.md).
- **What changed:** [CHANGELOG.md](CHANGELOG.md).
- **Building from source:** [docs/building.md](docs/building.md).

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE)
at your option.

Copyright (c) Recursive AI, LLC.

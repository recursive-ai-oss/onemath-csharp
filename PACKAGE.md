# RecursiveAI.OneMath

**Deterministic math for .NET: vectors, matrices, quaternions, correctly rounded functions and exact geometric predicates that give the same bits on every OS, CPU, runtime, WebAssembly mode and thread count.** `Math.Sin` and fused multiply-add can differ between machines and runtimes, which is enough to make a lockstep game, a replay or a simulation drift. OneMath uses only IEEE-exact `+ - * /` and `sqrt` and implements everything else itself, and no 1.x release changes an existing result. No dependencies beyond .NET; NativeAOT and trimming compatible.

```sh
dotnet add package RecursiveAI.OneMath
```

```csharp
using RecursiveAI.OneMath;
using RecursiveAI.OneMath.Predicates;

double s = Math64.Sin(1e300);                                  // correctly rounded, same on every platform
int side = ExactPredicates.Orient2D(0, 0, 1, 0, 0.5, 1e-10);   // sign of the exact determinant: +1, -1 or 0
long raw = FixedBridge.FromDouble(1.5);                        // Q31.32 fixed point, exact within +-2^21
```

- **Types:** `Vector2/3/4`, `Matrix2x2/3x3/4x4`, `Quaternion`, `Affine3`, `RigidTransform`, `Bounds2/3`, in float (`F`) and double (`D`).
- **Functions:** `Math32` and `Math64`, correctly rounded: the nearest float or double to the exact result.
- **Exact predicates:** `Orient2D`, `Orient3D`, `InCircle`, `InSphere` and segment classification. Coordinates must be finite and either zero or of magnitude in [2^-140, 2^200]; out-of-range input may throw `ArgumentOutOfRangeException`.

Matrices use **column vectors**, the opposite of System.Numerics, although the field names are the same: convert with `FromSystemNumerics` / `ToSystemNumerics` instead of copying fields ([matrix convention](https://github.com/recursive-ai-oss/onemath-csharp/blob/main/docs/matrix-convention.md)).

The [README](https://github.com/recursive-ai-oss/onemath-csharp#readme) has why to pick it, the cost against `Math`, and links to the guarantee and every topic. Licensed under MIT or Apache-2.0, at your option.

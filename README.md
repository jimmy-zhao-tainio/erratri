# Erratri

Erratri builds 3D shapes on the integer lattice ℤ³ and exports binary STL. Create solids from primitives or lofted sections, then combine them with union, intersection, and difference.

![Solar system built with Erratri](clean_system.png)

## Build and run

From the repository root, use the .NET 9 SDK.

```sh
dotnet build Erratri.sln -c Release
dotnet run --project Demo -c Release
```

The [solar system demo](Demo/Program.cs) writes `clean_system.stl` to the working directory.

## Example

Subtract one sphere from another and write the resulting mesh to STL.

```csharp
using Boolean;
using Geometry;
using World;

var a = new Sphere(radius: 200, subdivisions: 3, center: new Point(0, 0, 0));
var b = new Sphere(radius: 200, subdivisions: 3, center: new Point(150, 0, 0));

var world = new World.World();
world.Add(new DifferenceAB(a, b));
world.Save("difference.stl");
```

![Four boolean operations on two spheres](boolean_mesh.png)

## Geometry on ℤ³

Mesh vertices are integer triples. Construction steps such as rotations can use floating-point arithmetic and round the result back to the lattice. Shapes expose triangle meshes, and STL export can scale grid units to a physical unit such as millimetres.

The [boolean kernel](Boolean.Operation) splits faces at intersections, selects the surface patches for the operation, and assembles the result. After rounding to the lattice, it uses exact predicates to check the local Delaunay criterion and flip eligible coplanar edges.

[`IntegerConformingDelaunay.Run`](Boolean.Triangulation.Triangulator/IntegerConformingDelaunay.cs) triangulates coplanar integer points with constrained segments. It preserves input vertices and can split constraints at interior lattice points. An unrecoverable constraint fails the operation.

![Constrained triangulation of concentric orbit rings](constrained_triangulator_fast.png)

## More examples

- [Sphere booleans](Demo.Boolean.Mesh) shows union, intersection, and both differences on the same pair of spheres.
- [Cheese](Demo.Boolean.Mesh.Cheese) cuts intersecting tunnels and spherical cavities through a block.
- [Lofted shell](Demo.Loft.Shell) joins planar polygon sections into a hollow, twisted solid.
- [Pipe junction](Demo.Boolean.Mesh.PipeJunction) joins two hollow cylinders.
- [Curved keyboard column](Demo.Keyboard.Column) builds three MX switch mounts along a curve.

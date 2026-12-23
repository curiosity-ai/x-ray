---
label: Overview
icon: cube
order: 1
tags: [3d, cad, step, ifc, dxf, dgn, gltf, glb, stl, fbx, solidworks]
---

# X-Ray.3D

X-Ray.3D identifies 3D and CAD files, reads their metadata, and converts their geometry to binary glTF
(`.glb`), the format browsers load directly. Flat drawings convert to SVG. The package has no
dependencies outside the .NET base class library.

[!ref icon="brands-github" target="blank" text="curiosity-ai/x-ray-others"](https://github.com/curiosity-ai/x-ray-others)
[!ref icon="box-open" target="blank" text="X-Ray.3D on NuGet"](https://www.nuget.org/packages/X-Ray.3D/)

## Install

```sh
dotnet add package X-Ray.3D
```

The namespace is `XRay.ThreeD`.

## Quick start

```csharp
using XRay.ThreeD;

// Metadata only: no mesh is built.
ModelMetadata meta = ModelLoader.ReadMetadata("gearbox.step");
Console.WriteLine($"{meta.Format.Name} {meta.DocumentKind}, {meta.Application}");

// Convert to GLB.
Model3D model = ModelLoader.Load("gearbox.step");
File.WriteAllBytes("gearbox.glb", GlbWriter.ToArray(model));
```

A drawing, such as most DXF and DGN files, has `Model3D.Is2D` set and converts to SVG:

```csharp
byte[] svg = ModelLoader.ConvertToSvg(File.ReadAllBytes("site.dgn"), "site.dgn");
```

## Formats

| Kind | Files |
|---|---|
| Exchange formats | STEP, IGES, IFC, Parasolid, ACIS SAT and SAB |
| CAD programs | SolidWorks, Rhino, FreeCAD, Siemens NX, Solid Edge, Archicad library parts |
| Drawings | AutoCAD DXF, MicroStation DGN (V7 and V8), DWF and DWFx |
| Meshes and scenes | glTF, STL, OBJ, PLY, 3MF, FBX, COLLADA, USD, X3D and VRML, Blender |
| Other | G-code, OpenSCAD, Sweet Home 3D |

How much is read differs per format. The
[package README](https://github.com/curiosity-ai/x-ray-others/blob/main/XRay.3D/README.md) lists, for each one, the metadata, the
geometry and what is left out.

## Several files, one model

An assembly or an OBJ file can need other files. `LoadOptions.ResolveCompanion` is asked for them by name;
nothing is opened without it:

```csharp
var options = new LoadOptions { ResolveCompanion = name => store.TryRead(name) };
Model3D model = ModelLoader.Load(bytes, "bracket.sldasm", options);
```

## Limits and cancellation

- `LoadOptions` limits the input size, points and triangles, and sets how finely curved faces are divided.
- `LoadOptions.Cancellation` takes the token.
- What a file holds and the package does not decode is reported in the notes of its metadata.

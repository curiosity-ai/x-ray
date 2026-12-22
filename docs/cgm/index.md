---
label: Overview
icon: vector-square
order: 1
tags: [cgm, webcgm, svg, s1000d, ata, illustration, vector]
---

# X-Ray.Cgm

X-Ray.Cgm reads Computer Graphics Metafiles (`.cgm`, ISO/IEC 8632), the vector format of technical
illustrations in S1000D, ATA iSpec 2200 and WebCGM publications. It converts every picture to SVG
and reads the text, layers and hotspots. The package has no dependencies outside the .NET base class
library.

It was written from the standard, and is tested on files of the OASIS WebCGM test suite.

[!ref icon="brands-github" target="blank" text="curiosity-ai/x-ray-others"](https://github.com/curiosity-ai/x-ray-others)
[!ref icon="box-open" target="blank" text="X-Ray.Cgm on NuGet"](https://www.nuget.org/packages/X-Ray.Cgm/)

## Install

```sh
dotnet add package X-Ray.Cgm
```

The namespace is `XRay.Cgm`.

## Quick start

```csharp
using XRay.Cgm;

CgmDocument document = CgmDocument.Load(File.ReadAllBytes("pump.cgm"));

foreach (CgmPicture picture in document.Pictures)
{
    using var output = File.Create($"pump-{picture.Index + 1}.svg");
    picture.WriteSvg(output);

    Console.WriteLine(picture.GetText());
}
```

## What it reads

| Part of the format | Support |
|---|---|
| Encodings | Binary and clear text, either of them gzipped. The character encoding is recognised and refused. |
| Versions | 1 to 4, WebCGM 1.0 to 2.1 |
| Drawing | Lines, polygons, arcs, Bezier curves, NUBS and NURBS, closed figures, compound lines, clipping, segments |
| Fills | Solid, hatch, pattern, geometric pattern, interpolated |
| Colour | Indexed and direct; RGB, CMYK, CIELAB, CIELUV |
| Text | Restricted and appended text, alignment, text paths, ISO 8859 character sets, UTF-8, UTF-16 |
| Images | Cell arrays, and tiles uncompressed, run-length, T.4, T.6, JPEG and PNG |
| Structures | Layers, graphical objects, paragraphs, with their attributes and links |

## Pages in this section

:::: card-grid
::: card {variant="grid" icon="file-export" title="Converting to SVG" link="/cgm/svg"}
What the SVG looks like, the options, and what is not drawn.
:::
::: card {variant="grid" icon="list-tree" title="Content, limits and cancellation" link="/cgm/content-and-limits"}
Texts with their positions, structures and links, warnings, limits and cancellation.
:::
::::

## X-Ray.Cgm or X-Ray.Content?

[X-Ray.Content](/content/) reads a CGM file through this package and returns its text, layers and
metadata like those of any other document. Use X-Ray.Cgm directly for the SVG, or for the position of a text.

## License

MIT.

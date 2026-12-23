---
label: Overview
icon: diagram-project
order: 1
tags: [visio, vsd, vsdx, vdx, stencil, diagram, svg, pdf]
---

# X-Ray.Visio

X-Ray.Visio reads Microsoft Visio drawings, stencils and templates. It converts every page to SVG and
PDF and reads the text, shapes, shape data, links, comments and document properties. It is managed
code only; its one dependency is [X-Ray.Pdf](/pdf/).

[!ref icon="brands-github" target="blank" text="curiosity-ai/x-ray-others"](https://github.com/curiosity-ai/x-ray-others)
[!ref icon="box-open" target="blank" text="X-Ray.Visio on NuGet"](https://www.nuget.org/packages/X-Ray.Visio/)

## Install

```sh
dotnet add package X-Ray.Visio
```

The namespace is `XRay.Visio`.

## Quick start

```csharp
using XRay.Visio;

VisioDocument document = VisioDocument.Load(File.ReadAllBytes("plan.vsdx"));

using (var pdf = File.Create("plan.pdf"))
{
    document.WritePdf(pdf);
}

foreach (VisioPage page in document.Pages)
{
    using var svg = File.Create($"plan-{page.Index + 1}.svg");
    page.WriteSvg(svg);
}

Console.WriteLine(document.GetText());
```

`VisioPdfOptions` limits the number of pages: `MaxPages = 1` is enough for a thumbnail.

## Shapes and their data

```csharp
foreach (VisioShape shape in document.Pages[0].AllShapes())
{
    Console.WriteLine($"{shape.MasterName ?? shape.Name}: {shape.Text}");

    foreach (VisioShapeData field in shape.Data)
    {
        Console.WriteLine($"  {field.Label} = {field.Value}");
    }
}
```

## Formats

| Files | Format | Read |
|---|---|---|
| `.vsdx`, `.vsdm`, `.vstx`, `.vstm`, `.vssx`, `.vssm` | Visio 2013 and later | Everything on this page |
| `.vdx`, `.vsx`, `.vtx` | XML of Visio 2003 to 2010 | Everything on this page |
| `.vsd`, `.vss`, `.vst` | Binary, Visio 5 to 2010 | Drawing, text, pages, layers, connectors, pictures and document properties. No links, comments, shape data or shape names |

A stencil has no pages. Its shapes are in `VisioDocument.Masters`, and its PDF has one page for each.

## Limits

- A font that is not on the machine is replaced, with an entry in `VisioDocument.Warnings`, and lines can break elsewhere than in Visio.
- Line patterns, fill patterns and arrowheads that a stencil defines are drawn as built-in ones. Bevels, reflections, glow and 3-D rotation are not drawn.
- Files protected with a password or rights management are refused.
- `VisioLoadOptions` limits the unpacked size, shapes, cells, drawn items and pixels. Only `VisioFormatException` and
  `OperationCanceledException` leave the library, and nothing outside the file is read.

Every load and conversion takes a `CancellationToken` as its last parameter.

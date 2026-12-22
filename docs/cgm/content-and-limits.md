---
label: Content, limits and cancellation
icon: list-tree
order: 3
tags: [cgm, text, hotspots, layers, links, limits, cancellation]
---

# Content, limits and cancellation

## Text

`CgmPicture.GetText()` returns the text of a drawing, line by line. `Texts` has every text with its
place, in the coordinates of the metafile:

```csharp
using XRay.Cgm;

var picture = CgmDocument.Load(File.ReadAllBytes("pump.cgm")).Pictures[0];

foreach (CgmText text in picture.Texts)
{
    Console.WriteLine($"{text.Value} at {text.X}, {text.Y}, height {text.Height}, in {text.Structure?.Id}");
}
```

Text that was drawn as outlines is not text to the reader.

## Structures and links

Version 4 metafiles group what they draw into application structures: layers, graphical objects
(the hotspots of WebCGM), paragraphs.

```csharp
using XRay.Cgm;

var picture = CgmDocument.Load(File.ReadAllBytes("pump.cgm")).Pictures[0];

foreach (CgmStructure structure in picture.AllStructures())
{
    Console.WriteLine($"{structure.Type} {structure.Id}: {structure.Name}, {structure.ScreenTip}");

    foreach (CgmLink link in structure.Links)
    {
        Console.WriteLine($"  {link.Uri} {link.Title}");
    }
}
```

`Attributes` holds every attribute as written, and `structure["name"]` reads one of them.

## Damaged files

An element that cannot be read is skipped and listed in `CgmDocument.Warnings`; the rest of the
picture is still there. Data that is not a metafile at all raises `CgmFormatException`.
`CgmDocument.IsCgm` tells the two apart from the first bytes.

## Limits

```csharp
using XRay.Cgm;

var options = new CgmLoadOptions
{
    MaxDecompressedSize = 64L * 1024 * 1024,
    MaxItems = 500_000,
};

var document = CgmDocument.Load(File.ReadAllBytes("pump.cgm"), options);
```

| Limit | Default | What it bounds |
|---|---|---|
| `MaxDecompressedSize` | 512 MB | The size of a gzipped metafile once unpacked |
| `MaxItems` | 5 million | Items of a picture, and copies of segments when it is written |
| `MaxCells` | 100 million | Cells of cell arrays and tiles |
| `MaxWarnings` | 200 | Warnings kept |

## Cancellation

`Load`, `LoadAsync`, `ToSvg` and `WriteSvg` take a `CancellationToken` and raise
`OperationCanceledException`. See [Cancellation and streaming](/getting-started/cancellation-and-streaming).

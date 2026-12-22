---
label: Converting to SVG
icon: file-export
order: 2
tags: [cgm, svg, conversion, preview]
---

# Converting to SVG

A metafile holds one or more pictures, and each becomes one SVG document:

```csharp
using XRay.Cgm;

var document = CgmDocument.Load(File.ReadAllBytes("pump.cgm"));
CgmPicture picture = document.Pictures[0];

string svg = picture.ToSvg();                 // as a string

using var output = File.Create("pump.svg");
picture.WriteSvg(output);                     // or straight to a stream, as UTF-8
```

The result is SVG 1.1 without scripts, style sheets or external references. Coordinates are
converted to a view box whose longer side is 1000, with y pointing down. Images and tiles are
embedded as data URIs.

## Options

```csharp
var options = new CgmSvgOptions
{
    IncludeBackground = false,
    IncludeLinks = true,
};

string svg = picture.ToSvg(options);
```

| Option | Default | Effect |
|---|---|---|
| `ViewBoxSize` | 1000 | Length of the view box's longer side |
| `Decimals` | 2 | Digits after the decimal point |
| `IncludeBackground` | true | Draws the picture's background colour as a rectangle |
| `IncludePhysicalSize` | true | Writes `width` and `height` in millimetres when the metafile states a metric scale |
| `IncludeStructures` | true | Writes application structures as groups with their identifiers and tooltips |
| `IncludeLinks` | false | Writes links as `<a>`; only `http`, `https`, `mailto` and relative addresses |
| `ShowHidden` | false | Draws structures the metafile marks as not visible |
| `MinimumStrokeWidth` | 0.5 | Width below which lines are not drawn thinner, in units of the view box |

## Differences to expect

- **Fonts are not embedded.** The SVG names the metafile's font with common substitutes. Restricted text
  is fitted to the box the metafile gives it; the width of other text depends on the viewer's fonts.
- **Not drawn:** symbols of external symbol libraries, and generalized drawing primitives, which are private
  to the software that wrote the file. Each is listed in `CgmDocument.Warnings`.
- **Not read:** WebCGM companion files (`.xcf`) and scripts.
- **The picture is its whole extent.** Some old clip art declares a large extent and draws in one corner of it.

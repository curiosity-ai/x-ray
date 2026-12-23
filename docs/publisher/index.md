---
label: Overview
icon: newspaper
order: 1
tags: [publisher, pub, newsletter, brochure, svg, pdf]
---

# X-Ray.Publisher

X-Ray.Publisher reads Microsoft Publisher files (`.pub`). It converts every page to SVG and PDF and reads the text, pictures and
document properties. It is managed code only; its one dependency is [X-Ray.Pdf](/pdf/).

[!ref icon="brands-github" target="blank" text="curiosity-ai/x-ray-others"](https://github.com/curiosity-ai/x-ray-others)
[!ref icon="box-open" target="blank" text="X-Ray.Publisher on NuGet"](https://www.nuget.org/packages/X-Ray.Publisher/)

## Install

```sh
dotnet add package X-Ray.Publisher
```

The namespace is `XRay.Publisher`.

## Convert to PDF

```csharp
using XRay.Publisher;

PublisherDocument document = PublisherDocument.Load(File.ReadAllBytes("newsletter.pub"));

using var output = File.Create("newsletter.pdf");
document.WritePdf(output);                            // every page at its own size, with bookmarks
```

`PublisherPdfOptions` limits the number of pages (`MaxPages = 1` is enough for a thumbnail) and can leave out what comes from the
master pages.

## Convert to SVG

```csharp
foreach (PublisherPage page in document.Pages)
{
    using var svg = File.Create($"newsletter-{page.Index + 1}.svg");
    page.WriteSvg(svg);
}
```

## Read the content

```csharp
Console.WriteLine(document.Properties.Title);         // author, company, dates, custom properties too
Console.WriteLine(document.GetText());                // all pages, then the master pages; page.GetText() for one

foreach (PublisherPicture picture in document.Pictures)
{
    File.WriteAllBytes($"picture-{picture.Number}{picture.Extension}", picture.Data.ToArray());
}
```

The text is in reading order: from top to bottom, columns one after the other. A story that runs through several frames is given once,
whole, on the page where it starts; its text is there even when the frames are too small to show it. Table cells are separated by tabs.

## Formats

| Files | What is read |
|---|---|
| Publisher 2002 to 2021 | everything below |
| Publisher 98 and 2000 | text with fonts, sizes and colours, frames, shapes, pictures, pages, master pages, tables |
| Publisher 97 | the same with fewer kinds of shapes; a table may come as one block of text |

`PublisherDocument.IsPublisher` tells whether data is a publication.

## What is read

- **Text**: frames with columns, linked frames, insets, vertical alignment, wrapping around pictures and shapes, character and
  paragraph formats, styles, tabs, bullets, hyphenation of English text, page numbers, right-to-left text. The PDF embeds subsets of the fonts it
  uses, and its text can be searched and copied.
- **Tables**: merged cells, borders of each side, fills, cell insets.
- **Shapes**: the preset shapes with their adjustments, custom paths, lines with dashes and arrowheads, groups, rotation and
  flips, gradients, transparency.
- **Pictures**: PNG, JPEG, GIF, BMP and TIFF, with crop, brightness and contrast; EMF and WMF are drawn as vectors.
- **Pages**: page sizes, several master pages, the pages in their order. What lies beside the pages is left out.
- **Untrusted input**: damaged parts are skipped and listed in `PublisherDocument.Warnings`. Only `PublisherFormatException` and
  `OperationCanceledException` leave the library. `PublisherLoadOptions` limits the decompressed size, shapes, records, characters, drawn items
  and pixels. Nothing outside the file is read, and the SVG has no scripts.
- **Cancellation and streams**: loading and writing take a `CancellationToken` and a `Stream`.

## Limits

- Fonts are looked up on the machine (or in `FontDirectories`). A font that is absent is replaced, with a warning. Text that would no longer fit
  its frame is made smaller. The SVG names its fonts and does not embed them; the width of each piece of text is fixed.
- WordArt is drawn as straight text stretched over its frame, without curves and effects.
- Numbers of numbered lists, drop caps and 3-D effects are not drawn, and shadows have hard edges. Two-colour patterns are drawn in the colour between
  them, border art as plain lines. Patterns and gradients of Publisher 97 to 2000 are left out.
- Hyperlinks, form controls and embedded objects show as their text or picture. Macros are reported (`HasMacros`) and never read.
- Text is hyphenated in English only, and pairs of letters are not kerned, so lines can break elsewhere than in Publisher.

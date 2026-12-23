---
label: Overview
icon: file-pdf
order: 1
tags: [pdf, render, thumbnail, scan, ocr, forms, signature, redaction, merge]
---

# X-Ray.Pdf

X-Ray.Pdf is a PDF engine: it reads files, draws their pages, edits them and writes new ones. It is C#
throughout, with no native code. Its one dependency is Microsoft's `System.Security.Cryptography.Pkcs`, for
signatures and certificates.

It started as a copy of the MIT-licensed [Broadside](https://github.com/michaelstonis/Broadside) and has been changed
since, mostly to use less memory. The package's README names the commit it was copied at.

[!ref icon="brands-github" target="blank" text="curiosity-ai/x-ray-others"](https://github.com/curiosity-ai/x-ray-others)
[!ref icon="box-open" target="blank" text="X-Ray.Pdf on NuGet"](https://www.nuget.org/packages/X-Ray.Pdf/)

## Install

```sh
dotnet add package X-Ray.Pdf
```

The namespace is `XRay.Pdf`.

## Open a file

```csharp
using XRay.Pdf;
using XRay.Pdf.Fonts.Cmaps;
using XRay.Pdf.Fonts.Standard14;

var engine = new PdfEngine(new PdfOptions().UseStandard14Fonts().UsePredefinedCMaps());

using PdfDocument document = engine.Open("report.pdf");
string text = document.Pages[0].ExtractText().Text;
string markdown = document.ExtractMarkdown();
```

Use one engine for the whole process. The two calls add the fonts and character maps that a file may refer to without
carrying them.

To index documents of many formats, use [X-Ray.Content](/content/), which reads PDF as well.

## Draw a page

```csharp
using XRay.Pdf.Rendering;

using var rasterizer = new SoftwareRasterizer();
using Bitmap bitmap = rasterizer.Render(document.Pages[0], new RenderOptions().WithDpi(150));
using var png = File.Create("page1.png");
bitmap.SavePng(png);
```

A font that is not in the file is taken from the fonts of the machine. Chinese, Japanese and Korean text without its font
needs any installed font for that script.

## Make a scan searchable

```csharp
using XRay.Pdf.Graphics;
using XRay.Pdf.Text;

using PdfDocument scan = engine.Create();
scan.Pages.RemoveAt(0); // a new file has one empty page
PdfPage page = scan.Pages.Add(new PdfRectangle(0, 0, 595, 842));

using (PdfCanvas canvas = page.CreateCanvas())
    canvas.DrawImage(scan.CreateImageFromJpeg(File.ReadAllBytes("scan.jpg")), 0, 0, 595, 842);

// Positions are pixels of the scan, from its top left.
var line = new OcrLine([new OcrWord("Invoice", new PdfRectangle(200, 200, 600, 260)), new OcrWord("17", new PdfRectangle(640, 200, 760, 260))]);
page.AddTextLayer(new OcrPage(2480, 3508, [line]));
scan.Save("searchable.pdf");
```

The hidden text is found in every script, Arabic, Hebrew and emoji included. A whole line may be given as one word.

## Passwords

```csharp
using XRay.Pdf.Security;

try
{
    using PdfDocument locked = engine.Open("locked.pdf", new PdfPassword("secret"));
}
catch (PdfPasswordException error)
{
    Console.WriteLine(error.Failure); // Required or Incorrect
}
```

A password given for a file that needs none does not keep it closed.

## Limits and cancellation

- `PdfOptions.WithMaxImagePixels` and `WithMaxDecodedLength` limit what one image and one stream of a file may unpack to.
- The content of one page is limited to 128 MB. No real page comes near that.
- `RenderOptions.WithCancellation` and `ContentOptions.WithCancellation` stop drawing and reading a page. `SaveAsync` takes a token.
- Damaged files are repaired while reading. What was wrong is in `PdfDocument.Diagnostics`.

## Not done yet

- A comment that brings no picture of its own is not drawn. Form fields without one are drawn when the page's display list is
  created with `ContentOptions.WithTransientFieldAppearances(true)`.
- Hebrew and Arabic text extracts in the order it stands on the page, unless the file says otherwise.

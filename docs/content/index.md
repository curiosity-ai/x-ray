---
label: Overview
icon: file-export
order: 1
tags: [extraction, search, llm]
---

# X-Ray.Content

X-Ray.Content extracts the content of a document: its text, rendered as plain text, Markdown,
HTML, Djot or JSON, plus metadata, tables, images, URIs and per-page content. It reads 97 MIME
types across 128 file extensions with 48 extractors. It is meant for search indexes and LLM
pipelines, where what matters is what a document says rather than how it is laid out.

It is a native C# port of the Rust [`xberg`](https://github.com/xberg-io/xberg) extraction
engine, checked against xberg's output on a shared fixture corpus. Extraction is pure managed
code. The optional OCR pass is the one exception, and it is off by default.

[!ref icon="brands-github" target="blank" text="curiosity-ai/x-ray-content"](https://github.com/curiosity-ai/x-ray-content)
[!ref icon="box-open" target="blank" text="X-Ray.Content on NuGet"](https://www.nuget.org/packages/X-Ray.Content/)

## Install

```sh
dotnet add package X-Ray.Content
```

## Quick start

```csharp
using XRay.Content.Core;

var extractor = new Extractor();

var result = extractor.Extract(
    ExtractInput.FromUri("quarterly-report.pdf"),
    new ExtractionConfig { OutputFormat = OutputFormat.Markdown });

var doc = result.Results[0];

Console.WriteLine(doc.MimeType);      // application/pdf
Console.WriteLine(doc.Content);       // the rendered Markdown
Console.WriteLine(doc.Metadata.Title);
Console.WriteLine(doc.Tables.Count);
```

When the file is already in memory, pass the bytes and their MIME type:

```csharp
using XRay.Content.Core;

var input = ExtractInput.FromBytes(bytes, "application/vnd.openxmlformats-officedocument.wordprocessingml.document");
```

`Extract` does not throw for a bad document. A failure is reported in `result.Errors` with a
type and a code, and an unsupported MIME type comes back as an empty document with a
`ProcessingWarning`. `ExtractAsync` takes the same arguments. Both take a `CancellationToken` as an extra last argument; see [Cancellation](/content/cancellation).

## Output formats

`ExtractionConfig.OutputFormat` selects how `ExtractedDocument.Content` is rendered. The
extracted document model is the same for every format; only the rendering differs.

| Format | Value |
|---|---|
| Plain text (default) | `OutputFormat.Plain` |
| Markdown (GFM) | `OutputFormat.Markdown` |
| HTML | `OutputFormat.Html` |
| Djot | `OutputFormat.Djot` |
| JSON section tree | `OutputFormat.Json` |
| Structured element list | `OutputFormat.Structured` |
| DocTags | `OutputFormat.DocTags` |

The speaker notes of a presentation follow their slide. Each format keeps them apart from the text on
the slide:

| Format | How notes are written |
|---|---|
| Plain text | as paragraphs |
| Markdown | in a comment that starts with `<!-- Speaker notes:` |
| HTML | in `<aside class="notes">` |
| Djot | in a `::: notes` block |

`PageContent.SpeakerNotes` holds the notes of each slide by themselves.

Related options:

- `ExtractedDocument.PlainContent` holds the plain-text rendering alongside `Content`, at no
  extra cost, for callers that index text and display markup.
- `IncludeDocumentStructure = true` adds the heading tree in `ExtractedDocument.Document`.
- `RenderPagesInOutputFormat = true` renders each entry of `ExtractedDocument.Pages` in the
  chosen output format too, so you can keep the Markdown and know which page each part is on.
- `PageTexts` gives a Word document the pages it does not state itself (see
  [Pages of a Word document](#pages-of-a-word-document)).
- `ResultFormat.ElementBased` returns the flat element stream instead of one rendered string.

## Pages of a Word document

A Word, RTF or OpenDocument text file does not say where its pages end: that is decided when it is laid out.
X-Ray.Office does the layout, and `ExtractionConfig.PageTexts` takes the text of its pages, so that the Markdown
comes page by page under the same page numbers as the PDF or the thumbnails.

```csharp
using var document = OfficeDocument.Open("report.docx");
var pages = (WordProcessingPages)((IPaginatedDocument)document).Layout();

var result = new Extractor(Registry.RegisterDefaults()).Extract(
    ExtractInput.FromUri("report.docx"),
    new ExtractionConfig
    {
        OutputFormat              = OutputFormat.Markdown,
        RenderPagesInOutputFormat = true,
        PageTexts                 = pages.PageTexts,
    });

foreach (var page in result.Results[0].Pages!)
    Console.WriteLine($"--- {page.PageNumber}\n{page.FormattedContent}");
```

- A paragraph, list item or table row that crosses a page is cut where the page ends. `Content` keeps it whole.
- A table that continues on another page has its header row repeated there.
- A footnote is on the page that cites it.
- The texts are only used to find the page ends. When they have little in common with the document, the pages are
  a guess and a processing warning with the source `page_texts` says so.

## Formats it reads

- **Office**: Word, Excel, PowerPoint (OOXML and legacy binary), OpenDocument, RTF,
  WordPerfect, HWP/HWPX, iWork
- **PDF**: text, geometry, tables, form fields, annotations, embedded files, bookmarks, page labels, XMP, and encrypted documents opened with a password (see [PDF](/content/pdf))
- **Markup and web**: HTML, XML, Markdown, MDX, Djot, AsciiDoc, reStructuredText, Org, Typst,
  LaTeX, DocBook, JATS, OPML, and [saved web pages](/content/web-pages-and-projects) (MHTML, Safari web archives)
- **Email**: EML, MSG, PST
- **Plans**: [Microsoft Project](/content/web-pages-and-projects) (MPP, MPT, MPX, Project XML)
- **Books**: EPUB, FictionBook
- **Data**: CSV/TSV, DBF, JSON/JSONL, YAML, TOML, Jupyter notebooks
- **Academic**: BibTeX and citation formats
- **Subtitles**: WebVTT
- **Images**: metadata and EXIF (pixels are read only by the OCR pass)
- **Photoshop**: PSD/PSB layer structure and type-layer text, through [X-Ray.Psd](/psd/); see [Photoshop documents](/content/photoshop)
- **Archives**: ZIP, TAR, 7z, GZip, extracted recursively as child documents
- **Source code**: identified by extension or shebang

## Optional OCR

Off by default. Enabling it is the only way the package loads native code:

```csharp
using XRay.Content.Core;

var config = new ExtractionConfig
{
    Ocr = new OcrOptions { Mode = OcrMode.ScanOnly },   // or OcrMode.AllImages
};
```

| Mode | What it recognises |
|---|---|
| `Disabled` (default) | Nothing. No model is loaded and no native library is touched. |
| `ScanOnly` | PDF pages the scan detector flags; their text is appended to the page. |
| `AllImages` | Every embedded image above a size threshold, with its text inserted after the image, plus the `ScanOnly` behaviour. |

OCR only adds text; native text is never replaced. It is never fatal: a missing model, an
undecodable image or a recognition that exceeds `PerImageTimeout` becomes a
`ProcessingWarning`. Recognised tables come back as tables in `ExtractedDocument.Tables`.

`OcrOptions.Engine` picks the recognizer:

| Engine | What it is |
|---|---|
| `NanoOcr` (default) | [NanoOCR](https://github.com/curiosity-ai/nano-ocr), a C# port of Myna OCR: layout, tables, formulas and 26 scripts, about one to three seconds a page on a CPU. Its models come from the `NanoOCR.Models` package (add it to your application at the same version as `NanoOCR`) or from `OcrOptions.NanoOcrModelDirectory`. |
| `PaddleOcrVL` | [PaddleOCR-VL](https://github.com/curiosity-ai/PaddleOCR/), a 0.9B vision-language model that reads handwriting and complex tables better, at tens of seconds to minutes a page. It needs its 2 GB checkpoint at `OcrOptions.ModelDirectory` or in PaddleOCR's cache. |
| `NanoOcrWithPaddleOcrVL` | NanoOCR reads and classifies every image and sends handwriting, photographed documents and images whose tables it likely read wrong to PaddleOCR-VL. NanoOCR's reading stands when PaddleOCR-VL is not installed, fails or reads nothing. |

The engines bring SkiaSharp, and PDFium for rasterising scanned pages. Nothing is downloaded
during extraction: the models come from a package you reference or a folder you point to.
Without them, OCR adds a warning and the document is returned without it.

## More in this section

:::: card-grid
::: card {variant="grid" icon="file-pdf" title="PDF options" link="/content/pdf"}
Passwords and encryption, annotations, embedded files, form fields, outline, and the error types.
:::
::: card {variant="grid" icon="hourglass-end" title="Cancellation" link="/content/cancellation"}
The token overloads, the ambient token contract, and what cannot be interrupted.
:::
::: card {variant="grid" icon="file-psd" title="Photoshop documents" link="/content/photoshop"}
How a PSD or PSB becomes headings, text and metadata.
:::
::: card {variant="grid" icon="globe" title="Saved web pages and Project" link="/content/web-pages-and-projects"}
MHTML and Safari web archives as text and as a safe preview, and Microsoft Project plans.
:::
::::

## Differences from xberg

The port aims for output identical to xberg's, with documented exceptions. These change
results:

- The optional OCR pass above uses a different engine from xberg's.
- Numeric Excel cells are rendered through their number format (`3.2%`, `$31,200`) rather than as
  the raw value, controlled by `XRayOptions.ExcelNumberFormats`.
- The speaker notes of `.pptx` files are part of the text.
- A file over one of the [limits](/content/limits) that keep what was read is extracted up to it, where xberg
  fails.

The port also adds features xberg does not have. Photoshop files are read by an extractor of
their own, since xberg has none. The PDF reader gained annotations, embedded files and password
handling, and extraction can be cancelled. None of these change the output for documents that do
not use them. Audio and video transcription, embeddings, chunking, keyword extraction and the
server modes of xberg are out of scope.

The repository's
[CLAUDE.md](https://github.com/curiosity-ai/x-ray-content/blob/main/CLAUDE.md) describes the
architecture, scope and every deviation in detail.

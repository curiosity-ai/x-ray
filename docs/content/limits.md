---
label: Limits
icon: shield-check
order: 4
tags: [limits, security, tables, archives, warnings]
---

# Limits

`SecurityLimits` bounds what one file may cost. Most limits keep what was read up to them: the
extraction succeeds, and a `ProcessingWarning` names the limit, once per document.

```csharp
using XRay.Content.Core;

var config = new ExtractionConfig
{
    SecurityLimits = new SecurityLimits { MaxTableCells = 5_000_000 },
};

var result = new Extractor().Extract(ExtractInput.FromUri("large.xlsx"), config);

foreach (var document in result.Results)
    foreach (var warning in document.ProcessingWarnings)
        Console.WriteLine($"{warning.Source}: {warning.Message}");
```

## Limits that keep what was read

| Limit | Default | Past it |
|---|---|---|
| `MaxTableCells` | 1,000,000 filled cells | the rest of the cells are left out |
| `MaxContentSize` | 100 MiB of text | the rest of the text is left out |
| `MaxIterations` | 10,000,000 processing steps | reading stops |
| `MaxArchiveSize` | 2 GiB unpacked | entries that do not fit are left out; a gzip keeps its start |
| `MaxFilesInArchive` | 100,000 entries | the rest are left out |
| `MaxCompressionRatio` | 100:1, for entries of 32 MiB or more | the entry is skipped |
| `MaxHtmlElements` | 1,000,000 HTML tags | the rest of the page is left out; the HTML body of an e-mail is read as text |

- `MaxContentSize` is not counted for plain text, DOCX, EPUB and e-mail.
- Cells are kept in reading order. The warning names the sheets or tables that were cut short or
  left out, and sheet names and counts still describe the whole workbook.
- The archive limits count the bytes really unpacked, nested archives included. A document inside an
  archive has warnings of its own, in `Children[i].Result`.
- Office, OpenDocument, EPUB, HWPX and iWork files are ZIP files inside, so the archive limits hold
  for them too. A part of one may compress to 500:1, or to anything below 256 MiB. A picture, a chart or
  a slide over a limit is skipped with a warning. When the main part is over it, the file fails with
  a `security` error, because nothing can be read without that part.

## Limits that refuse the document

`MaxPages` (none by default), the nesting limits and `MaxEntityLength` fail the document instead.

## Fixed limits

Some limits cannot be changed. Among them are 10,000 bookmarks, 1,000,000 instructions in the content of a
PDF page, archives and attachments nested three deep, 500 MiB of text from the files of one archive,
and 100,000 listed links. They add a warning in the same way.

## Time limits

Extraction also limits the time it spends on a PDF and on each image it recognizes. See
[Cancellation](cancellation.md) for how to turn those off.

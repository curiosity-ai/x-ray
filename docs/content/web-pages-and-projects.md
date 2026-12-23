---
label: Saved pages and Project
icon: globe
order: 5
tags: [mhtml, webarchive, project, mpp]
---

# Saved web pages and Microsoft Project

The Rust engine that X-Ray.Content is ported from reads neither of these; both are additions.

## Saved web pages

A page saved in one file: MHTML (`.mht`, `.mhtml`) and Safari's `.webarchive`. The extractor gives what the same page gives as
HTML, with links and pictures at their full addresses. Framed pages follow the main one. `Metadata` has the title, and in
`Additional` the address (`page_url`) and the time (`saved_at`) when the file states them.

MHTML is built like an e-mail. A file is taken for a page by its headers, an `.eml` always stays an e-mail, and a letter that was
named `.mht` is read as one.

`WebArchive` writes the page as one HTML document, for a preview:

```csharp
using XRay.Content.Core;

using var file = File.OpenRead("article.mhtml");
WebArchive page = WebArchive.Open(file, cancellationToken);

Console.WriteLine($"{page.Title}, saved from {page.Address}");
using var preview = File.Create("article.html");
page.WriteHtml(preview, cancellationToken: cancellationToken);
```

Style sheets, pictures, fonts and frames are in the document. Scripts, event handlers, forms' targets and every address that would
be fetched are gone, and a content security policy in it forbids them again. The page still comes from a stranger, so show it in an
`iframe` with the `sandbox` attribute. What a page loads only when its scripts run is not in the file and not in the preview.

## Microsoft Project

Plans of all versions since Project 98 (`.mpp`, `.mpt`), the exchange format `.mpx` and Project XML. The content is:

- the title, start, finish, manager, company and author;
- one table of the tasks in outline order: name with its level, dates, duration, progress, predecessors and resources;
- the notes of the tasks, and a table of the resources.

Calendars, costs and custom fields are not read. A plan with a password is an error item `password_required`.

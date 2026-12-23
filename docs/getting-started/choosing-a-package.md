---
label: Choose a package
icon: list-check
order: 3
---

# Choose a package

## By task

| You want to | Use |
|---|---|
| Index documents for search, or feed them to an LLM, as text or Markdown | [X-Ray.Content](/content/) |
| Get tables, metadata, images and a heading tree out of a document | [X-Ray.Content](/content/) |
| Turn a Word, Excel or PowerPoint document into a PDF or page images | [X-Ray.Office](/office/) |
| Show a thumbnail or preview of an office document | [X-Ray.Office](/office/) |
| Draw PDF pages, edit, sign or redact a PDF, or make a scan searchable | [X-Ray.Pdf](/pdf/) |
| Composite a Photoshop file, export its layers, or read its type layers | [X-Ray.Psd](/psd/) |
| Read, create or edit an Outlook message, or convert MSG to EML | [X-Ray.Email](/email/) |
| Convert a technical illustration (CGM) to SVG, or read its text and hotspots | [X-Ray.Cgm](/cgm/) |
| Convert a Visio drawing to PDF or SVG, or read its shapes and data | [X-Ray.Visio](/visio/) |
| Convert a Publisher file to PDF or SVG, or read its text | [X-Ray.Publisher](/publisher/) |
| Show a CAD drawing or 3D model in a browser, or read its metadata | [X-Ray.3D](/3d/) |
| Unpack a Cabinet file or a OneNote package | [X-Ray.Cab](/cab/) |
| Convert PostScript, EPS or XPS to PDF or images | [X-Ray.PS](/ps/) |
| Read OneNote pages or export them to PDF or HTML | [X-Ray.OneNote](/onenote/) |
| Plug X-Ray.Content into code written against `DocumentExtractionClient` | [X-Ray.DocumentExtraction](/documentextraction/) |
| Read an invitation: organizer, attendees, recurrence, attachments; or write an `.ics` file | [X-Ray.Ics](/ics/) |
| List the messages of a PST, OST or mbox, and take each out as a file | [X-Ray.Email](/email/archives) |
| Convert a message to an HTML preview, or save its attachments as files | [X-Ray.Email](/email/) |
| Read text from scanned pages or from images inside documents | [X-Ray.Content](/content/) with OCR enabled |

## By file type

Several formats are read by more than one package, at different depths:

| Files | X-Ray.Content | Format package |
|---|---|---|
| docx, xlsx, pptx, doc, xls, ppt, odt, ods, odp, rtf | Text, Markdown, tables, metadata | [X-Ray.Office](/office/): layout and rendering |
| odg, otg, fodg | Only fodg, as plain XML | [X-Ray.Office](/office/): layout and rendering |
| PDF | Text, geometry, tables, form fields, bookmarks | [X-Ray.Pdf](/pdf/): page images, editing, signatures, writing |
| eml, msg | Body, headers and attachment list | [X-Ray.Email](/email/): the full MAPI model, HTML preview, attachments as files, writing |
| psd, psb | Layer tree as headings, type-layer text, metadata (read through X-Ray.Psd) | [X-Ray.Psd](/psd/): compositing, pixels, the full layer model |
| ics (iCalendar, vCalendar 1.0) | Not read | [X-Ray.Ics](/ics/): events, recurrence, attendees, writing |
| cgm | Text, layers and hotspots, metadata (read through X-Ray.Cgm) | [X-Ray.Cgm](/cgm/): conversion to SVG, positions of texts, structures and links |
| vsd, vsdx, vdx, stencils and templates | Not read | [X-Ray.Visio](/visio/) |
| pub | Not read | [X-Ray.Publisher](/publisher/) |
| step, ifc, dxf, dgn, gltf, stl, fbx, sldprt and other 3D and CAD files | Not read | [X-Ray.3D](/3d/) |
| cab, onepkg | Not read | [X-Ray.Cab](/cab/) |
| ps, eps, xps | Not read | [X-Ray.PS](/ps/) |
| one, onetoc2 | Not read | [X-Ray.OneNote](/onenote/) |
| html, markdown, epub, csv, json, xml, archives and 70+ more | Read | (none) |

The rule of thumb: X-Ray.Content when you want what a document **says**, the format package
when you want what it **is** (its object model) or what it **looks like** (rendering).

A format that more than one package reads is read independently by each, so the choice is about
what you need out of it. For protection against hostile or runaway input, see
[Cancellation and streaming](/getting-started/cancellation-and-streaming).

## Combining packages

Apart from X-Ray.Content, which reads PSD files through X-Ray.Psd, the packages do not depend on
each other, so combining them is a matter of referencing both.
A common pairing is X-Ray.Content for the text of a document and X-Ray.Office for a rendered
preview of the same file. Each reads the file independently.

---
label: Overview
icon: box
order: 1
tags: [cab, cabinet, onepkg, mszip, lzx, archive]
---

# X-Ray.Cab

X-Ray.Cab reads Microsoft Cabinet files (`.cab`) and the packages OneNote saves notebooks in
(`.onepkg`). It lists the files and unpacks them as streams. The package has no dependencies outside
the .NET base class library.

[!ref icon="brands-github" target="blank" text="curiosity-ai/x-ray-others"](https://github.com/curiosity-ai/x-ray-others)
[!ref icon="box-open" target="blank" text="X-Ray.Cab on NuGet"](https://www.nuget.org/packages/X-Ray.Cab/)

## Install

```sh
dotnet add package X-Ray.Cab
```

The namespace is `XRay.Cab`.

## Quick start

```csharp
using XRay.Cab;

using CabArchive cab = CabArchive.Open("notebook.onepkg");

foreach (CabEntry entry in cab.Entries)
{
    using Stream file = entry.Open(cancellationToken);
    Console.WriteLine($"{entry.Name}  {entry.Length}  {entry.LastWriteTime}");
}
```

`CabArchive.Open` takes a path, a byte array, or a stream that can seek. `CabArchive.IsCab` checks the signature.

Read the files in the order of `Entries`: a folder of a cabinet is one compressed stream, and another
order unpacks it again from its start.

## What it reads

| | |
|---|---|
| Stored, MSZIP, LZX | Read |
| Quantum | Listed, not opened |
| Files spread over several cabinets | Listed (`IsSpanned`), not opened |

## Limits

- `CabEntry.Name` comes from the file and can hold `..` or a drive. Check it before writing to that path.
- A few kilobytes can unpack to gigabytes. Limit what you accept by `Length` and while reading.
- `CabFormatException` is thrown for data that is not a cabinet or is damaged. Checksums are verified.

---
label: Mail archives
icon: folder-open
order: 5
---

# Outlook data files and mailboxes

`PstArchive` opens an Outlook data file (`.pst`, `.ost`) and `MboxArchive` a mailbox (mbox) as an archive: a list of
messages with a path each, every one of which can be opened as a `.msg` or `.eml` file. Outlook is not needed.

```csharp
using XRay.Email.Archives;

using var archive = PstArchive.Open("mail.pst");
foreach (var entry in archive.GetEntries(cancellationToken))
{
    Console.WriteLine($"{entry.Path}  {entry.Date:u}");     // Inbox/Projects/Quarterly report [200044].msg
}

// Later, in another process: the path says where the message is, so nothing else is read
await using var message = archive.GetEntry("Inbox/Projects/Quarterly report [200044].msg", cancellationToken)!.Open(cancellationToken);
```

`MboxArchive` is used in the same way. Both need a stream that can seek and read it a block at a time; a store of any size
takes a few megabytes of memory. `PstArchive.IsPst` and `MboxArchive.IsMbox` tell from the first bytes whether a file is one.

- **Paths** are the names of the folders and the subject, made safe for file systems and cut to 100 characters, with the id of the
  message (stores) or its place in the file (mailboxes) in brackets. They are unique, and stay the same as long as the
  message does; in a mailbox also as long as nothing before it is removed.
- **Bytes** of an entry are the same each time it is opened, in every process and culture. A new version of the package may
  write them differently.
- **Stores**: PST and OST files of all versions of Outlook (ANSI, Unicode, and the 4K pages with compressed blocks of Outlook 2013 and
  later), with all three encodings. A password is only a check that Outlook does, so the file is read without it. Included are
  all folders of the user with deleted items, and all kinds of items: mail, contacts, appointments, tasks, notes. Left out are
  search folders, hidden folders (`IncludeHiddenFolders` adds them) and hidden items such as views.
- **Each item is an Outlook message file** (`.msg`), with every property, named property, recipient, attachment and embedded message as
  stored. `PstArchiveOptions.Format = PstMessageFormat.Eml` gives mail as `.eml` instead, which more programs open but which has
  no place for categories, flags, meeting data and the like; other items stay `.msg`.
- **`Length`** is null for the items of a store, because it takes reading the item to know it. `GetLength()` does that, and so does the `Length` of
  the stream. `PstEntry.StoredSize` is Outlook's own figure.
- **Mailboxes**: a message starts at `From sender date` after an empty line and before a header, with LF or CRLF, and the exceptions that
  programs are known to make. A Content-Length is used only when it leads to another message or the end of the file. Entries are `.eml`
  files with the bytes as they are stored. Lines quoted as `>From ` stay so, because nothing in the file says whether the program
  that wrote it quotes; if you know, set `MboxArchiveOptions.Variant`.
- **Damage** does not stop the listing. What cannot be read is skipped or, where only a checksum is wrong, read as it is, and
  `PstArchive.Issues` says what it was. A file that is not a store or mailbox, and an entry that cannot be opened, raise
  `MailArchiveException`.

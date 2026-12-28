# @oberon/xml

XML 1.0 with namespaces, by [w3.org](https://www.w3.org/TR/xml/): read a document into one plain value and ask it by path, walk
through it, build a new one, and write it. For Oberon-07z.

**A DOCTYPE is skipped, and one with declarations in brackets is refused.** So property lists, XHTML and SVG files are read. An
entity that only a DTD defines, such as `&nbsp;`, is an error that says so. Nothing in a document can open a file or the network,
and no entity can make it grow. More under [Safety](#safety). HTML is not XML, and most web pages are refused.

```oberon
MODULE Main;
IMPORT XML, C := IO.Console;

CONST Feed = """
  <rss><channel>
    <item id="1"><title>Frogs &amp; Fish</title></item>
    <item id="2"><title>The pond</title></item>
  </channel></rss>
  """;

PROCEDURE main(): INTEGER;
VAR doc, item: XML.Node; err: XML.Error; i, ignored: INTEGER;
BEGIN
  IF XML.Parse(Feed, doc, err) # XML.Ok THEN              (* or LoadFile("feed.xml", doc, err) *)
    ignored := C.PrintLine(XML.Explain(err))
  END;
  i := 0;
  WHILE XML.NextElement(doc, "rss/channel/item", i, item) DO
    ignored := C.PrintLine(XML.AttributeOr(item, "id", "?") + ": " + XML.TextOr(item, "title", "untitled"))
  END
RETURN err.code END main;
END Main.
```

Run it as shown below and it prints:

```text
1: Frogs & Fish
2: The pond
```

## Getting started

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept
it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/xml 1.0.0
gritpack add @oberon/stdlib 1.0.0
```

Then put the program above in `src/main.ob` and run it with `oberon run`. You need Oberon 1.2.0 or later.

## Reading

`LoadFile` reads a file, `ParseBytes` the bytes of a message, and `Parse` a `STRING`. `doc` changes only on `Ok`, so it is safe to
load a file again into the same variable. A `Node` is a document or anything in it. It is a plain value: keep it, copy it, and never
close it. It keeps its whole document in memory.

| Call | Gives |
|---|---|
| `TextOr`, `GetText` | All text inside the first element at a path |
| `AttributeOr`, `GetAttribute` | The value of an attribute of an element |
| `Find` | The first element at a path |
| `NextElement` | Every element at a path, one after the other |
| `NextInside` | Every element with a name, at any depth |
| `Next` | Everything directly inside: elements, texts, comments and instructions |
| `NextAttribute` | Every attribute of an element |
| `Name`, `LocalName`, `Namespace`, `Text`, `Kind`, `Line`, `Column`, `Parent` | What a `Node` is, and where |

`GetText`, `GetAttribute` and `Find` give a status, and change their variable only on `Ok`. `TextOr` and `AttributeOr` give your
default if there is nothing. The path or name comes first and then the default. An element that is there and empty gives an
empty text, not the default.

A path is one name, or several with `/` between them. That of a document starts with its outermost element: `rss/channel/item`. An
attribute has no path: find its element, and use `GetAttribute`.

| Name | Finds |
|---|---|
| `title`, `media:title` | The name as it is written in the file, whatever its namespace |
| `{http://www.w3.org/2005/Atom}title` | This name in this namespace, whatever its prefix |
| `{}title` | This name without a namespace |
| `{*}title` | This name in any namespace |
| `*`, `{http://www.w3.org/2005/Atom}*` | Every element, or every one in a namespace |

Do you not care about namespaces? Then write what you see in the file. **If the file comes from others, use the braces**, because
the same feed may arrive with another prefix.

White space between elements is text too, and is kept. Text beside a CDATA section or a reference is one text with it.

**A path that is not written correctly stops the program** in `TextOr`, `AttributeOr`, `NextElement` and `NextInside`, because it is
a mistake in the program and would look like missing data. Write `order/line`, not `/order/line` or `order/./line`, and for an
attribute find its element, not `order/@id`. For a path from outside the program take `Find`, `GetText` or `GetAttribute`, which
give `InvalidName`. The message names a line of `src/XML/Access.ob`, and that line shows the right form.

## Errors

`Explain(err)` is one sentence for a message or a log:

```text
feed.xml, line 2, column 12: expected </line> for the element at line 2, column 3
call 4, in order/note: this element is not ended
```

**It never repeats a text or a value, since that could be a secret.** It can name elements, prefixes and the file. `Error` has the
same as fields: `code`, `name`, `line`, `column`, `offset`, `firstLine`, `firstColumn`, `call` and `path`.

| Status | Meaning |
|---|---|
| `Ok` | Done. |
| `Missing` | There is no such element, attribute or prefix. |
| `InvalidName` | A name or a path is not written correctly. |
| `Syntax` | It is not XML. |
| `Truncated` | The document ends too early. |
| `InvalidCharacter` | A character that XML does not allow, also as `&#0;`. |
| `InvalidText` | The bytes are not in the encoding of the document. |
| `Duplicate` | An element has the same attribute twice, by its name or by its namespace. |
| `UnknownEntity` | An entity other than the five of XML, such as `&nbsp;`. |
| `InvalidNamespace` | It is XML, but against the rules for namespaces, for example with a prefix that is not declared. |
| `Doctype` | A DOCTYPE with declarations in brackets, or any one if the limits refuse them. |
| `Unsupported` | Another encoding, or a declared one that is not that of the document. |
| `TooLarge` | Over one of the limits. |
| `InvalidRange` | The limits themselves are out of range. |
| `InvalidState` | The calls of a Builder do not fit together, or nothing was read into the Node. |
| `InvalidValue` | A comment or an instruction cannot hold this text. |
| `NoSpace` | There is not enough memory for the nodes. Without memory for a text the program stops, as with every `STRING`. |
| `FileMissing` | There is no such file. |
| `CannotRead` | The file cannot be read. `Explain` says why. |

## Safety

- **Nothing is opened, and reading never makes a document grow.** Only `&lt;`, `&gt;`, `&amp;`, `&apos;`, `&quot;` and
  references by number are expanded. The address in a DOCTYPE is not looked at. With `limits.doctype := FALSE` every DOCTYPE is
  refused.
- **Twice the input takes twice the time**, for names, prefixes and attributes of any kind.
- **Copying parts of a document can make it grow.** `Format` of an element and `AddNode` write the namespaces that the element
  needs, once for each part. The worst part we found has 113 bytes and becomes 127 times as long, so a hostile document of 1 MB
  could give 127 MB. Set `XML.Limit(b, bytes)` for the Builder before you add parts of a stranger's document, and declare common
  prefixes once around them. With a higher `limits.namespace` a part can grow more. A document written as a whole does not grow
  by this.
- The limits protect a program that reads documents from strangers:

| Limit | Default | Highest | What it counts |
|---|---|---|---|
| `bytes` | 16 MiB | 1 GiB | The input |
| `nodes` | 1,000,000 | None | Elements, attributes, texts, comments and instructions |
| `depth` | 256 | 1,000 | Elements inside each other |
| `attributes` | 256 | 1,024 | Attributes of one element, with `xmlns` |
| `namespace` | 256 | None | Bytes of one namespace, as `Format` writes it |

A node takes 40 bytes of memory beside its text. A name can have 1,024 bytes, and the names of all open elements
together 32,768. `ParseWithin`, `ParseBytesWithin` and `LoadFileWithin` take your own limits. Call `Defaults` first and then change
a field. [LIMITS.md](LIMITS.md) gives the reason for every number.

## Building

A `Builder` takes the document call by call: `Begin` and `End` stand around an element, its attributes come directly after `Begin`,
and `PutText` is an element that has only a text.

```oberon
MODULE Main;
IMPORT XML, C := IO.Console;

PROCEDURE main(): INTEGER;
VAR b: XML.Builder; err: XML.Error; text: STRING; status, ignored: INTEGER;
BEGIN
  XML.Begin(b, "order");
    XML.PutAttribute(b, "id", "1207");                  (* the name comes first, and then the value *)
    XML.PutText(b, "customer", "Ada & Sons");
    XML.Begin(b, "note"); XML.AddText(b, "Leave it "); XML.PutText(b, "b", "outside"); XML.End(b);
  XML.End(b);
  status := XML.Finish(b, text, err);
  IF status = XML.Ok THEN ignored := C.PrintLine(text) ELSE ignored := C.PrintLine(XML.Explain(err)) END
RETURN status END main;
END Main.
```

```text
<order id="1207"><customer>Ada &amp; Sons</customer><note>Leave it <b>outside</b></note></order>
```

**In `PutText` and `PutAttribute` the name comes first and then the text, as in the file.** Exchanged, the call compiles and writes
`<Ada>name</Ada>`.

The calls give no status. The Builder keeps the first mistake and ignores what follows, and `Finish` names it with the number of the
call, counted from 1. A text or a value can hold everything that XML allows, and a reader gets exactly it back, with quotes, line
ends and tabs. A character that XML does not allow, such as a zero byte, is an error and is never dropped. `Finish` reads the whole
document once more before it gives it to you.

Declare a prefix like any attribute: `PutAttribute(b, "xmlns:media", "http://search.yahoo.com/mrss/")`. `AddNode` puts a part of a
document that was read into a new one, with those declarations that it needs. If you add many parts with the same prefix, declare it
once around them. Otherwise each part does, and that can
add up: see [Safety](#safety). A document that is read and written as a whole keeps its declarations where they were, and gets no
others.

`XML.Limit(b, 1000000)` bounds the document at that many bytes. The call that goes beyond is then the first mistake, with
`TooLarge`. Without it only `MaxBytes`, 1 GiB, is the limit.

## Writing

`Format` gives a document, or an element out of one, as text. Reading that again gives the same elements, attributes, texts,
comments and instructions in the same order. **The text can look different:**

- Quotes around values are `"`, and white space inside a tag is one space. `<a></a>` is `<a/>`.
- A CDATA section and a reference become the text that they stand for, with `&amp;`, `&lt;` and others where they are needed. In
  the worst case the text has six times the bytes of what was read, because a `"` in a value becomes `&quot;`.
- `<?xml ... ?>` and the DOCTYPE are gone, and each comment or instruction outside the outermost element has a line of its own.

To write a file, give the bytes to `Files.Replace` of `@oberon/stdlib`: without a declaration they are UTF-8.

```oberon
status := Files.Replace("order.xml", Text.Encode(XML.Format(doc)), report);
```

## Without a heap, or without an end

`XML.Reader` gives one event at a time, from input that can be cut anywhere. Take it for a document that does not fit in memory, for
a stream that arrives in pieces, to stop early, or in a program with `--heap none`. For everything else `Parse` is easier.

```oberon
MODULE Main;
(* Count the items of a feed that arrives in pieces, and add up the bytes of their titles, without a heap. *)
IMPORT R := XML.Reader, Bytes;

CONST Feed = "<rss><item><title>Frogs &amp; fish</title></item><item><title>T\u{e9}</title></item></rss>"::bytes;

VAR reader: R.Reader; event: R.Event; items, size: INTEGER; inTitle: BOOLEAN;

(* Use every event in the bytes of piece. The reader remembers where the last piece ended. *)
PROCEDURE Take(piece: ARRAY OF BYTE; count: INTEGER): INTEGER;
VAR input: Bytes.Range; status: INTEGER;
BEGIN
  input.start := 0; input.count := count;
  status := R.Next(reader, piece, input, event);
  WHILE status = R.Ok DO
    IF event.kind = R.StartElement THEN
      inTitle := R.Is(event, "title"::bytes); IF R.Is(event, "item"::bytes) THEN INC(items) END
    ELSIF event.kind = R.EndElement THEN inTitle := FALSE
    ELSIF (event.kind = R.Text) & inTitle THEN INC(size, event.count) END;
    status := R.Next(reader, piece, input, event)
  END
RETURN status      (* NeedInput, unless the document is damaged *)
END Take;

PROCEDURE main(): INTEGER;
VAR i: INTEGER; one: ARRAY 1 OF BYTE;
BEGIN
  FOR i := 0 TO LEN(Feed) - 1 DO one[0] := Feed[i]; ASSERT(Take(one, 1) = R.NeedInput) END;
  ASSERT((R.Finish(reader) = R.Ok) & (items = 2) & (size = 15))
RETURN 0 END main;
END Main.
```

A text or a value of more than 1,024 bytes comes in several events, and `last` is `TRUE` in the last one. A document is complete
only when `Finish` gives `Ok`: events that came before a failure are from a damaged one. The reader does not check namespaces. For a
sentence, let `GetError(reader, err)` fill an `XML.Error` and give that to `XML.Explain`. A `Reader` takes about 50 KB, so make it a
variable of the module.

## How it reads XML

- `Parse` ignores the encoding that a document declares, because a `STRING` is already decoded. The other calls follow it
  strictly: UTF-8, UTF-16 with a byte order mark, US-ASCII, ISO-8859-1 and windows-1252. Many files that say ISO-8859-1 were
  written as windows-1252, and then their curly quotes arrive as control characters.
- Every 1.x version is read as 1.0. Names follow the fifth edition of XML 1.0.
- The end of a line is always one line feed, also when the file has CR LF.
- A document with the byte order mark of UTF-8 that declares another encoding is `Unsupported`, because one of the two is wrong.
- Lines and columns count characters from 1. A byte order mark counts only in `offset`.

It does not have: declarations and default attributes from a DTD, changes to a document that was read, indented output, XPath,
schemas, canonical XML, XML 1.1 and HTML.

## Speed

Milliseconds, with `-O`, first with Oberon 1.3.0 and then with 1.2.0. The feed has 5,000 items and 1.4 MB:

| Work | Apple M1, macOS | Intel Core i9-9980HK, Linux |
| --- | --- | --- |
| Read the feed with `ParseBytes` | 172, 138 | 287, 322 |
| Read it with `XML.Reader` | 90, 67 | 187, 150 |
| Go through all items and get each title | 10, 18 | 17, 32 |
| Write it with `Format` | 55, 73 | 119, 174 |
| Build such a feed, with `Finish` | 221, 274 | 438, 461 |
| Read a text of 1 MiB | 66, 69 | 150, 139 |

A `GetText` with a path of two names takes 1 to 5 microseconds, and reading one line 22 to 43. These are the best of five runs while
other programs used both machines too. While the feed is read, the program needs 46 MB.

## What was checked

- 450 documents, two thirds of them damaged, with what expat read in them: structure, names, namespaces, values, texts, lines
  and columns. And the edges of all classes of characters, as xmllint has them.
- A second reader, written from the specification, on the same documents and on 1,200 new ones from a seed in each run, in all
  encodings and in pieces of any size. Both gave the same, or refused the document. Before this release they did so for 39,000
  more.
- Everything that was read is written, read again and compared: the whole, and elements out of it in a new document where the
  prefixes have other meanings.
- 400 lists of calls of a Builder in each run, and 13,000 before this release, against a second Builder.
- All 256 bytes of ISO-8859-1 and windows-1252, with the input cut around each.
- Each limit at its last value and one beyond, and the time and the size of what is written for four times the input.

It differs from expat, which takes documents without a byte order mark in UTF-16, versions such as `2.0`, and names by the fourth
edition. It was not run against the test suite of the W3C.

The tests were run on Linux x86-64 with Oberon 1.2.0 and 1.3.1, and on macOS arm64 with 1.2.0.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-xml.git
cd oberon-xml
gritpack sync
oberon run --member tests
oberon run --member tests/oracle
oberon run --member tests/growth
oberon run --member tests/core --heap none
oberon run --member examples
oberon run --member examples/stream --heap none
```

Exit status 0 means that every test passed. A failure names the line that failed. `benchmarks` measures the speed on your computer:
build it with `-O`.

## Licence

MIT, see [LICENSE](LICENSE).

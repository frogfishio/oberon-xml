# Changelog

## 1.0.0

- `LoadFile`, `ParseBytes` and `Parse` read an XML 1.0 document with namespaces into one plain value, to ask by path or to walk,
  with the line and column of everything and with limits on size, depth, nodes and attributes.
- An error is one sentence with its place. It never repeats a text or a value.
- A DOCTYPE is skipped. One with declarations in brackets is refused, and nothing that a document names is ever opened.
- A `Builder` makes a document that every reader accepts, and `Finish` says which call was the first mistake, and where.
- `Format` writes a document or a part of one, and `AddNode` puts a part into a new document, with the namespaces that it needs.
- `Limit` bounds what a `Builder` writes, for a program that copies parts of documents from strangers.
- `XML.Reader` reads input of any length, cut anywhere, one event at a time and without a heap.

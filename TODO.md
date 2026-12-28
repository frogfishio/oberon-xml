# What remains

- Run the conformance suite of the W3C.
- Change a document that was read.
- Write with indentation. White space is a part of a document, so this needs a rule for where it may go.
- `XML.Reader` checks no namespaces.
- Report a lack of memory for text as `NoSpace`. The language stops the program there today.
- For 1.1: after the first mistake of a Builder, `AddText`, `PutText`, `PutAttribute`, `AddComment` and `AddInstruction` still look
  through the text that they are given. They write nothing, so this only costs time. They can stop at once.

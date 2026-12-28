# Limits

What a user can set, and what it is for, is in the README under "Limits". This page gives the reason for each number that stands in
the code.

## defaults
- Value: 256, 16777216, 1000000
- Why: `Defaults` protects a program that reads documents from strangers. A node takes 40 bytes, and a document can have one for
  every three bytes, so 16 MiB could take 270 MB. With a million nodes it is 40 MB. An ordinary feed of 16 MiB has 870,000. No
  document that a person or a program writes for others nests 256 elements or gives one element 256 attributes. A namespace is
  an address, seldom of more than 100 bytes: the longest of the 90 in the files of a Linux and a macOS system has 93. `Format` of
  a part and `AddNode` write it once for each part that needs it, and 256 keeps that bounded: the worst part we found has 113
  bytes, uses 53 namespaces of that length, and takes 127 times its bytes. With 1,024 it was 486 times. A document that is
  written as a whole never grows by this. The calls `...Within` take your own numbers.
- At the limit: `Parse`, `LoadFile` and the others give `TooLarge`, and `Explain` says which limit it was and where.

## deepest
- Value: 1000
- Why: `XML.Reader` needs no heap, so it has an array for the elements that are open, and `Parse` uses it. A thousand is four
  times the default, and takes 4 KB of the 47 KB of a Reader. Nothing calls itself for a level, so this is no limit of the
  stack.
- At the limit: a higher `depth` in the limits gives `InvalidRange`. A Builder that goes deeper gives `TooLarge`.

## attributes
- Value: 1024
- Why: each new attribute of an element is compared with those before it, without a heap, by a number made of its name. With
  1,024 that is at most half a million comparisons for one element, and twice the input still takes twice the time. The array
  for them takes 8 KB of a Reader.
- At the limit: a higher `attributes` in the limits gives `InvalidRange`. A Builder that adds more to one element gives
  `TooLarge`.

## length-of-a-name
- Value: 1024
- Why: a name comes in one event, and an event has an array for its data because there is no heap. The XML declaration has to
  fit in it too. A text or a value of any length comes in several events, or in one text from `Parse`.
- At the limit: `TooLarge`. A document with a longer name cannot be read.

## names-that-are-open
- Value: 32768
- Why: to check each end tag, a Reader keeps the names of the open elements, and beside them those of the attributes of one tag.
  A thousand levels have 32 bytes for each name.
- At the limit: `TooLarge`.

## one-gibibyte
- Value: 1073741824, 4, 40, 512, 1024, 64000
- Why: a document keeps its places in fields of four bytes, ten for each node, and such a field ends at 4 GiB. A byte of
  windows-1252 can become three of UTF-8, so a source of 1 GiB takes at most 3 GiB, and nothing can grow past the end of a
  field. While a document is read, its nodes are in blocks of 64,000 bytes, 1,600 nodes, and there can be 512 times 1,024
  blocks: 838 million nodes, and 1 GiB cannot have more than 430 million, because an element takes four bytes and a text beside
  it one.
- At the limit: a higher `bytes` in the limits gives `InvalidRange`. A Builder with a longer text gives `TooLarge`.

## layout-of-a-node
- Value: 8, 16, 32, 2000
- Why: these are the places of the fields in a node. The number of its kind and the place of the local part of its name, which
  is at most 1,024, share a field: 16 is more than any kind, and 2000 is no such place and marks a name with two colons until
  its tag is complete.
- At the limit: nothing happens.

## blocks-for-copying
- Value: 64, 256, 2560, 4096
- Why: bytes are gathered in an array and added to a value of type BYTES or STRING a block at a time, because adding them one by
  one copies the whole value each time. The first 64 nodes, 2,560 bytes, need no heap, and most messages have no more.
- At the limit: nothing happens. The block is handed over and the next one begins.

## fixed-by-the-standard
- Value: 2, 3, 4, 5, 192, 214, 1114112
- Why: XML, Unicode and UTF-8 fix them: the characters before the end of a comment, a CDATA section or an instruction, the
  letters of `amp`, `apos` and `quot`, the bytes of one character and of a byte order mark, the shortest version `1.0`, the
  length of `xmlns`, and the letters that a name can have. 1114112 is the first number after the last character; a longer
  reference stays there, so that it cannot overflow.
- At the limit: a reference beyond the last character gives `InvalidCharacter`, and other text gives `Syntax`.

# Canonical document format for Ballerina

- Authors
  - @heshanpadmasiri
- Reviewed by
  // FIXME:
- Created date
  - 2025-09-01
- Issue
  // FIXME:
- State
  // FIXME:

## Summary

Large amount of organizational data is stored in unstructured data formats such as `PDF`, `DOCX` and `PPTX`. In order to use these documents with Retrieval-Augmented Generation (RAG) systems we need parsers that can extract semantic information and chunkers that can break down that information to chunks that can be stored with vector databases. This proposal aims to introduce a canonical document format for Ballerina that will act as an intermediate representation simplifying implement such features.

## Goals

- Introduce a canonical document representation to Ballerina that can represent semantic structures of an arbitary document.

## Motivation

Each of the unstructured document formats has their own representations same semantic information such as headings, tables, etc. Chunkers needs these information to properly preserve metadata when chunking a document. By introducing a canonical document format for each given document type we only need to implement the parser to convert the given document type to the canonical document format. We can capture this in a `CanonicalDataLoader`. Then the actual chunking implementation can then be shared between different document types.

## Design

- Extend the current `Document` type to introduce `CanonicalDocument`

```ballerina
public type CanonicalDocument record {|
    *Document;
    readonly "canonical" 'type = "canonical";
    CanonicalDocumentContent[] content;
|};

# Represent an indivisible piece of content. This means if the chunker has split
# such a piece each chunk will have metadata linking it to previous piece.
public type CanonicalDocumentContent TitleContent|TableContent|ImageContent|HeaderContent|ListContent|TextContent|ByteContent;


# Information common for each piece.
type ContentBase record {|
    # Leave chunk size determination to the parser since
    # not all content types is string base (e.g. images)
    int tokenCount;

    # byte values in the original documents binary representation corresponding to
    # this piece of content.
    byte[] originalBytes;

    # If the document has "page" information (ex: `DOCX`, `PPTX` slide number) it
    # should be captured.
    int? pageNumber;
|};

# Catch all content type for cases which don't have a proper representation
# such as audio and video.
public type ByteContent record {|
    *ContentBase;
|};

# Represent a piece of plain text
public type TextContent record {|
    *ContentBase;
    string text;
|};

# Represent a title. For example `<title>` in HTML.
public type TitleContent record {|
    *ContentBase;
    TextContent title;
|};

# Represent Headers. For example `<h1>` in HTML.
public type HeaderContent record {|
    *ContentBase;
    # Actual heading;
    record {|
        TextContent content;
        1|2|3|4|5|6 level;
    |} heading;

    # Content that is nested under this header;
    CanonicalDocumentContent[] body;
|};

# Represent table.
public type TableContent record {|
    *ContentBase;
    # Flat list of cells. Exact position of each cell is determined by
    # `startRowOffset` and `startColOffset` of the cell not by position in this list
    TableCell[] cells;
|};

# Represent each cell in a table. For positioning assume table to be overlaid
# with a square grid. Each cell can occupy any number of contiguous squares
# forming a rectangle.
public type TableCell record {|
    *ContentBase;
    # Row co-ordinate of the top left square occupied by the cell. Top left square
    # of the table has index 0.
    int startRowOffset;

    # Column co-ordinate of the top left square occupied by the cell. Top left square
    # of the table has index 0.
    int startColOffset;

    # Width of cell in squares.
    int rowSpan;

    # Height of cell in squares.
    int colSpan;

    # Content inside the cell.
    CanonicalDocumentContent content;

    # Distinguish headers when table has separate headers. Don't distinguish between
    # column headers and row headers.
    boolean isHeader;
|};

# Represent an image.
public type ImageContent record {|
    *ContentBase;
    string base64Image;

    # Where possible (ex: `altText` in HTML) parser can provide a text
    # describing the image.
    string? description;
|};

# Represent a list in document can be either ordered or unordered.
public type ListContent record {|
    *ContentBase;
    OrderedListItem[]|UnorderedListItem[] items;
|};

# Represent single item of an unordered list.
public type UnorderedListItem CanonicalDocumentContent;

# Represent single item of an ordered list.
public type OrderedListItem record {|
    int index;
    CanonicalDocumentContent content;
|};

```

- Introduce a `CanonicalDataLoader`. Internally this will wrap the necessary parsers for each supported document type.

```ballerina

public isolated class CanonicalDataLoader {
    *DataLoader;

    # Initializes the data loader with the given paths.
    # + paths - The paths to the files to load
    # + return - an error if the file does not exist
    public isolated function init(string ...paths) returns Error? {
        ...
    }

    # Loads documents as `CanonicalDocument`s from a source.
    # + return - document or an array of documents, or an `ai:Error` if the loading fails
    public isolated function load() returns CanonicalDocument[]|CanonicalDocument|Error {
      ...
    }
}
```

- Introduce a common recursive chunker for `CanonicalDocument` that support `CanonicalDocumentChunkStrategy`

```ballerina
# Represents a Canonical document chunker.
# Provides functionality to recursively chunk a canoical document using a configurable strategy.
#
# The chunking process begins with the specified strategy and recursively falls back to
# finer-grained strategies if the content exceeds the configured `maxChunkSize`. Overlapping content
# between chunks can be controlled using `maxOverlapSize`.
public isolated class CanonicalDocumentChunker {
  *Chunker;

    # Initializes a new instance of the `CanonicalDocumentChunker`.
    #
    # + maxChunkSize - Maximum number of characters allowed per chunk
    # + maxOverlapSize - Maximum number of characters to reuse from the end of the previous chunk when creating
    # the next one.
    # + strategy - The canonical document chunking strategy to use. Defaults to `DOCUMENT_HEADER`
    public isolated function init(int maxChunkSize=200, int maxOverlapSize =40, CanonicalDocumentChunkStrategy strategy=DOCUMENT_HEADER) {
        ...
    }

    # Chunks the provided document.
    # + document - The input document to be chunked
    # + return - An array of chunks, or an `ai:Error` if the chunking fails
    public isolated function chunk(Document document) returns Chunk[]|Error {
        ...
    }
}

public enum CanonicalDocumentChunkStrategy {

    # Split by document headers. Starting with level 1 recursively falls back to lower levels. If chunk is still
    # too large, it falls back to the TABLE, LIST, IMAGE, PARAGRAPH, LINE, SENTENCE, WORD, and CHARACTER
    # strategies in that order.
    DOCUMENT_HEADER,

    # Split by tables. Chunker will treat starting and ending points of a table as valid splitting points. If chunk size is too large each chunk may have multiple tables. If chunk size is too small given chunk will be spread over multiple chunks where each chunk has reference to previous chunk in it's metadata. Chunker will try to split these chunks at row boundaries. If the overlap is big enough chunker will try to fit whole rows as the overlap. In general if a given chunk is too large it will fallback to LIST, IMAGE, PARAGRAPH, LINE, SENTENCE, WORD and CHARACTER strategies in that order.
    TABLE,

    # Split by lists. Chunker will treat starting and ending points of a list as valid splitting points. If chunk size is too large each chunk may have multiple lists. If chunk size is too small given list will be spread over multiple chunks where each chunk has reference to previous chunk in it's metadata. Chunker will try to split these chunks at list items. If the overlap is big enough chunker will try to fit whole list items as the overlap. In general if a given chunk is too large it will fallback to IMAGE, PARAGRAPH, LINE, SENTENCE, WORD and CHARACTER strategies in that order
    LIST,

    // FIXME: how to handle the case where image is too large?
    # Split by images. Chunker will treat starting and ending points of image as valid splitting points.
    IMAGE,

    PARAGRAPH,

    LINE,

    SENTENCE,

    WORD,

    CHARACTER
}

```

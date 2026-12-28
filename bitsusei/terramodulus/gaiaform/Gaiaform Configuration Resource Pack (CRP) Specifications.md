# Gaiaform Configuration Resource Pack (CRP) Specifications

This binary container specification may enhance performance, security and flexibility.

Most likely little-endian for endianness.



- A generally usable editor with format plugins could be used, which the game developer could design or specify for the format they use
- A compressed format specially designed to efficiently compress (may be equivalently efficient as compressing the entire file in LZMA) the binary file for Internet distribution package, if possible; however, when being used, the files should be uncompressed
- base library in Rust, but can be ported to high-level languages like Java, Kotlin, C#, etc.

Assistive authoring tools (AATs) shall be implemented to aid authoring of CRPs for creating, altering, reading, auditing and analyzing. This is especially important when CRPs are defined in fully binary and thus specialized tools shall be implemented in favor of this.

## Definitions

An entity refers to any item or group of values within the format specification.

Resource refers to an entity associated with any asset or meaning content.

A REFERENCE is a reference to a resource entity or entry (or any configuration resource) specified by a configuration resource location (CRL).

A REFERENCE UNION (or reference union) is a union data type of either an actual value or a REFERENCE.

## CRP Format

Sizes of data values are measured in bytes (B) for this format.

File extension: `.grp` (Gaiaform Resource Pack)

```
8 B | 0x81_4D_49_43_20_55_50_0A - Signature
6 B | u48 - File Size
--- | Primary Header
--- | Block Table
--- | Blocks (Dependent on Block Table)
1 B | 0xFF - End of File
```

The FILE SIZE is the total number of bytes used by the primary header, the block table and the blocks, regardless of other values. In other words, it is the total file size excluding the bytes of the signature, the size and the ending byte. The file is considered malformed shall any of these mismatch.

### Primary Header

Maybe conditional loading could be supported. Perhaps dependencies can be specified in the Metadata.

```
4 B | Format Version
4 B | CRC-32 - Block Table Checksum
4 B | u32 - Block Table Size
4 B | CRC-32 - Extra Header Table Checksum
2 B | u16 - Extra Header Table Size
--- | Simple Array (u8) - Extra Header Entries:
2 B | u16 - Header Type
--- | Header Entry
--- End of Array
```

The format version consists of two values, each `u16`, the major version and the minor version in order.

Extra entries are reserved for future use, usable for optional and special headers, as well as advanced header data.

If loaded data length is mismatched with the given size value, the data is considered malformed. This includes the primary header and the block table.

Predefined headers:
- `0x0` - Specification Identifier: A specific data specification define the other details based on this standard format.
- `0x1` - Specification Version: A version value specified by the specification specified by the specification identifier.

Among predefined headers, the specification identifier and the specification version are mandatory in this table.

Other data specifications may utilize the unused values left for the header type for this format version.

### Block Table

```
--- | Simple Array (u16) - Block Table Entries:
4 B | CRC-32 - Block Checksum
8 B | Relative Block Seek Point
2 B | Block Type
--- End of Array
```

Relative block seek points are calculated by the last byte before the section for blocks. For example, the first byte immediately following the last byte of this block table is regarded as 0, so when this value is unsigned, the value is basically the shift of pointer for the section for blocks.

Block checksums are highly dependent on the data specification for the block. Commonly this may be the total checksum calculated for all bytes used for the particular block.

Block types are completely up to the data specification to define, so the formats for the blocks in details are also not defined in this format.

Each block may specify how a CRL access the resource content obtaining in the blocks, especially that the scope shall refer to a specific type of block following the specification.

### Predicates

Predicates or conditions, are the processing expressions and invoked to check conditions in their respective situations. They return a *pass* or *fail* result to the invoker, which proceeds differently based on this result.

A usually used union type for this data shall be union[predicate | reference], where it must be resolved to a predicate.

The format of a predicate should be coded in Ferropt, without the headers. The following functions are defined:

> TBD

### Configuration Set

It is common to use a list of entries for configuring certain attributes and whatsoever, so a convenient format to define such data specification may be recommended as the following. 

```
--- | Simple Array (Variable Integer Type I) - Entries:
--- | Simple String (u8) - Key
1 B | Value Type
--- | Value
--- End of Array
```

Unless otherwise specified, the accepted range of characters for keys shall be lower-case alphabets, digits, underscores, dots and hyphens, in ASCII.

Value Types (Mask `0x0F`):
- `0x0` - Unspecified
- `0x1` - Numeric
- `0x2` - Simple String

Currently, only type `0x1` uses the other half of value (mask `0xF0`):
- `0x00` - `u8`
- `0x10` - Variable Integer Type I
- `0x20` - Variable Integer Type II
- `0x30` - Variable Integer Type III

For standardization of implementation, a value type shall be specified, even for unspecified types. Usually it should be up to the data specifications to handle the details, but with this standard format, one may use a table to describe the details. For example:

| Key   | Type          | Description  |
| ----- | ------------- | ------------ |
| `foo` | Numeric       | Precedency   |
| `bar` | Simple String | Display Name |

### Data Types

Simple Unions:

```
1 B | u8 - Union Type
--- | Union Value
```

For a simple union to be used in a specification, one may use the form:

```abnf
type-spec = ALPHA | DIGIT | SP | "," | ":" | "(" | ")"
union = ( "union" | "Union" | "UNION" ) "[" *SP 1*type-spec 1*( *SP "|" *SP 1*type-spec *SP) *SP "]"
```

In which, each type string specified in square brackets separated by `|` must refer to a valid type. Then, the union type is a enum value for the defined table in use, and the union value shall be the value defined by the chosen union type.

`u<n>` is a type for unsigned n-bit integers. Common variations include:
- `u8`: unsigned 8-bit integer (1 B), 0-255
- `u16`: unsigned 16-bit integer (2 B), 0-65535 (64 Ki)
- `u32`: unsigned 32-bit integer (4 B), 0-4,294,967,295 (4 Gi)
- `u64`: unsigned 64-bit integer (8 B), 0-18,446,744,073,709,551,615 (16 Ei)

#### Variable Integers

Support variable lengths of integers to make data more flexible but saving bytes at the same time. Values are read and proceeded byte by byte.

##### I: Bytes 1-2

`u7`/`u15`

Range: 0-32767 (32 Ki)

```
Integral values from 0 to 125 (u7)
|        | Bit Values
| Byte 1 | 0 | bits 0-6
Integral values from 126 to 32767 (u15)
|        | Bit Values
| Byte 1 | 1 | bits 0-6
| Byte 2 | bits 7-14
```

##### II: Bytes 1-3

`u7`/`u14`/`u22`

Range: 0-4,194,303 (4 Mi)

```
Integral values from 0 to 125 (u7)
|        | Bit Values
| Byte 1 | 0 | bits 0-6
Integral values from 126 to 16383 (u14)
|        | Bit Values
| Byte 1 | 1 | bits 0-6
| Byte 2 | 0 | bits 7-13
Integral values from 16384 to 4,194,303 (u22)
|        | Bit Values
| Byte 1 | 1 | bits 0-6
| Byte 2 | 1 | bits 7-13
| Byte 3 | bits 14-21
```

##### III: Bytes 1-4

`u7`/`u14`/`u21`/`u29`

Range: 0-536,870,911 (512 Mi)

```
Integral values from 0 to 125 (u7)
|        | Bit Values
| Byte 1 | 0 | bits 0-6
Integral values from 126 to 16383 (u14)
|        | Bit Values
| Byte 1 | 1 | bits 0-6
| Byte 2 | 0 | bits 7-13
Integral values from 16384 to 2,097,151 (u21)
|        | Bit Values
| Byte 1 | 1 | bits 0-6
| Byte 2 | 1 | bits 7-13
| Byte 3 | 0 | bits 14-20
Integral values from 2,097,152 to 536,870,911 (u29)
|        | Bit Values
| Byte 1 | 1 | bits 0-6
| Byte 2 | 1 | bits 7-13
| Byte 3 | 1 | bits 14-20
| Byte 4 | bits 21-28
```

Actually it can be infinitely expandable. Maybe named Type 0[range]

#### Simple Strings

Only UTF-8 strings are supported as the only accepted encoding of text, but occasionally ASCII-only strings may also be used, where the ASCII strings shall also be valid in UTF-8 encoding. Usually, a valid range of accepted characters shall be specified.

Ordinary UTF would use the format of two values, for which the first value is an unsigned integer with a specific type specified, and the second value the actual string with the length exactly as the specified numeric value. Usages of this type shall always specify whether a length of zero is valid or not.

When a simple string is used, one may use the form:

```abnf
integer = 1*( ALPHA | DIGIT | SP )
name = %i"simple string (" integer ")"
```

The `<integer>` must always refer to a defined type of unsigned integer, where it should be the type used as the first value in the form:

```
--- | String Length
--- | String Content
```

The length should be in the integer type specified, and the content should immediately follow the numeric value with the length of characters as specified. According to UTF-8, the length of characters may not equal to the number of bytes used.

A data type for Modified UTF-8 (MUTF-8) is reserved for potential use [https://docs.oracle.com/javase/8/docs/api/java/io/DataInput.html]:

Adopted from Java's implementation (endianness is not decided):

```
All characters in the range `'\u0001'` to `'\u007F'` are represented by a single byte:
|        | Bit Values
| Byte 1 | 0 | bits 6-0
The null character `'\u0000'` and characters in the range `'\u0080'` to `'\u07FF'` are represented by a pair of bytes:
|        | Bit Values
| Byte 1 | 1 | 1 | 0 | bits 10-6
| Byte 2 | 1 | 0 | bits 5-0
char values in the range `'\u0800'` to `'\uFFFF'` are represented by three bytes:
|        | Bit Values
| Byte 1 | 1 | 1 | 1 | 0 | bits 15-12
| Byte 2 | 1 | 0 | bits 11-6
| Byte 3 | 1 | 0 | bits 5-0
```

#### Simple Array

It is common to use continuous values of the same data type. In this case, simple arrays may be used.

One may use the following form when specifying an array:

```abnf
number = 1*( ALPHA | DIGIT | SP )
desc = 1*(VCHAR | WSP)
entry = 1*(VCHAR | WSP)
format = "--- | Simple Array (" number ") - " desc ":" 1*(WSP | LF)
         1*(entry LF)
         "--- End of Array"
```

It is allowed to repeatedly use array types in entries of ararys, but the levels of arrays follow the number of occurences, as well as the strings of "End of Array". The `<number>` must refer to a valid definition of integer type. There may be extra constraints on sizes of arrays and entries in the arrays. The `<desc>` shall be the descripting words for the array being specified. The `<entry>` shall define the same set of format used for each occurence of entry in the array, so the arrays must only contain the same type of data.

Please note that "End of Array" is barely a formatting expression and does not represent any byte sequence.

The format shall mean as the following:

```
--- | Array Size
--- | Entry 1
--- | Entry 2
...
--- | Entry n (for a size of n)
```

In which, the array size shall be the size of the array and the number of occuring entries exactly. The values shall be strictly formatted in order without any extra paddings.

#### CRL

Syntax for CRL:

```abnf
segment = LOWER-ALPHA [ *( LOWER-ALPHA | DIGIT | "_" | "-") LOWER-ALPHA ]
position = 1*( LOWER-ALPHA | DIGIT | "_" | "-" )
namespace = LOWER-ALPHA [ *( LOWER-ALPHA | DIGIT | "_" | "-" | ".") (LOWER-ALPHA | DIGIT) ]
scope = segment
absolute-crl = namespace "::" [scope "/"] segment *("." segment) [":" position]
relative-crl = [namespace "::"] [scope "/"] ( "." | *"." segment *("." segment) ) [ ":" ("." | position) ]
```

CRLs may support relative syntaxes for simplification and convenience, especially for some options where scopes are constrained, for example:
- Under `foo::models/abc.def.ghi`, `.:key` (scoped in textures) may refer to foo::textures/abc.def.ghi:key.
- Under `foo::textures/bar`, `bar::.hello` may refer to bar::textures/bar.hello.
- Under `foo::bar.baz.xyz`, `..abc` may refer to foo::bar.baz.abc.
- Under `foo::textures/bar.xyz`, `baz` (unscoped or scoped in textures) may refer to foo:textures/baz.

Technically, dots (`.`) and slashes (`/`) can be interchanged as the conventions may retain and the use of symbols is restricted. However, there may still be situations where CRLs are converted to URLs for other usages, then the following syntax is used:

```abnf
fq-acr-url = "acr://" namespace ":/" [scope "//"] segment *("/" segment) [":" position]
rel-acr-url = "acr://" [namespace ":/"] [scope "//"] ( "." | [1*"." "/"] segment *("/" segment) ) [ ":" ("." | position) ]
fq-acr-url-alt = "acr:" absolute-crl
rel-acr-url-alt = "acr:" relative-crl
```

General URL [https://www.rfc-editor.org/info/rfc1738/] is followed for this syntax. For some processing that requires using URLs for intermediate states, CRLs shall be fully qualified into absolute CRLs before converted to URLs, for `<fq-acr-url>`. For some parameters or metadata, URLs must be inputted even when CRLs may be accepted, `<rel-acr-url>` shall be expected. To simplify implementations, another set of syntax, `<fq-acr-url-alt>` and `<rel-cri-url-alt>` may be used as a replacement, but only one set shall be implemented.

For a CRL reference used in the format specification, the following format shall be used:

```
--- | Simple String (Variable Integer Type I) - CRL
```

A length of zero is invalid unless otherwise specified. The content must be a valid CRL as previously specified. Usually when this type is being used, a validation constraint shall be mentioned, like what types are acceptable when resolved. In general, repeating references in references is valid, but cyclic referencing must always be invalid once detected.

#### Images

Mostly, lossless media types are preferred, but uncompressed ones are not recommended. These are the global specifications, but custom ones may be used for some specific data.

##### Retained Image Containers (RICs)

Recommended formats (containers) and codecs to support:

| Image Type | Value           |
| ---------- | --------------- |
| PNG        | `0x2E_50_4E_47` |
| WebP       | `0x57_45_42_50` |
| AVIF       | `0x41_56_49_46` |
| JPEG XL    | `0x2E_4A_58_4C` |

Graphics Interchange Format (GIF) images are not advised due to their constraints and complexities to support, but AATs may still provide a function to convert a GIF image into other defined formats in this specification.

```
4 B | Image Type
--- | Raw Image Data
```

Image data in full are stored, with magic numbers or signatures kept for decoder supports. Please note that since there are animations supported and defined separately, the images must be static. EXIF, text and time are optional but not used. ICC Profile and XMP data remain undecided for their uses.

#### Audio

##### Retained Audio Containers (RACs)

Recommended formats (containers) and codecs to support:

| Audio Type | Values          |
| ---------- | --------------- |
| FLAC       | `0x46_4C_41_43` |
| OGG VORBIS | `0x2E_4F_47_47` |
| MP3        | `0x2E_4D_50_33` |
| AAC        | `0x2E_41_41_43` |
| OPUS       | `0x4F_50_55_53` |

As WAV is too heavy, only FLAC is preferred as lossless format. For others, they are some common lossy formats since recompiling lossy data may lose quality (if needed), supported at the same time.

```
4 B | Audio Type
--- | Raw Audio Data
```

#### Configuration Tree

A configuration tree with a configuration type specified may be used in the specification.

A tree must contain a node, and this top node may simply be as the node defined as the following. It is possible that a specification only allows an intermediate node to be the top node.

A node shall be in the format:

```
1 B | Node Type
--- | ...
```

| Node Type     | Value |
| ------------- | ----- |
| Intermediate  | 0     |
| Configuration | 1     |

An intermediate node shall be in the format:

```
--- | Simple Array (u8) - Nodes:
--- | Simple String (u8) - Key
--- | Node
--- End of Array
```

In which, the keys much match `<segment>` from the CRL format.

For configuration nodes, the specific data type must be specified in usages in specification.

## Processing

Strict Mode: If any unexpected value is detected, this is assumed to be invalid/corrupted and should not be used. Backward compatible (loaders may load older versions), but not forward compatible (loaders may not load newer versions). If any change (including but not limited to range of acceptable values and headers) applied to format, the format version must be incremented. For checksums, CRC-32 is used (input data may be compressed/as is). Extra redundant data (as per implementation and type) are regarded as invalid data (i.e. pack is invalid), but may be ignored in compatible mode.

## See Also

- [GitHub Gist "Minicraft+ Binary Pack Spec Draft"](https://gist.github.com/BenCheung0422/842f2df913e7731dc3630e5b7998f4f9)

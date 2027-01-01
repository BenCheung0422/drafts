# Gaiaform Universal Binary Object Representation (UBOR)

Basically, this specification for Universal Binary Object Representation (UBOR) is basically modified CBOR [RFC 8949] standards. Between different versions of this specification, no compatibility is guaranteed, but implementers are free to select only a single version and generally variations of versions shall be kept minimal.

To better adapt this standard and avoid being too rich in specific and rare features, CBOR standards are selected, optimized and implemented selectively for this specification, with a total of three types of implementations for different uses. In general, schemas are suggested for use of this standard, but data may also be decoded without a specific schema.

Mostly, [RFC 8949] is directly inherited, except for some content with mutations made in this specification. For any ambiguity or conflict, explanations from this specification shall prevail.

Byte order (or endianness) may be either network byte order (MSB first or "big-endian") or storage byte order (LSB first or "little-endian"), or implementer-dependent (one may also use host byte order) depending on the exact version and type.

A data item may be an integer (signed or unsigned), a text string, a rational number, an array, a map, or one of a few defined values. A variation may define their own definitions for reserved values in this specification, but for values kept reserved, the format is not considered well-formed once used. For example, one may define a data type for major type 7 as a variation of this specification, but it shall not be used when not defined.

All data items' lengths must be explicitly known, so indefinite lengths are undefined in this specification. For definite lengths, mostly values may be encoded in one byte, two bytes, four bytes or maximally eight bytes.

Tagged data items are not defined in this specification. Implementations are supposed to interpret high-level data from the defined low-level data forms in this specification via schemas. In case of additional low-level data types, the extra definitions shall be made in extended variations of this specification.

## Major Types

- 0: An unsigned integer.
- 1: A negative integer.
- 2: A rational number.
- 3: A text string coded as UTF-8.
- 4: An array of data items.
- 5: A map of pairs of data items.
- 6: A simple value or a special value.
- 7: Reserved.

## Integers

Values of the additional information:
- Less than 25: The value is the value of the additional information.
- 25, 26, 27, or 28: The value is held in the following 1, 2, 4, or 8 bytes, respectively, in the desired byte order.
- 29, 30, or 31: The value is a bigint with a length held in the following 1, 2, or 4 bytes, respectively, and the actual value in the following byte(s), in the form specified below.

For an unsigned integer `n` interpreted in the value: for major type 0, the value of the number is `n`; for major type 1, the value of the number is -1 - `n`.

### Bigints

"Bigints" represent arbitrarily sized integers. Bigint values are encoded in a continuous sequence of bytes for a number of bytes specified in the first 1, 2, or 4 bytes depending on the additional information.

For example, the number 18446744073709551616 (2<sup>64</sup>) is represented as `0b000_11101` (major type 0, additional information 29), followed by `0x09`, followed by `0x010000000000000000` (one byte `0x01` and eight bytes `0x00`). In hexadecimal: `0x1D09010000000000000000`

## Rational numbers

Values of the additional information:
- 0: IEEE 754 Half-Precision Float (16 bits follow)
- 1: IEEE 754 Single-Precision Float (32 bits follow)
- 2: IEEE 754 Double-Precision Float (64 bits follow)
- 3: Arbitrary-Precision Exponential Fraction (APEF)
- 4: Big Fraction
- 5-31: Reserved

### Arbitrary-Precision Exponential Fractions (APEFs)

For a APEF value, there is firstly a byte for the format of a value, about the base (the high-order 4 bits), the sign (the mid-order 1 bit) and the size information (the low-order 3 bits). A APEF is of the form m*(b<sup>e</sup>), where m is the mantissa, b is the base, and e is the exponent.

For the base, the value is a natural number except for exponents of a smaller value. In details, there are 2, 3, 5, 6, 7, 10, 11, 12, 13, 14, 15, 17, 18, 19, 20, and 21.

For the sign, 0 for positive and 1 for negative.

For the size information, the exact interpretations are:
- 0: 1 byte of mantissa size and 1 byte of exponent
- 1: 2 bytes of mantissa size and 1 byte of exponent
- 2: 2 bytes of mantissa size and 2 bytes of exponent
- 3: 4 bytes of mantissa size and 1 byte of exponent
- 4: 4 bytes of mantissa size and 2 bytes of exponent
- 5: 4 bytes of mantissa size and 4 bytes of exponent
- 6-7: reserved

Following the format byte, there are the exponent and the mantissa size, in the number of bytes as specified by the format byte. Following the mantissa size byte(s), there are the exact number of bytes as specified by the mantissa size byte(s), for the mantissa value.

### Big Fractions

For big fractions, there is firstly a byte for the sign and the sizes of the numerator and the denominator. [<https://peteroupc.github.io/CBOR/rational.html>] The highest-order bit is the sign, and the following 4 bits represent the sizes respectively; the remaining 3 bits are reserved.

For the size bits of 2-bit:
- 0: 1 byte
- 1: 2 bytes
- 2: 4 bytes
- 3: 8 bytes

Following the format byte, there is the sizing information for the numerator and the denominator, as specified by the format byte, and then the bytes for the numerator and the denominator in order, with the numbers of bytes as specified by the sizing information.

## Text Strings

The value of the additional information shall be the length of bytes of the text string, in which the values of the additional information:
- Less than 28: The value is the value of the additional information.
- 28, 29, 30, or 31: The value is held in the following 1, 2, 4, or 8 bytes, respectively, in the desired byte order.

Following the byte(s) for the length information, the byte(s) of the text string shall be appended right after, as specified by the length information. The length of a text string must be definite and finite in this specification.

## Arrays

Arrays use the major type 4.

The lowest-order 2 bits indicate whether the array is untyped (for 0) or typed (for 1-3); for typed arrays, 1 indicates an ordinary type with a byte, 2 indicates an ordinary type with two bytes, and 3 indicates a special type. The remaining three bits represent the size:
- Less than 4: The size value is the value of the additional information.
- 4, 5, 6, or 7: The size value is held in the following 1, 2, 4, or 8 bytes, respectively, in the desired byte order.

If the array is typed, either the type is special or ordinary; a special type uses a single type indicating a numeric type, similar to [RFC 8746]:
- 0 to 11 inclusively: uint8, uint16, uint32, uint64, sint8, sint16, sint32, sint64, binary16, binary32, binary64, binary128, respectively.
- remaining values are reserved.

For an ordinary type, a byte or two bytes representing the length of a type in bytes follow(s) the sizing byte(s) of the array, plus one. So, `0x00` for the byte represents one, then the byte(s) of the type information follow(s). As the only condition, the type information and each element in the array must be concatenated into a well-formed data item, so the type information does not necessarily only include the type, but also the length or size of the data item(s); this also offers a freedom to arbitrarily define richly typed arrays, as well as multidimensional arrays. If the type information per se represents a well-formed data item, the element(s) shall be collapsed according to the actual content; in other words, if element(s) in the array represent(s) no byte, the element(s) shall be omitted. For example, for a type byte of `0b110_00000` (null), no byte of the element(s) shall represent regardless of the length of the array.

For byte strings from [RFC 8949], one shall use major type 4, specially typed uint8 for usage in this specification.

## Maps

Maps use the major type 5.

In the additional information, the high-order 4 bits represent the size, the low-order bit represents whether anything of the map is typed, 0 for false and 1 for true. The value of the size bits:
- Less than 12: The size value is the value of the additional information.
- 12, 13, 14, or 15: The size value is held in the following 1, 2, 4, or 8 bytes, respectively, in the desired byte order.

For the map containing typed information, following the sizing byte(s), a specific byte shall include high-order 2 bits for the key type, a second high-order 2 bits for the value type, and the remaining bits are reserved and shall be 0 to be well-formed. The semantics of the type information bits follows that for arrays for each of the key type and value type.

If anything is typed, following type specification byte, a sequence for each is present depending on which is typed; in order, the type information for values follows that for keys, similar to the semantics for arrays.

For data items in a map, a pair of a key and a value must present for a set of items of a single entry. However, as with arrays, if the type information per se a well-formed data item, the keys and/or the values may be omitted according to the semantics similar to that for arrays.

## Simple Values and Special Values

Simples values and special values use the major type 6, for values that cannot be represented in other major types.

Defined values for the additional information include:
- 0: null
- 1: false (boolean)
- 2: true (boolean)
- remaining values are reserved

## Deterministic Encoding

Deterministic encoding requirements generally apply, and core requirements are adapted according to the similar semantics from CBOR ([RFC 8949], Section 4.2).

## Schema and Definition Language

For defining schemas and specification languages, a specific notation different from CDDL [RFC 8610] shall be used. However, general documentation notation and procedural processing steps may present in different forms.

## Additional Predefined Data Types

There are predefined data formats for variations of this specification to directly adapt additional data types.

### Stern-Brocot Rational Numbers

Stern-Brocot rational numbers are paths of the Stern-Brocot tree in a numeric form. This type shall be added as a secondary data type for major type 2. Please note that implementations of this data type may require heavy computations during encoding and decoding of data, but this type offers great efficiency of simple representations of fractions.

There are two forms of the rational values, for a raw form and a compact form. Details are up to implementations.

### Posit Numbers

Posit numbers offer greater memory efficient for numeric representations as an alternative of IEEE 754 floating-point numbers [<https://posithub.org/docs/posit_standard-2.pdf>]. This type shall be added as a secondary data type for major type 2. Please note that support for this data type may be up to hardware and operating system support.

### Variable Integers

For variable integers, there are numerous different implementations and formats across various standards and specifications. For specific usages where single data type would simplify the specification, there are several variations data types predefined in this specification. Please note that formats like LED128 are inefficient to be practically used, so for most cases, a known length is usually defined.

#### Type I-U

Similar to major type 1, for the first byte, values 0 to 251 inclusively are the direct values. For values 252, 253, 254, and 255, the following 1, 2, 4, or 8 bytes are the values, respectively.

#### Type I-S

Similar to type I-U, but with a sign for the highest-order bit. For the sign, 0 as positive and 1 as negative where -1 - n is used for value n. For the remaining bits, 0 to 123 inclusively are the direct values. For values 124, 125, 126, and 127, the following 1, 2, 4, or 8 bytes are the values, respectively.

#### Type II-U

For the values 0 to 127, a single byte with a preceding 0 shall be used. For larger values, the highest-order bit shall be 1, and the remaining bits for the byte are the exact length of bytes following, representing n + 128 for value n; then the following byte(s) according to the length is/are the value n. Please note that `0x80` is exactly 128, following the above rules.

#### Type II-S

The first high-order bit is the sign, where 0 as positive and 1 as negative, where -1 - n is used for value n. For the values 0 to 63, a single byte with the second high-order bit 0 shall be used. For larger values, the second high-order bit shall be 1, and the remaining bits for the byte are the exact length of bytes following, representing n + 64 for value n; then the following byte(s) according to the length is/are the value n. Please note that `0x40` is exactly 64, following the above rules.

### Compact Fixed-sized Integer Array (CFIA)

All integer bits are packed sequentially together to form a series of bits. The resulting value is padded with zeros to for complete bytes. Specific semantics may depend on variations.

### Boolean Array (Bitmap)

Basically CFIA with 1-bit integers, but further interpreted as Boolean values.

## Specific Versions

For different usage, different high-level format specifications may be defined, but this is different from low-level definitions as defined above.

For specific schemas to distinguish different types of data in the same position in a UBOR instance, one may use a standard form like an array of only two elements to specify identifiers as the first element for different forms of data, like distinguishing an array of numbers for being between absolute and

Enum is a unstandardized and unconstrained data type, but should be expressed in an unsigned integer type. If an enum is used for type specifying, a type table/mapping must be used during encoding and decoding. Such high-level data definition shall be specified in schemas.

### Type A (UBOR-A)

For general structured data, references may be defined for this type, but only applicable for arrays, and maps with keys of text strings only. Depending on implementations, schemas may limit key types of maps to only text strings.

A reference may be defined from an untyped array, in which each value may represent an entry, for:
- an unsigned integer representing an index for an array, or
- a text string representing a key-value pair for a map, with text strings as the keys.

### Type B (UBOR-B)

For network transmission, data streaming may be implemented, for specific network protocols. Implementations may mimic semantics of CBOR Sequences [RFC 8742] for data items of UBOR.

### Type C (UBOR-C)

For file storage, UBOR data must be deterministic, and often a file type signature is used in the beginning [RFC 9277]. For this, a file header including a signature or a "magic number" is defined, in which the signature is a constant `0xD5C2CFD2` (4 bytes, literal "UBOR" in ASCII but with the most significant bit for each byte inverted). For cases where versioning of this specification is strictly required, a simple byte sequence may be used as a signature following the primary identifier, but this may be implementation-dependent. Following the signature, a header table encoded as a UBOR map may be included before the main content payload, specially designed for UBOR-C formats.

## See Also

- [Named Binary Tags (NBT)](https://minecraft.wiki/w/Minecraft_Wiki:Projects/wiki.vg_merge/NBT)

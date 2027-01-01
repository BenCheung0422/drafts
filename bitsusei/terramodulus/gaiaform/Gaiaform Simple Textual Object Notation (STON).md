# Gaiaform Simple Textual Object Notation (STON)

Simple Textual Object Notation (STON) is simple but not universal. This provides a basic standard to input structured data objects directly in a textual form, for conversions to UBOR data. This specification refers stringified named binary tags (SNBT) and JSON [RFC 8259].

In STON, only a few simple data types can be defined and used, since in most cases data shall be automatically converted to the desired types with a well-defined schema. Notably, these include numbers, strings, arrays, maps and a few simple values.

## Numbers

Numbers when represented in STON, the size is unconstrained and a specific data type is not specifically indicated, but the schema shall indicate the desired data type(s) for conversions. If an input notation cannot be converted to any of the desired type(s), an error may be issued.

A number may be in decimal, hexadecimal or binary, and converted to an integer or a rational number.

## Strings

As with CBOR [RFC 8949], several notations may be converted to text strings, byte strings, byte arrays, etc. This includes different encodings including base16, base32, base32hex, base64 and base64url. The actual converted values are, however, up to implementations of schemas.

## Arrays

Arrays in STON are as similarly notated as in JSON.

## Maps

Maps in STON are as similarly notated as objects in JSON, but it is worth noting that this specification has constrained map keys to text strings only, where UBOR has not limited data types for map keys.

## Simple Values

In STON, only null, false and true are implemented, as common values used in various data types and programming languages.

## Exact Definition

```abnf
ston-text = value

value = number | string | array | map | false | true | null

false = %s"false"
true = %s"true"
null = %s"null"

number = dec-num | hex-num | bin-num

dec-num = ["-"] ( dec-groups [ "." [dec-groups] ] | "." dec-groups ) [%i"E" ["-" | "+"] 1*DIGIT]
dec-groups = 1*DIGIT ["_" 1*DIGIT]

hex-num = ["-"] "0" %i"x" ( hex-groups [ "." [hex-groups] ] | "." hex-groups )
hex-groups = 1*hex-digit ["_" 1*hex-digit]
hex-digit = DIGIT | %i"A" | %i"B" | %i"C" | %i"D" | %i"E" | %i"F"

bin-num = ["-"] "0" %i"b" ( bin-groups [ "." [bin-groups] ] | "." bin-groups )
bin-groups = 1*BIT ["_" 1*BIT]

string = text-string | hex-string | b32-string | h32-string | b64-string

text-string = DQUOTE *char DQUOTE
char = unescaped | "\" ( DQUOTE | "\" | "/" | "b" | "f" | "n" | "r" | "t" | "x" 2(HEXDIG) | "u" 4(HEXDIG) | "U" 8(HEXDIG) )
unescaped = %x20-21 | %x23-5B | %x5D-10FFFF

hex-string = %s"h" DQUOTE *hex-digit DQUOTE
b32-string = %s"b32" DQUOTE *(DIGIT | ALPHA) DQUOTE
h32-string = %s"h32" DQUOTE *(DIGIT | %x41-56 | %x61-76 | "=")
b64-string = %s"b64" DQUOTE *(DIGIT | ALPHA | "=" | "+" | "/" | "-" | "_") DQUOTE

array = begin-array [ value *( value-separator value ) ] end-array

map = begin-map [ pair *( value-separator pair ) ] end-map
pair = string name-separator value

begin-array = ws "[" ws
end-array = ws "]" ws
begin-map = ws "{" ws
end-map = ws "}" ws
name-separator = ws ":" ws
value-separator = ws "," ws
ws = *(WSP | CR | LF)
```

## See Also

- [NBT format](https://minecraft.wiki/w/NBT_format)

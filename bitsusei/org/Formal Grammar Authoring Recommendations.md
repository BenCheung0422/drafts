# Formal Grammar Authoring Recommendations

Variants of Backus–Naur Form (NBF) shall be used widely to define formal grammars. Mainly there are Augmented Backus–Naur Form (ABNF) and Extended Backus–Naur Form (EBNF), with each their uses and advantages [1].

For all documents drafted, this recommendations should always be followed. For any of the language used in text, it must be explicitly mentioned for which standard below used.

## Augmented Backus–Naur Form (ABNF)

For defining case-sensitive character-based or byte-by-byte specifications and protocols, ABNF should be used [2][3].

This notation is extended by the following additional core rules.

```abnf
UPPER-ALPHA = %x41-5A ; A-Z
LOWER-ALPHA = %x61-7A ; a-z
```

Also replaces the ABNF definition of ABNF by the following rules, with a reference to [6] (section of Notation):

```abnf
alternation = concatenation *(*c-wsp "|" *c-wsp concatenation)
```

## Extended Backus–Naur Form (EBNF)

For other main uses to define human-readable grammars, EBNF should be used [4]. 

## Parsers

For parsers, PEG [5] or a specially designed definition language may be used to define the rules and logics. Note that PEG is less standardized than the above two languages.

[1]: [StackOverflow "BNF vs EBNF vs ABNF: which to choose?"](https://stackoverflow.com/q/2575044)
[2]: [RFC 5234](https://www.rfc-editor.org/info/rfc5234/)
[3]: [RFC 7405](https://www.rfc-editor.org/info/rfc7405/)
[4]: ISO/IEC 14977:1996
[5]: [Parsing Expression Grammars: A Recognition-Based Syntactic Foundation](https://bford.info/pub/lang/peg.pdf)
[6]: [Extensible Markup Language (XML) 1.0](https://www.w3.org/TR/xml/#sec-notation)

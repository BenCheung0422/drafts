# Standard Markup Document (SMD) Specifications

For organization's administrations and executions, a standard form of presenting documents is indispensable. Furthermore, documents in this architecture may require certain features to be accessible and convenient for documentation. This specification defines a model for standard markup documents (SMDs).

Essentially, to support a flexible range of features, extensible markup language (XML) is a useful language for this. Therefore, markup-based documents can be created with it, while the documents can be processed by algorithms and presented in a rendered form. Unlike mainstream traditional authoring guidelines, SMD specifications are mainly designed and styled for interactive document readers (not designed for print media).

Similar to Markdown, several styles can be applied, including but not limited to bolding and alternative font faces like monospaced.

For standards of reference metadata, several well-known standards may be taken as reference, including [Metadata Object Description Schema (MODS)](https://www.loc.gov/standards/mods/), [MARCXML](https://www.loc.gov/standards/marcxml/), [Journal Article Tag Suite (JATS)](https://jats.nlm.nih.gov/publishing/), [Text Encoding Initiative (TEI)](https://tei-c.org/release/doc/tei-p5-doc/en/html/CO.html), etc.

For reference styles, they may be in IEEE form or Wikipedia style. Furthermore:
- all mentioned references and hyperlinks must be listed in a section of references, with (Wikipedia style) anchors back to original text for any occurrence;
- URLs in references are likely handled in Wikipedia style, that titles are likely hyperlinked;
- references must be identified by unique text-based identifiers and all reference usages must use the identifiers;
- for linked references in text (direct mentions that normally websites would use hyperlink anchors), the mentioning text should not be directly anchors but special style to contain one or more references at once; the text can be rendered with dashed grayish underline but can still be with solid underline when hovered; it should not be clickable but when hovered, a tooltip containing the references should appear.

It is likely possible that standard markup documents may be using soft text wraps instead of manual line breaks for file formatting, for the sake of ease of authoring. Then, it is suggested to enable soft wraps for the textual document files (but should it be enabled for all files with the designated file types or just the specific files in the specified directories?). It is worth noting that broken short lines may be more difficult to read as it fragments the flow of language, also it is harder to author.

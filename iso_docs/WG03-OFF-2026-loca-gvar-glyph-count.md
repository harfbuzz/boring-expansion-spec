# Proposed change to ISO/IEC 14496-22:2026 (Open Font Format): letting the 'LOCA' and 'GVAR' tables end early

**Committee:** ISO/IEC JTC 1/SC 29/WG 3

**Reference standard:** ISO/IEC 14496-22:2026, fifth edition, Open font format

**Status:** Draft contribution

**Date:** 26 December 2026

## Introduction

The 'LOCA' and 'GVAR' tables each have a glyph count of their own. That of
'LOCA' follows from the length of the table, and 'GVAR' has a glyphCount field.
A font can therefore already express that one of these tables covers only its
first glyphs. The current text does not let fonts make use of this, because it
requires both counts to be equal to numGlyphs in the 'MAXP' table.

The proposed changes lift this requirement, so that what the formats can
already express also works. Either table can end after the last glyph that it
has data for. A glyph after the end of 'LOCA' has no outline, and a glyph after
the end of 'GVAR' has no variation data. Both cases exist today, as entries of
length zero, and are processed in the same way.

Fonts benefit when many of their glyphs have no outline in the 'GLYF' table,
for example because the 'VARC' table describes them. With such glyphs at the
end of the glyph order, 'LOCA' and 'GVAR' no longer spend up to eight bytes on
each of them. The CharStringINDEX of the 'CFF2' table already has this freedom
in fonts with a 'VARC' table (5.3.3.10.2), and the 'HMTX' table can already
contain fewer LongHorMetric records than there are glyphs (5.1.11).

The formats of the tables do not change. All fonts that conform to the current
text continue to conform, with the same meaning. The 'loca' and 'gvar' tables
are not affected.

All subclause references below refer to ISO/IEC 14496-22:2026.

## 1. Number of glyphs in the 'LOCA' table

In subclause **5.2.9, LOCA—Index to location**, in the paragraph beginning
“Offsets shall be in ascending order”, replace the last two sentences,
beginning “To compute the length of the last glyph description”, with:

> To compute the length of the last glyph description, there is an extra entry
> in the offsets array after the entry for the last glyph that the table covers.
> Thus, the number of elements in the offsets array is glyphCount + 1, where
> glyphCount is the number of glyphs that the table covers.

After that paragraph, insert:

> The value of glyphCount follows from the length of the LOCA table: it is the
> number of offsets in the table, minus one. It can be any number up to the
> number of glyphs in the font, which is the numGlyphs value in the MAXP table.
> The table can thus end after the last glyph that has an outline or
> instructions. A glyph whose ID is greater than or equal to glyphCount is
> processed in the same way as a glyph whose description has a length of zero.

In the paragraph beginning “By definition, index zero points to”, replace “if a
glyph has no outline or instructions” with:

> if a glyph that the table covers has no outline or instructions

In the tables for the **short version** and the **long version**, replace
“offsets[numGlyphs + 1]” with “offsets[glyphCount + 1]”, and delete the
sentence “The value for numGlyphs is from the MAXP table.”

In subclause **5.2.8.1, Table structure**, after the sentence beginning “The
number of entries of the 'GLYF' table is equal to”, insert:

> This number can be less than the number of glyphs in the font (see 5.2.9).

## 2. Number of glyphs in the 'GVAR' table

In subclause **7.3.9.1, Glyph variations table format**, in the paragraph
beginning “Each glyph variation data table provides variation data for a
particular glyph”, replace “There is one offset corresponding to each glyph ID,
plus one extra offset” with:

> There is one offset corresponding to each glyph ID less than the glyphCount
> value in the header, plus one extra offset

At the end of the same paragraph, add:

> The same applies to a glyph whose ID is greater than or equal to glyphCount.

In subclause **7.3.9.1.1, GVAR header**, replace the description of glyphCount
with:

> The number of glyphs that this table covers. It can be any number up to the
> numGlyphs value in the MAXP table, and it can differ from the number of
> glyphs that the LOCA table covers.

## 3. Related descriptions

In subclause **5.1.12, MAXP—Maximum Profile, for 24-bit fonts**, in the
descriptions of numGlyphs in the tables for **Version 0.5** and **Version
1.0**, replace the sentence “This is the number of glyphs in the GLYF table, if
any.” with:

> The GLYF table, if any, can contain fewer glyphs (see 5.2.9).

In subclause **5.1.6, maxp—Maximum profile**, in the description of numGlyphs
in the table for **Version 1.0**, replace “the number of glyphs in the GLYF
table is determined by the “numGlyphs” value in the ‘MAXP’ table” with:

> the number of glyphs in the GLYF table is determined by the length of the
> LOCA table (5.2.9)

In subclause **5.1.11, HMTX—Horizontal metrics**, in the paragraph beginning
“If numberOfHMetrics is less than the total number of glyphs in the 'GLYF'
table”, replace “the total number of glyphs in the 'GLYF' table” with:

> the total number of glyphs in the font

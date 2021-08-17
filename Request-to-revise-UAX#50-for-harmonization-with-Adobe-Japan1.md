Some flowery words here.

## U+2016 DOUBLE VERTICAL LINE

Current status in UAX#50: This character is classified as U.

Behaviors of current applications: InDesign rotates this character without using the vert feature of OpenType.  Browsers exhibit different behaviors depending on the combination of a browser and font.

What is intended by this character: According to an editorial guideline book XXXX, this character is used as a delimiter

Proposal: We propose to revise UAX#50 by modifying the classification of this character from U to R or Tr.  

Rationale: Since this character is used as a delimiter, the upright glyph is more appropriate than the rotated glyph.

## U+2702 Scissors

Current status in UAX#50: This character is classified as U.

Behaviors of current applications:  InDesign rotates this character.　Browsers exhibit different behaviors depending on the combination of a browser and font, but the character orientation appears to be always identical to that of U+2016

What is intended by this character: This character is similar to an emoji.  

Proposal: We propose to revise UAX#50 by modifying the classification of this character from U to R or Tr.  

Rationale: UAX#50 classifies this character as U.  This makes sense, since other emojis are not rotated.  Meanwhile, the AJ1 template specifies the vert feature for obtaining a rotate glyph.  Unfortunately, changing the AJ1 template and modifying existing fonts causes too many interoperability problems while advantages of consistency with other emoji characters are trivial. 

## U+FF1B FULLWIDTH SEMICOLON

Current application compatibility: InDesign upright. Most browsers are upright, with the exception of Firefox. The exception is Firefox, which rotates regardless of the font.
→ Still without vert. Accept upright (UAX50: Tr→U or Tu)

## U+3030 WAVY DASH
Current application compatibility: InDesign upright. Browsers are mostly rotated. The exception is Chrome, which is upright regardless of font.
→ Rotate regardless of font by changing UAX50 to Tr→R. Or leave it unvert and accept upright.

For "characters for which proportional glyphs are desired", the rotation is done by the application, so the font does not need to support it.

In the long term, characters for which proportional glyphs are desired will be shifted to proportional.
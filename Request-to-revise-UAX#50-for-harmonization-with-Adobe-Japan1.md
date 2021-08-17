Some flowery words here.

## U+2016 DOUBLE VERTICAL LINE

Current status in UAX#50: This character is classified as U.

What is intended by this character: According to an editorial guideline book XXXX, this character is used as a delimiter.

Behaviors of current applications: InDesign rotates this character without using the vert feature of OpenType.  Browsers exhibit different behaviors depending on the combination of a browser and font.

Proposal: We propose to revise UAX#50 by modifying the classification of this character from U to R or Tr.  

Rationale: Since this character is used as a delimiter, the upright glyph is more appropriate than the rotated glyph.

## U+2702 Scissors

Current status in UAX#50: This character is classified as U.

What is intended by this character: This character is a pictogram, and is thus similar to emoji characters.  

Behaviors of current applications:  InDesign rotates this character.　Browsers exhibit different behaviors depending on the combination of a browser and font, but the character orientation appears to be always identical to that of U+2016

Proposal: We propose to revise UAX#50 by modifying the classification of this character from U to R or Tr.  

Rationale: The current classification U makes sense, since other emojis are not rotated.  Meanwhile, the AJ1 template specifies the vert feature for obtaining a rotate glyph.  Unfortunately, changing the AJ1 template and modifying existing fonts causes too many interoperability problems while advantages of consistency with other emoji characters are trivial. 

## U+FF1B FULLWIDTH SEMICOLON

Current status in UAX#50: This character is classified as Tr.

What is intended by this character: This character is a full-width version of the semicolon character.  Note that U+FF1A FULLWIDTH COLON is classified as 

Behaviors of current applications: InDesign uses the upright glyph.  Most browsers also provides the upright glyph with the exception of Firefox, which exception which rotates this character no matter which font is used.

Proposal: We propose to revise UAX#50 by modifying the classification of this character from TR to U or Tu. 

Rationale: The current classification U makes sense, since U+FF1A FULLWIDTH COLON is also classified as U.  Meanwhile, the AJ1 template does not specify the vert feature.  Unfortunately, changing the AJ1 template and modifying existing fonts causes too many interoperability problems while advantages of consistency with U+FF1A FULLWIDTH COLON are trivial. 


## U+3030 WAVY DASH
Current application compatibility: InDesign upright. Browsers are mostly rotated. The exception is Chrome, which is upright regardless of font.
→ Rotate regardless of font by changing UAX50 to Tr→R. Or leave it unvert and accept upright.

For "characters for which proportional glyphs are desired", the rotation is done by the application, so the font does not need to support it.

In the long term, characters for which proportional glyphs are desired will be shifted to proportional.
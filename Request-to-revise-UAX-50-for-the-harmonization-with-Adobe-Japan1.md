Some flowery words here.

## U+2016 DOUBLE VERTICAL LINE

Current status in UAX#50: This character is classified as U.

Current status in the AJ1 template: cmapped to 666, which is mapped to 7895 (rotated glyph) by 'vert'.

What is intended by this character: According to a dictionary entitled "[Usage Dictionary of punctuation, symbols and signs](https://www.shogakukan.co.jp/books/09504176)" (in Japanese), this character is used as a delimiter.

Behaviors of current applications: InDesign rotates this character without using the vert feature of OpenType.  Browsers exhibit different behaviors depending on the combination of a browser and font.

Proposal: We propose to modify the classification of this character from U to R or Tr.  

Rationale: Since this character is used as a delimiter, the upright glyph is more appropriate than the rotated glyph.

## U+2702 SCISSORS

Current status in UAX#50: This character is classified as U.

Current status in the AJ1 template: cmapped to 12176, which is mapped to  12178 (rotated glyph) by 'vert'.

What is intended by this character: This character is a pictogram, and is thus similar to emoji characters.  

Behaviors of current applications:  InDesign rotates this character.　Browsers exhibit different behaviors depending on the combination of a browser and font, but the character orientation appears to be always identical to that of U+2016

Proposal: We propose to modify the classification of this character from U to R or Tr.  

Rationale: The current classification U makes sense, since other emoji characters are not rotated.  Meanwhile, the AJ1 template specifies the vert feature for obtaining a rotated glyph.  Unfortunately, changing the AJ1 template and modifying existing fonts causes too many interoperability problems while advantages of consistency with other emoji characters are insignificant. 

## U+FF1B FULLWIDTH SEMICOLON

Current status in UAX#50: This character is classified as Tr.

Current status in the AJ1 template: cmapped to 640, which is not mapped by 'vert' 

What is intended by this character: This character is a full-width version of the semicolon character.  Note that U+FF1A FULLWIDTH COLON is classified as　Tr. 

Behaviors of current applications: InDesign uses the upright glyph.  Most browsers also provides the upright glyph with the exception of Firefox, which  rotates this character no matter which font is used.

Proposal: We propose to modify the classification of this character from Tr to U or Tu. 

Rationale: The current classification Tr makes sense, since U+FF1A FULLWIDTH COLON is also classified as Tr.  Meanwhile, the AJ1 template does not specify the vert feature.  Unfortunately, changing the AJ1 template and modifying existing fonts causes too many interoperability problems while advantages of consistency with U+FF1A FULLWIDTH COLON are insignificant. 


## U+3030 WAVY DASH

Current status in UAX#50: This character is classified as Tr.

Current status in the AJ1 template: cmapped to 12218, which is not mapped by 'vert' 

What is intended by this character: ???

Behaviors of current applications: InDesign provides the upright glyph. Most browsers provide the rotated glyph with the exception of Chrome, which provides the upright glyph no matter which font is used.

Proposal: We propose to modify the classification of this character from Tr to R. 

Rationale: ????

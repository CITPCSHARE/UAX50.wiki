

How to make minimal changes to UAX50 or minimal deviations from UAX50 so that no changes related to vert are needed and no response is required

## U+2016 twin columns, DOUBLE VERTICAL LINE 
Current application compatibility: InDesign rotates without using vert. Browsers are complicated and disjointed by browser and font combinations
→ Track rotation without font change (UAX50: U→R or Tr)

## U+2702 Scissors

Current application compatibility: InDesign rotates?　Complicated and disjointed by browser and font combination, but identical to U+2016 direction
→ Track rotation without font change. Originally, upright was preferred, but now it is accepted as legacy (UAX50: U→R or Tr). Or, to allow for confusion due to the transition, remove the vert and make this character upright.

## U+FF1B Full-width semicolon, FULLWIDTH SEMICOLON

Current application compatibility: InDesign upright. Most browsers are upright, with the exception of Firefox. The exception is Firefox, which rotates regardless of the font.
→ Still without vert. Accept upright (UAX50: Tr→U or Tu)

## U+3030 WAVY DASH
Current application compatibility: InDesign upright. Browsers are mostly rotated. The exception is Chrome, which is upright regardless of font.
→ Rotate regardless of font by changing UAX50 to Tr→R. Or leave it unvert and accept upright.

For "characters for which proportional glyphs are desired", the rotation is done by the application, so the font does not need to support it.

In the long term, characters for which proportional glyphs are desired will be shifted to proportional.
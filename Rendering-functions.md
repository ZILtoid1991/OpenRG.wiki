## Legend:

T = Template for either 8, 16, or 32 bit sources

## Composing:

* void RG_BitBLT_T(RG_Framebuffer* dest, int x, int y, RG_Bitmap_T* src, int beginLine, int numOfLines, int length)

Blits the given area of src onto dest with the given parameters. x, y: the coordinates where the bitmap has to be placed, relative to the displayArea; beginLine: the first line of the operation; numOfLines: the number of lines has to be done after the first one; length: the number of pixels.

* void RG_AlphaBlending(RG_Framebuffer* dest, int x, int y, RG_Bitmap_T* src, int beginLine, int numOfLines, int length)

Alpha blends src onto dest with the given parameters. Parameters are the same of the previous one for easy interchangeability.

* void RG_CopyArea(RG_Framebuffer* dest, int x, int y, RG_Bitmap_T* src, int beginLine, int numOfLines, int length)

Copies src onto dest with the given parameters. Parameters are the same of the previous one for easy interchangeability.

* void RG_BitBLT_Ts_Td(RG_Bitmap_Td* dest, int x, int y, RG_Bitmap_Ts* src, int beginLine, int numOfLines, int length)

Blits the given area of src onto dest with the given parameters. Td either has to be the same as Ts or 32.
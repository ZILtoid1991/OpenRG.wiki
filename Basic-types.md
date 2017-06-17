## struct RG_Bitmap_4, RG_Bitmap_8, RG_Bitmap_16, and RG_Bitmap_32

Stores pixel data, top-left corner relative.

* uint width, height

Sizes of the bitmap.

* void* data

Pointer to the main data.

* void* clut (8 and 16 only)

Pointer to the palette.

* int resize(uint width, uint height)

If the bitmap can be resized with the given parameters, then it proceeds to do that and returns 0, otherwise it returns an error value.

* void write(uint x, uint y, T color)

Writes to the bitmap. Slow, use RG methods for quick access and hardware acceleration.

## struct RG_Framebuffer

Stores framebuffer information alongside the 32bit output. (non 32bit outputs only supported in the embedded version)

* RG_Bitmap_8* buffer

Stores the pixel data of the framebuffer alongside the whole size of the buffer.

* void* clut

Stores a main palette, can be accessed by other bitmaps via pointers.

* uint displayWidth, displayHeight

Stores the sizes of the displayed area (smaller or equal of the buffer).

* uint displayX, displayY

Stores the position where the current display area begins.

## struct RG_Coordinate_Box

Stores the coordinates of a box object.

* int left, top, right, bottom

* RG_Coordinate_Poly toPoly()

## struct RG_Coordinate_Poly

Stores the coordinates of a quad polygon object.

* int topleftX, topleftY, toprightX, toprightY, bottomleftX, bottomleftY, bottomrightX, bottomrightY

* RG_Coordinate_Box getClosingBox()
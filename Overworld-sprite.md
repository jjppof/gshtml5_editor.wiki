### 08300000 = Sprite Table/Data
- BYTE - Sprite width
- BYTE - Sprite height
- SHORT - Image scale.  A value of 0x0100 is 100%, 0x0200 is 200%, and 0x0080 is 50% (In hex 0x080 is half of 0x100).
- BYTE - Number of directions the sprites have (Party members have 5, NPCs have 3, battle sprites have 2, e.t.c.  Sometimes this value is different to represent that some of the directions are mirrored compared to how they usually are)
- BYTE - Number of animations
- BYTE - X offset
- BYTE - Y offset
- BYTE - Unknown
- BYTE - Collision Radius
- BYTE - Compression format
- BYTE - Unused (Version 0.4+ of the editor uses this space to store the number of sprites)
- WORD - Pointer to a collection of pointers to the graphical sprite data
- WORD - Pointer to a collection of pointers to the animation data

![](https://raw.githubusercontent.com/jjppof/goldensun_extractor/master/help/header.png)

Sala: _"So basically, how spriting and animation work is by setting up a list of sprites to work from (using the highlighted bit as a starting point for this list), and then referencing each frame via ID in animation data._

_This means that the address in a sprite's table will point to the first frame (which is also referenced as a pointer), with IDs in an animation telling it which pointers to grab._

_For example, if an object has 3 sprites for a walking animation (IDs 3-5) and these come after 3 frames for a casting animation (IDs 0-2), then the animation might look something like this:_

_Frame 3 (0.5 seconds) -> Frame 4 (0.5 seconds) -> Frame 5 (0.5 seconds) -> Loop_

_While for the casting animation, you may have this:_

_Frame 0 (0.6 seconds) -> Frame 1 (0.2 seconds) -> Frame 2 (1 second) -> End_

_Even if the walk animation is #1 and cast is #2. That way you can have frames out of order. Sprite rotations can further influence which frames are grabbed, but these tend to be consistent across sprites because of how the sprite/frame list is normally organized."_

First pointer content of collection of pointers to the graphical sprite data of first isaac sprite.

![](https://raw.githubusercontent.com/jjppof/goldensun_extractor/master/help/first_isaac.png)

Decompressing this data will result in an array of pixels containing the indexes (0-255) of the pallete. From the index, is possible to get the color, then you have an array of colors to assemble the bitmap image.

![](https://raw.githubusercontent.com/jjppof/goldensun_extractor/master/help/pallete_index.png)

### Overworld sprites use this pallete:

![](https://raw.githubusercontent.com/jjppof/goldensun_extractor/master/help/atrius_pallete.jpg)

### Color Format:

All colors (both paletted and bitmapped) are represented as a 16 bit value, using 5 bits for red, green, and blue, and ignoring bit 15. In the case of paletted memory, pixels in an image are represented as 8 bit or 4 bit indices into the palette RAM starting at 0x5000000 for backgrounds and 0x5000200 for sprites. Each palette is a table consisiting of 256 16-bit color entries. In the case of the bitmapped backgrounds in modes 3 and 4, pixels are represented as the 16-bit color values themselves.

![](https://raw.githubusercontent.com/jjppof/goldensun_extractor/master/help/color_format.png)

### Checking color format in VBA:

![](https://raw.githubusercontent.com/jjppof/goldensun_extractor/master/help/color_check.jpg)





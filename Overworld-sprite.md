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

### Decompression algorithm used in GSTLA editor:

```javascript
//read_sprite(file,pos,palette,width,height,compression value, pal swap)
//argument0 = file
//argument1 = pos
//argument2 = palette
//argument3 = width
//...
//Example of 'pos' could be 0x08‭319126‬ (the initial pointer of the sprite data)
var pixelcount, file, maxpixelcount, dx, dy, byte, pal, pos, pos2, pos3, surface, i, a, b, c, d, list, list2, pal_swap;

if (global.sprites_usesurface)
{
 surface=surface_create(argument3,argument4+1)
 surface_set_target(surface)
 draw_clear_alpha(c_white,0)
}
else
{ draw_clear(c_white); }

if argument5=1
{
 file=decompress(argument0,argument1);
 if file!=''
 { argument0=file_bin_open(file,0); argument1=0; }
 else
 {
  if (!global.sprites_usesurface)
  { surface=sprite_create_from_screen(0,0,argument3,argument4+1,1,0,0,0); }
  return surface
 }
}

pos=file_bin_position(argument0)

for (i=0; i<224; i+=1)
{ pal_swap[i]=i; }

if (argument6!=0)
{
 if argument6>6
 {
  if (argument6==7 || argument6==8)
  {
   for (i=0; i<224; i+=1)
   { pal_swap[i]=15; argument6=0; }
  }
  else if (argument6==13 || argument6=15)
  {
   for (i=0; i<224; i+=1)
   { pal_swap[i]=0; argument6=0; }
  }
  else if (argument6==14)
  {
   for (i=0; i<224; i+=1)
   { pal_swap[i]=1; argument6=0; }
  }
  else
  { argument6-=2 }
 }
 if argument6!=0
 {
  i=READU32(global.file,global.filetable+$C)
  file_bin_seek(global.file,(i+$2A8+argument6*$100-$F0*(global.version==0))&$1FFFFFF)
  for (i=0; i<224; i+=1)
  { pal_swap[i]=file_bin_read_byte(global.file) }
 }
}
pixelcount=0; maxpixelcount=argument3*argument4


file_bin_seek(argument0,argument1&$1FFFFFF)
jump=0;
if argument5==3
{ jump=file_bin_read_byte(argument0)+(file_bin_read_byte(argument0)<<8); }

list=ds_list_create()
if jump!=2
{
 do
 {
  byte=file_bin_read_byte(argument0)
  pixelcount+=max((byte-223),1)
  ds_list_add(list,byte)
 }
 until (ds_list_size(list)>=jump-2 and jump!=0) or pixelcount>=maxpixelcount
}

list2=ds_list_create()

draw_clear(c_white)
draw_primitive_begin(pr_pointlist)
dx=0; dy=0; i=0; b=0; c=0; pos2=-1; pixelcount=0;
do
{
 if jump!=0
 {
  while ds_list_size(list2)=0
  {
   byte=file_bin_read_byte(argument0)
   a=0
   repeat (8)
   {
    if (byte&(1<<a))
    { c+=1; }
    else
    { ds_list_add(list2,c); c=0; }
    a+=1
   }
   d=ds_list_find_value(list2,0); b=0;
  }
  if pos2=-1
  {
   if b=d
   {
    a=file_bin_read_byte(argument0)
    b=file_bin_read_byte(argument0)
    b+=(a&15)<<8
    d=(a>>4)
    if (d=0)
    { d=file_bin_read_byte(argument0)+18; }
    else
    { d+=2; }
    pos2=file_bin_position(argument0)
    file_bin_seek(argument0,(argument1&$1FFFFFF)-b+2)
    b=0;
   }
   else
   {
    if i>=ds_list_size(list)
    { byte=0; }
    else
    { byte=ds_list_find_value(list,i); } i+=1; b+=1;
   }
  }
  if pos2!=-1
  {
   byte=file_bin_read_byte(argument0)
   b+=1;
   if b=d
   {
    file_bin_seek(argument0,pos2)
    ds_list_delete(list2,0)
    d=ds_list_find_value(list2,0)
    b=0; pos2=-1;
   }
  }
 }
 else
 { byte=ds_list_find_value(list,i); i+=1; }
 
 if (byte<224)
 {
  draw_vertex_color(dx,dy,ds_list_find_value(argument2,pal_swap[byte]),(byte!=0));
 }
 
 dx+=max(byte-223,1)
 dy+=(dx div argument3)
 dx=(dx mod argument3)
 pixelcount+=1
 if (pixelcount mod 512)
 {
  draw_primitive_end()
  draw_primitive_begin(pr_pointlist)
 }
}
until (dy>=argument4 && argument5==1) || (byte=0 && argument5!=1)

draw_primitive_end()
if (global.sprites_usesurface)
{
 surface_reset_target();
 i=surface;
 surface=sprite_create_from_surface(surface,0,0,argument3,argument4+1,1,0,0,0)
 surface_free(i)
}
else
{ surface=sprite_create_from_screen(0,0,argument3,argument4+1,1,0,0,0); }

ds_list_destroy(list)
ds_list_destroy(list2)
file_bin_seek(argument0,pos)

if argument5=1
{
 file_bin_close(argument0)
 file_delete(file);
}

return surface
```
### C++ draft
```c++
#include <algorithm>
#include <vector>

//LOAD_BYTE and LOAD_SHORT advances on input buffer
std::vector<unsigned char> decompress_3(unsigned int pos, unsigned int width, unsigned int height) {
    unsigned int pixelcount = 0;
    int jump = 0;
    unsigned int maxpixelcount = width * height;
    std::vector<unsigned char> v;
    std::vector<unsigned char> v2;
    std::vector<unsigned char> output;
    unsigned char a, byte, d, b = 0, c = 0;
    unsigned int pos2 = -1, i = 0;
    jump |= LOAD_SHORT(pos);
    if (jump != 2) {
        do {
            byte = LOAD_BYTE(pos);
            pixelcount += std::max({byte - 223}, 1);
            v.push(byte);
        } while(!((v.size() >= jump - 2 && jump != 0) || pixelcount >= maxpixelcount));
    }
    pixelcount = 0;
    do {
        if (jump != 0) {
            while (v2.size() == 0) {
                byte = READ_BYTE(pos);
                a = 0;
                for (int i = 0; i < 8; ++i) {
                    if (byte & (1 <<a)) {
                        ++c;
                    } else {
                        v2.push(c);
                        c = 0;
                    }
                    ++a;
                }
                d = v2[0];
                b = 0;
            }
            if (pos2 == -1) {
                if (b == d) {
                    a = READ_BYTE(pos);
                    b = READ_BYTE(pos);
                    b += (a & 15) << 8;
                    d = a >> 4;
                    if (d == 0) {
                        d = READ_BYTE(pos) + 18;
                    } else {
                        d += 2;
                    }
                    pos2 = GET_RELATIVE_POSITION(pos);
                    SET_POSITION(pos - b + 2);
                    b = 0;
                } else {
                    if (i >= v.size()) {
                        byte = 0;
                    } else {
                        byte = v[i];
                    }
                    ++i;
                    ++b;
                }
            }
        } else {
            byte = v[i];
            ++i;
        }
        output.push(byte < 224 ? byte : 0);
        ++pixelcount;
    } while(pixelcount < maxpixelcount);
    return output;
}
```

Decompressing this data will result in an array of pixels containing the indexes (0-255) of the pallete. From the index, is possible to get the color, then you have an array of colors to assemble the bitmap image.

![](https://raw.githubusercontent.com/jjppof/goldensun_extractor/master/help/pallete_index.png)

### Overworld sprites use this pallete:

![](https://raw.githubusercontent.com/jjppof/goldensun_extractor/master/help/atrius_pallete.jpg)

### Color Format:

All colors (both paletted and bitmapped) are represented as a 16 bit value, using 5 bits for red, green, and blue, and ignoring bit 15. In the case of paletted memory, pixels in an image are represented as 8 bit or 4 bit indices into the palette RAM starting at 0x5000000 for backgrounds and 0x5000200 for sprites. Each palette is a table consisiting of 256 16-bit color entries. In the case of the bitmapped backgrounds in modes 3 and 4, pixels are represented as the 16-bit color values themselves.

![](https://raw.githubusercontent.com/jjppof/goldensun_extractor/master/help/color_format.png)

### Checking color format in VBA:

![](https://raw.githubusercontent.com/jjppof/goldensun_extractor/master/help/color_check.jpg)





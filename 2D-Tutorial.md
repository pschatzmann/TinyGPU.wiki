
## Overview

This tutorial explains the most important 2D concepts of TinyGPU: -
Surface - FrameBuffer - Sprite - Color formats (RGB565, BGR565, RGB666,
RGB888) - FrameBuffer sprite operations

------------------------------------------------------------------------

## Surface

A **Surface** is a 2D pixel buffer you can draw into.

### Example

``` cpp
Surface surface(width, height,FontRGB565);
surface.clear(color);
surface.drawPixel(x, y, color);
```

------------------------------------------------------------------------

## FrameBuffer

A **FrameBuffer** is a Surface that represents the display output.

### Example

``` cpp
FrameBuffer fb(width, height,FontRGB565);
fb.clear(color);
fb.drawSurface(surface);
fb.update();
```

------------------------------------------------------------------------

## Sprite

A **Sprite** is a reusable image.

### Example

``` cpp
Sprite sprite(width, height, FontRGB565);
surface.drawSprite(sprite, x, y);
```

------------------------------------------------------------------------

## Color Formats
Color formats define how an individual pixel is stored. It is a template parameter to the classes mentioned above where the default is RGB565.

so 
```C++
FrameBuffer fb
FrameBuffer<RGB565>fb
```
are identical and you can give any of the color format mentioned below as parameter if you want to work with other formats.

### RGB565

-   16-bit color
-   5R, 6G, 5B

### BGR565

-   Same as RGB565 but red/blue swapped

### RGB666

-   18-bit color (6 bits each channel)

### RGB888

-   24-bit color (8 bits each channel)

------------------------------------------------------------------------

## FrameBuffer Sprite Operations

### addSprite

``` cpp
auto id = framebuffer.addSprite(sprite, x, y);
```

### moveSprite

``` cpp
framebuffer.moveSprite(id, newX, newY);
```

### removeSprite

``` cpp
framebuffer.removeSprite(id);
```

### scaleSprite

``` cpp
framebuffer.scaleSprite(id, scaleX, scaleY);
```

------------------------------------------------------------------------

## Example Loop

``` cpp
auto id = fb.addSprite(player, 10, 10);

while (true) {
    fb.moveSprite(id, x, y);
    fb.update();
}
```

------------------------------------------------------------------------

## Summary

-   Surface = drawing buffer
-   FrameBuffer = Surface + sprite manager
-   Sprite = Surface (reusable image)
-   Color formats affect memory and quality
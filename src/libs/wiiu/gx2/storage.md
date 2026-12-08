## [GX2](../gx2.md) > Image Data

This page describes how image data is layed out in memory for [surface types](../gx2.md#gx2surfacedim) that are supported by GX2.

### Tiling
Pixels are stored in a non-standard order to improve the performance of the GPU. The different tile modes that are supported by GX2 are described [here](tiling.md).

### Multisampling
GX2 can use up to 8 samples per pixel.

Multisampling is only supported for 2D textures and 2D texture arrays. Multisampled textures also cannot have any mipmaps.

In linear textures, the image data first contains the complete texture data for the first sample, then the complete texture data for the second sample, and so on.

In tiled textures, the storage layout is complicated.

### Mipmaps
Mipmaps are not interleaved. The image data first contains the complete texture data for the first mipmap, then the complete mipmap data for the second mipmap, and so on. This is regardless of the surface dimensions and depth of the texture.

### Arrays
In the image data, a 2D array or cube map is stored in the same way as a 3D texture. The main difference is that the depth of a 3D texture is reduced along the mipmap chain, while it remains constant for 2D arrays and cube maps.


<style>
    .gob-pictures {
        display: flex;
        flex-wrap: wrap;
    }

    figure {
        text-align: center;
        margin: 10px;
    }

    img {
        height: 200px;
    }
</style>

On the Nintendo Switch and Nintendo Switch 2, NVN is the system library that provides and interface to the GPU, similar to [GX2](../wiiu/gx2.md) on the Wii U.

To optimize performance, textures are divided into blocks that are stored in a specific order so that the GPU can access the pixels in the most efficient way. The pixels within a block are also reordered.

The only tile mode that is supported by the Nintendo Switch is the [block linear tile mode](#block-linear-tiling) of the Nvidia Tegra GPU. This tile mode is described below.

## Groups of Bytes
Textures are divided into groups of bytes (GOBs). Every GOB is 8 pixels high, and 64 bytes wide. The width of a GOB in pixels depends on how many bytes are occupied per pixel. For example, when RGBA8 is used, every pixels occupies 4 bytes. Therefore, a GOB is 16x8 pixels when RGBA8 is used.

The pixels in a GOB are stored in a non-linear order. The following formula can be used to obtain the byte offset of a specific pixel in a GOB for the Nintendo Switch:

* \\(x_5y_2y_1x_4y_0x_3x_2x_1x_0\\)

For the Nintendo Switch 2, the formula is slightly different:

* \\(x_5y_2x_4y_1y_0x_3x_2x_1x_0\\)

In the above formulas, \\(x_i\\) refers to the \\(i\\)-th bit of the \\(x\\)-coordinate within the GOB in bytes, and \\(y_i\\) refers to the \\(i\\)-th bit of the \\(y\\)-coordinate within the GOB in pixels.

The Nintendo Switch formula is visualized in the following pictures for surface formats with 4 and 8 bytes per pixel. The value in each cell in the images below indicates the offset at which this cell is stored in the image data.

<div class="gob-pictures">
	<figure>
		<img src="nvn/gob_32bit.svg">
		<figcaption>4 bytes per element</figcaption>
	</figure>
	<figure>
		<img src="nvn/gob_64bit.svg">
		<figcaption>8 bytes per element</figcaption>
	</figure>
</div>

## Tiling
Multiple of GOBs are grouped together to form a block. The dimensions of such a block depend on the "packaged texture layout" that is passed to the NVN library.

If no packaged texture layout is specified, a default layout is computed as follows, for 2D textures:

1. Calculate \\(n = \lfloor h * 1.5 \rfloor\\)
2. Take the highest power of 2 that is at most \\(n\\) that spans at least 1 GOB and at most 16 GOBs.
3. This is the height of a block. The width and depth of a block are set to 1 GOB.

For 3D textures, the above calculation is applied on the depth instead. In that case, the width and height of a block are set to 1 GOB by default.

GOBs in a block and blocks in a texture are simply stored in linear order.

## References
* [https://gist.github.com/aboood40091/13e574c050a03b820b130452fb8fbaf2](https://gist.github.com/aboood40091/13e574c050a03b820b130452fb8fbaf2)
* [https://github.com/devkitPro/deko3d/blob/master/source/dk_image.cpp](https://github.com/devkitPro/deko3d/blob/master/source/dk_image.cpp)
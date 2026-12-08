## [GX2](../gx2.md) > Tiling

<style>
    .grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(min(100%, 200px), 1fr));
        gap: 10px;
    }

    .grid figure {
        width: 100%;
        display: block;
		margin: 0;
		text-align: center;
    }

	.grid figure img {
        width: 100%;
    }
</style>

Textures are divided into tiles that are stored in a specific order so that the GPU can access the pixels in the most efficient way. The pixels within a tile can also be reordered.

The tile mode of a texture defines how the tiles are ordered. This is quite complicated.

In GX2, the tile mode is based on internals of the AMD R700 GPU. Code that works with textures and is able to convert between tile modes can be found in AMD's open source [addrlib](https://github.com/decaf-emu/addrlib) library.

> **Note:** when a surface uses block compression, such as BC1, tiling treats each block as if it were a single pixel. On this page, an element is either a single pixel, or a block when block compression is used.

## Tile Mode List
The following table shows the tile modes that are available in GX2 and the corresponding addrlib mode:

| GX2 | Addrlib |
| --- | --- |
| [`GX2_TILE_MODE_DEFAULT`](#default-tile-mode) | Not applicable |
| [`GX2_TILE_MODE_LINEAR_ALIGNED`](#linear-aligned) | `ADDR_TM_LINEAR_ALIGNED` |
| [`GX2_TILE_MODE_TILED_1D_THIN1`](#tiled-1d-thin) | `ADDR_TM_1D_TILED_THIN1` |
| [`GX2_TILE_MODE_TILED_1D_THICK`](#tiled-1d-thick) | `ADDR_TM_1D_TILED_THICK` |
| [`GX2_TILE_MODE_TILED_2D_THIN1`](#tiled-2d-thin) | `ADDR_TM_2D_TILED_THIN1` |
| [`GX2_TILE_MODE_TILED_2D_THIN2`](#tiled-2d-thin) | `ADDR_TM_2D_TILED_THIN2` |
| [`GX2_TILE_MODE_TILED_2D_THIN4`](#tiled-2d-thin) | `ADDR_TM_2D_TILED_THIN4` |
| [`GX2_TILE_MODE_TILED_2D_THICK`](#tiled-2d-thick) | `ADDR_TM_2D_TILED_THICK` |
| [`GX2_TILE_MODE_TILED_2B_THIN1`](#tiled-2b-thin) | `ADDR_TM_2B_TILED_THIN1` |
| [`GX2_TILE_MODE_TILED_2B_THIN2`](#tiled-2b-thin) | `ADDR_TM_2B_TILED_THIN2` |
| [`GX2_TILE_MODE_TILED_2B_THIN4`](#tiled-2b-thin) | `ADDR_TM_2B_TILED_THIN4` |
| [`GX2_TILE_MODE_TILED_2B_THICK`](#tiled-2b-thick) | `ADDR_TM_2B_TILED_THICK` |
| [`GX2_TILE_MODE_TILED_3D_THIN1`](#tiled-3d3b-thinthick) | `ADDR_TM_3D_TILED_THIN1` |
| [`GX2_TILE_MODE_TILED_3D_THICK`](#tiled-3d3b-thinthick) | `ADDR_TM_3D_TILED_THICK` |
| [`GX2_TILE_MODE_TILED_3B_THIN1`](#tiled-3d3b-thinthick) | `ADDR_TM_3B_TILED_THIN1` |
| [`GX2_TILE_MODE_TILED_3B_THICK`](#tiled-3d3b-thinthick) | `ADDR_TM_3B_TILED_THICK` |
| [`GX2_TILE_MODE_LINEAR_SPECIAL`](#linear-special) | Unsupported |

These tile modes are further described in the following sections.

## Default Tile Mode
`GX2_TILE_MODE_DEFAULT` is not a real tile mode. Instead, it means that a default tile mode is chosen based on the dimension, usage flags and AA mode of the surface.

When `GX2_TILE_MODE_DEFAULT` is used, the tile mode of the surface is automatically updated when `GX2CalcSurfaceSizeAndAlignment` is called.

The following algorithm can be used to derive the default tile mode for a given surface:

```c
GX2TileMode default_tile_mode(GX2Surface *surface) {
	bool is_depth_buffer = surface->use & GX2_SURFACE_USE_DEPTH_BUFFER;
	bool is_color_buffer = surface->use & GX2_SURFACE_USE_COLOR_BUFFER;
	
	if (
        surface->dim == GX2_SURFACE_DIM_TEXTURE_1D &&
        surface->aa == GX2_AA_MODE_1X &&
        !is_depth_buffer
    ) {
		return GX2_TILE_MODE_LINEAR_ALIGNED;
	}
	
	if (surface->dim == GX2_SURFACE_DIM_TEXTURE_3D && !is_color_buffer) {
		return GX2_TILE_MODE_TILED_2D_THICK;
	}

	return GX2_TILE_MODE_TILED_2D_THIN1;
}
```

> **Note:** color buffers and depth buffers are only used at runtime. Textures that are stored in a file have `GX2_SURFACE_USE_TEXTURE` set instead. The tile mode of 2D textures is almost always `GX2_TILE_MODE_TILED_2D_THIN1`.

## Linear Special
The `GX2_TILE_MODE_LINEAR_SPECIAL` mode is not supported by the GPU. In this mode, textures are stored without tiling, and without padding between rows. This is how one would intuitively store an image, if performance were no concern.

## Linear Aligned
The `GX2_TILE_MODE_LINEAR_ALIGNED` mode also stores textures without tiling. However, the number of elements in each rows must be a multiple of 64, and the number of bytes in each row must be a multiple of 256. If the original image does not meet these requirements, additional elements are added to each row until the alignment requirements are met.

The image data must also be aligned to a multiple of 256 bytes in memory.

## Tiled 1D Thin
This tile mode divides the surface into groups of 8x8 elements, called micro tiles. The elements within each micro tile are reordered, depending on the bytes per element attribute of the surface format. If the original image does not contain a multiple of 8 elements in each direction, padding elements are added until its width and height are a multiple of 8.

The following pictures show the order in which the elements of a micro tile are stored in the image data. The value in each cell in the images below indicates the offset at which this cell is stored in the image data.

<div class="grid">
	<figure>
    	<img src="tiling/micro_tile_8bit.svg">
		<figcaption>1 byte per element</figcaption>
	</figure>
	<figure>
		<img src="tiling/micro_tile_16bit.svg">
		<figcaption>2 bytes per element</figcaption>
	</figure>
	<figure>
		<img src="tiling/micro_tile_32bit.svg">
		<figcaption>4 bytes per element</figcaption>
	</figure>
	<figure>
		<img src="tiling/micro_tile_64bit.svg">
		<figcaption>8 bytes per element</figcaption>
	</figure>
	<figure>
		<img src="tiling/micro_tile_128bit.svg">
		<figcaption>16 bytes per element</figcaption>
	</figure>
</div>

The following formulas can also be used to obtain the storage index from the element coordinates within a micro tile. Here, \\(x_0\\) refers to the least significant bit of the \\(x\\)-coordinate.

| BPE | Element index |
| --- | --- |
| 1 | \\(y_2 y_0 y_1 x_2 x_1 x_0\\) |
| 2 | \\(y_2 y_1 y_0 x_2 x_1 x_0\\) |
| 4 | \\(y_2 y_1 x_2 y_0 x_1 x_0\\) |
| 8 | \\(y_2 y_1 x_2 x_1 y_0 x_0\\) |
| 16 | \\(y_2 y_1 x_2 x_1 x_0 y_0\\) |

The micro tiles themselves are simply stored in consecutive order in the image data.

## Tiled 1D Thick
This tile mode is the same as [Tiled 1D Thin](#tiled-1d-thin), except it uses three-dimensional micro tiles. Each micro tile contains 8x8x4 pixels.

The pixels in each slice of the micro tile are ordered in the same way as for [Tiled 1D Thin](#tiled-1d-thin). The 4 slices of each micro tile are stored in consecutive order, right after each other.

For example, the image data starts with the micro tile at coordinates \\((0, 0, 0)\\) up to \\((7, 7, 3)\\). Next, it contains the micro tile at coordinates \\((8, 0, 0)\\) up to \\((15, 7, 3)\\). After all micro tiles in the first 4 slices of the texture are stored, the image data contains the micro tiles for \\(z\\)-coordinates 4 to 7, and so on.

> **Notes:**
> * Thick tile modes are designed for 3D surfaces.
> * When a mipmap has less than 3 slices, the mipmap is encoded with [`THIN1`](#tiled-1d-thin) instead.

## Tiled 2D Thin
This tile mode uses [Tiled 1D Thin](#tiled-1d-thin) to divide the texture into micro tiles.

Next, 8 streams are built. Every micro tile is assigned to a stream, depending on its coordinates in the texture. For a simple 2D texture, the following image shows how micro tiles are assigned to streams:

<img src="tiling/micro_tile_streams.svg" style="width: min(100%, 400px)">

The stream index is then XORed with the [swizzle value](../gx2.md#swizzle-options).

For 3D textures, the stream index is XORed with `(swizzle_value + 2 * z) % 8` instead, where `z` is the \\(z\\)-coordinate of the micro tile.

Then, the micro tiles are grouped into macro tiles. Every macro tile contains 8 micro tiles. The shape of each macro tile depends on the tile mode. The digit at the end of each tile mode name specifies the aspect ratio:

| Mode | Shape |
| --- | --- |
| `THIN1` | 4x2 micro tiles |
| `THIN2` | 2x4 micro tiles |
| `THIN4` | 1x8 micro tiles |

This is visualized in the following images:

<div class="grid">
	<figure>
    	<img src="tiling/macro_tile_thin1.svg">
		<figcaption>THIN1 (4 x 2)</figcaption>
	</figure>
	<figure>
    	<img src="tiling/macro_tile_thin2.svg">
		<figcaption>THIN2 (2 x 4)</figcaption>
	</figure>
	<figure>
    	<img src="tiling/macro_tile_thin4.svg">
		<figcaption>THIN4 (1 x 8)</figcaption>
	</figure>
</div>

Notice that, regardless of the shape, every micro tile in a macro tile belongs to a different stream. The macro tile shape merely determines the order in which the micro tiles are written into the stream. Macro tiles are written into the stream from left to right.

All streams are divided into chunks of 256 bytes, which are stored in the image data interleaved.

> **Note:** when less than a certain number of macro tiles fit in a mipmap, that mipmap is encoded with [Tiled 1D Thin](#tiled-1d-thin) instead. In the vertial direction, at least one macro tile must fit in the mipmap. In the horizontal direction, at least \\(n\\) macro tiles must fit, where \\(n\\) is `max(1, 256 / bytes_per_micro_tile)`.

## Tiled 2D Thick
This is the same as [Tiled 2D Thin](#tiled-2d-thin) except the micro tiles are constructed using [Tiled 1D Thick](#tiled-1d-thick). The size of each macro tile is 4x2x1 micro tiles.

> **Notes:**
> * Thick tile modes are designed for 3D surfaces.
> * When a mipmap has less than 3 slices, the mipmap is encoded with [`THIN1`](#tiled-2d-thin) instead.
> * If less than a certain number of micro tiles fit in a mipmap, the tile mode is changed to [Tiled 1D Thick](#tiled-1d-thick). The threshold is the same as for [Tiled 2D Thin](#tiled-2d-thin).

## Tiled 2B Thin
This tile mode is similar to [Tiled 2D Thin](#tiled-2d-thin). However, an addition XOR mask is applied to the stream index. This mask depends on various factors.

TODO: investigate the details by reading the addrlib source code and document it.

> **Note:** Tiled 2B Thin is only used in the base image and not in mipmaps. Mipmaps are encoded with [Tiled 2D Thin](#tiled-2d-thin) instead.

## Tiled 2B Thick
This is the same as [Tiled 2B Thin](#tiled-2b-thin) except the micro tiles are constructed using [Tiled 1D Thick](#tiled-1d-thick). The size of each macro tile is 4x2x1 micro tiles.

> **Notes:**
> * Thick tile modes are designed for 3D surfaces.
> * When a mipmap has less than 3 slices, the mipmap is encoded with [`THIN1`](#tiled-2d-thin) instead.
> * If less than a certain number of micro tiles fit in a mipmap, the tile mode is changed to [Tiled 1D Thick](#tiled-1d-thick). The threshold is the same as for [Tiled 2D Thin](#tiled-2d-thin).
> * Tiled 2B Thick is only used in the base image and not in mipmaps. Mipmaps are encoded with [Tiled 2D Thick](#tiled-2d-thick) instead.

## Tiled 3D/3B Thin/Thick
These tile modes are the same as the 2D/2B tile modes. The only difference is that the \\(z\\)-coordinate of the micro tile is added to the swizzle value directly, instead of being multiplied by 2 first.

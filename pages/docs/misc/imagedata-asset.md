# ImageData Asset

The *image data asset* references an image file (png, jpg, etc). However, contrary to a [texture](../graphics/textures/textures-overview.md), an *image data* resource is **not used for rendering**, but instead is available to be sampled on the CPU. That means, it simply represents two-dimensional data with 4 floating point channels.

For example the [heightfield component](../terrain/heightfield-component.md) uses an image data asset to determine the height of each vertex by reading it from an image file.

## Precision

Images with more than 8 bits per channel keep their precision. For heightmaps, prefer such a source image, since the 256 distinct values of an 8 bit image can show up as visible steps in the terrain. Suitable file formats are 16 bit PNG and EXR.

> **Note:**
>
> 16 bit PNG files only keep their precision when the asset is transformed on Windows. On Linux they are read with 8 bits per channel, use EXR there instead.

## See Also

* [Textures](../graphics/textures/textures-overview.md)
* [Heightfield Component](../terrain/heightfield-component.md)

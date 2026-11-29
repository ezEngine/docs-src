# Texture 2D Asset

The *Texture 2D* asset is the most common texture type. It is created from one or several image files, and is typically referenced by [materials](../../materials/materials-overview.md), [sprites](../sprite-component.md) and UI. Image files are converted into an optimized format during the [asset transform](../../assets/assets-overview.md). See the [textures overview](textures-overview.md) for how to import texture assets and how the preview works.

## Asset Properties

**Usage:** Tells the texture converter what type of data the texture represents. This affects what [color space](../../appendix/color-spaces.md) will be used, ie. whether the format uses *sRGB* or *Linear* encoding. If your color texture ends up using the incorrect color space (e.g. *Linear* when it should be *sRGB*) you will typically notice that the texture appears too bright and washed out.

* **Auto:** In this mode the converter will guess the *usage*, utilizing file name heuristics, the source file format and sometimes even the content. If your file names use suffixes like `_D`, `_Normal`, etc. this can work pretty well.
* **Color:** Use this for textures that represent color. For example diffuse textures, skyboxes and emissive color textures.
* **Linear:** Use this for textures that represent 'data' that is not directly a color. For example *roughness*, *metallic*, *ao* and *specular* maps.
* **HDR:** For textures that contain *high dynamic range* data. Since HDR data requires special file formats, *Auto* mode can detect this reliably.
* **Normal Map:** For textures that represent normal maps.
* **Normal Map (Inverted):** For normal maps that use a different convention for the direction vectors.
* **Bump Map:** For greyscale textures that represent height values, which should be converted to a normal map.
* **Conemap:** For height maps (red channel, white = top) that are used for [parallax mapping](../../materials/materials-overview.md#parallax-mapping). The output stores the height in the red channel and the relaxed cone ratio in the green channel. Computing the cone ratios is expensive, it takes seconds for a 512x512 texture and can take minutes for 2048x2048, depending on the content. Only supported for 2D textures. With *Strong Compression* the result uses BC5 compression, otherwise it is stored uncompressed, since the cone ratios are sensitive to compression errors.
* **Conemap (Fast):** Same output as *Conemap*, but the cone ratios are computed with a faster, more conservative test. It can be up to 10x faster, but the cones are narrower, especially for noisy height maps. Narrower cones need more steps in the shader for the same quality.

**Mipmaps:** This property allows you to choose whether the texture should have *mipmaps* and what algorithm to use for generating them. Unless you have a very special use case, mipmaps should always be enabled. The *Kaiser* filter usually gives slightly better results than the *Linear* filter.

**PreserveAlphaCoverage, AlphaThreshold:** When you want to use a texture for vegetation, where the alpha channel is used to define transparent areas, then using this feature can improve how the vegetation looks when it is far away. The smaller a mipmap becomes, the more it represents the *average* color of the original texture. The same is true for the alpha channel. The problem then is, that if a vegetation texture is mostly transparent, the lower mipmaps will become more and more transparent. In practice that means the further you are away from a plant, the more transparent it becomes. For example all the leaves in a tree may disappear. If, on the other hand, the texture is mostly opaque, the lower mipmaps would become more and more opaque, so tree would appear much thicker when far away. *PreserveAlphaCoverage* can improve this, by making sure that the percentage of pixels with a value below and above *AlphaThreshold* stays the same throughout all mip levels. Thus, if the leaves of a tree are 70% transparent in the original texture, even when viewed from far away about 70% of its pixels will be transparent and not more. For this to work, the *AlphaThreshold* that will be used by the shader to discard pixels has to be known exactly and may not differ when the texture is used later. Computing the alpha coverage takes more time. Unless you are trying to solve the problem described above, keep this option disabled.

**Compression:** Specifies how strong the texture should be compressed. Depending on *Usage* and whether an alpha channel is present, this determines which exact file format will be used (printed in the lower left corner of the viewport). Note that for some combinations there may be no difference between *medium* and *strong* compression. Don't choose *Uncompressed* unless you actually notice compression artifacts. Texture compression saves significant amount of memory (usually a 4:1 compression, sometimes even 8:1) and has no performance overhead during rendering. The only downside is, that it takes longer to transform compressed texture assets.

**Downscale Steps:** How often the resolution of the input images is halved during the transform, from `0` to `4`. For example, with a value of `2` a 2048x2048 input becomes a 512x512 texture. Use this for data that doesn't need the full resolution of the source image, to save memory and disk space without having to edit the source file. The longer side of the result is never reduced below 16 pixels, and the aspect ratio is kept.

**DilateColor:** For textures with an alpha mask. Will *dilate* (smear) the color channel outwards everywhere where the alpha channel is zero. Useful for example for vegetation textures, where the alpha channel defines a cutout mask. If the color channel does not contain some average color in the transparent areas, but something different, usually black, this unwanted color will *bleed* into the opaque areas in the lower mipmaps. As a result, masked objects appear to have a black edge. To fix this, either author your source textures to have a representative color in the transparent areas, or enable this option to automatically generate it. Note that this option makes texture transform slower.

The image below shows the difference of a texture that is completely black in the transparent areas, versus the same texture, using color dilation. Notice how there is a black edge around the plant in the left image.

![Color Dilation](../media/texture-dilation.jpg)

**Flip Horizontal:** For textures that are stored upside down.

**HdrExposureBias:** For textures that have the *HDR Usage*. Allows you to scale the brightness.

**Filtering:** Specifies with which *filter method* the texture is sampled during rendering. If you select one of the *Fixed* modes, it will be filtered exactly with that mode. Mostly useful, if you want to use *Nearest* filtering, for artistic reasons. Using one of the other modes (*Low Quality* / *Default Quality* / *High Quality*) the texture will use a filtering mode that is decided at runtime. For example, if the *default* sampling mode is set to *Anisotropic 2x*, then *High Quality* will result in *Anisotropic 4x* (one mode higher) and *Low Quality* will be result in *Trilinear* sampling (one mode lower). *Lowest* and *Highest* will use two modes lower/higher, though *Nearest* filtering will never be used.

> **Note**
>
> The default texture filtering mode is controlled by the [CVar](../../debugging/cvars.md) `Rendering.TextureQuality`. Changing its value takes effect immediately on all textures.

**AddressMode:** Specifies whether a texture will be repeated when the texture coordinates used to sample the texture are outside the `[0; 1]` range. The 3D preview shows the effect of this property after you transform the asset.

**Channel Mapping:** This option allows you to choose which channels the texture will have, and from which files to take the data for each channel. `RGB(A) - Single Input` is the most common choice, but you can also combine multiple textures, e.g. take the color from one input file and the alpha channel from another.

**Input N:** Depending on the chosen *channel mapping* you need to specify one to four input textures.

**IsArrayTexture:** When enabled, the texture is created as a 2D texture array. Instead of using the *Channel Mapping* and *Input* properties, you specify an explicit list of images via *ArraySlices*. The texture will contain one array slice per image. All images are scaled to the resolution of the first image in the list. The 3D preview shows all slices layered behind each other.

**ArraySlices:** Only available when *IsArrayTexture* is enabled. The list of images to include as slices in the texture array. Images are processed using the same *Usage*, *Mipmaps*, *Compression* and *Filtering* settings as a regular 2D texture.

## See Also

* [Textures](textures-overview.md)
* [Materials](../../materials/materials-overview.md)
* [Color Spaces](../../appendix/color-spaces.md)
* [TexConv](../../tools/texconv.md)

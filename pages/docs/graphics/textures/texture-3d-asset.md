# Texture 3D Asset

A *Texture 3D* asset holds volume data, for instance a color grading lookup table (LUT) for the [Tonemap pass](../render-pipeline/render-pipeline-passes.md#tonemap-pass), or density data for volumetric effects. Materials can reference 3D textures through `Texture3D` parameters (see [MATERIALPARAMETER](../shaders/shader-material-sections.md#materialparameter)).

![Texture3D](../media/texture3d.jpg)

## Input Files

`.dds` and `.cube` files can be [imported](../../assets/import-assets.md) as 3D textures:

* **DDS:** Either a genuine volume texture, or a 2D image with the slices placed side by side horizontally. In the latter case the depth is the image width divided by its height, so a 256x16 image becomes a 16x16x16 volume. Both the height and the resulting depth must be powers of two.
* **CUBE:** Adobe CUBE color lookup tables, as exported by many color grading tools. Only 3D LUTs are supported, files with `LUT_1D_SIZE` fail to transform. `LUT_3D_SIZE` must be between 2 and 256. The values are used as stored in the file, `DOMAIN_MIN` and `DOMAIN_MAX` are not applied.

The texture only gets as many channels as the input file has, so a single channel volume stays single channel.

Genuine volume inputs (CUBE files and 3D DDS files) keep their original resolution. The maximum resolution of the [asset profile](../../assets/asset-profiles.md) is not applied to them.

## Asset Properties

The properties *Mipmaps*, *Compression*, *HdrExposureBias*, *Filtering* and *AddressMode* behave as for [2D textures](texture-2d-asset.md#asset-properties). *AddressMode* additionally has a *W* component for the depth axis.

**Usage:** Behaves as for 2D textures, except that *Auto* is not supported and makes the transform fail. The default is *Linear*.

**Input:** The `.dds` or `.cube` file to use.

## Preview

The preview has two modes, which you choose in the toolbar:

* **Ray March:** Renders the volume as a semi-transparent box. The average of the RGB channels is treated as density. The **Opacity** slider scales the density.
* **Slices:** Shows a single slice through the volume. The **Slice** slider selects the depth.

## Fallback Texture

If a 3D texture is missing or still loading, an identity color lookup table is used in its place. When used for color grading, this leaves the image unchanged.

## See Also

* [Textures](textures-overview.md)
* [Render Pipeline Passes](../render-pipeline/render-pipeline-passes.md#tonemap-pass)
* [TexConv](../../tools/texconv.md)

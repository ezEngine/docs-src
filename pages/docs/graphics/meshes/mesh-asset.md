# Mesh Asset

A *mesh asset* represents a mesh that can be used for rendering. In the most common case the mesh asset imports the mesh data from an external file, such as an FBX file. However, it also supports generating the mesh data for common shapes (spheres, cylinders, ...) procedurally. Mesh assets are typically added to a scene with a [mesh component](mesh-component.md).

![Mesh Asset](media/mesh-asset.jpg)

> **Importing Meshes:**
>
> See the [Mesh Asset Import](mesh-import.md) chapter for how to get your own meshes into the engine.

The left hand side of the [asset document](../../assets/assets-overview.md) shows a 3D preview of the mesh. The viewport allows to switch the [render mode](../../editor/editor-views.md#render-modes) to inspect the mesh normals, UV coordinates and so on.

On the right hand side the asset properties specify how to import or generate the mesh data.

> **Important:**
>
> The mesh asset does not automatically update when you edit its properties. Instead you need to *transform* the asset (`Ctrl+E` or with the green arrow button in the toolbar).

## Video: How to import meshes

[![video](https://img.youtube.com/vi/XBO4OPcF2bs/0.jpg)](https://www.youtube.com/watch?v=XBO4OPcF2bs)

## Mesh Orientation

In ezEngine it is the convention that **meshes should point into the +X direction**. Every component (such as AI) assumes that moving along the +X axis will move the mesh *forward*, moving along +Y moves it to the *right* and moving along +Z moves it *upwards*. It is therefore best to import all meshes this way right away.

The mesh preview shows this direction with a red arrow on the ground. Also the camera of the preview and the thumbnails looks onto this side of the meshes.

Since assets are often authered with many different conventions, you can adjust the orientation during mesh import. The `ImportTransform` option gives you a quick way to select from common conventions. The asset must be re-transformed to see the effect of the option. If none of the presets yield the desired result, use the *Custom* option and then configure each axis individually.

## Asset Properties

* `PrimitiveType`: This selects how the mesh data is generated. If `From File` is chosen, you need to also specify the `MeshFile` property. If you choose a procedural method, other configuration options appear.

* `MeshIncludeTags`, `MeshExcludeTags`: Some source assets pack different types of meshes into a single file, for example different LODs or a dedicated collider mesh. These options allow you to select which meshes to import. Both are *semicolon-separated* lists of strings. Ie *A;B* represents two *tags*, `A` and `B`.

  Each tag is compared against two names: the name of the mesh itself, and the name of the scene node that the mesh is attached to. In most DCC tools the node (or *object*) is what users name explicitly, whereas mesh names are often generated. A tag matches if either name **starts or ends** with it. The comparison is case insensitive. Only the node that directly holds the mesh is checked, not its parent nodes.

  If any *include tag* is specified, only meshes where a tag matches are used. For instance, the include tag `LOD1` means that a mesh in a node named *Bunny_LOD1* would be imported, but a mesh in a node named *Bunny* would be skipped (unless the mesh name itself matches).

  If any *exclude tag* is specified, meshes where a tag matches are skipped. However, include tags take precedence. If any include tag is set, the exclude tags are ignored.

  > **Note:**
  >
  > Only node and mesh names are considered, the names of material slots are not used here.
  >
  > If *any* include or exclude tag is set, the mesh importer writes the names of all found meshes, in the form `NodeName::MeshName`, to the [editor log](../../debugging/logging.md). You have to switch the **log filter** to *Dev* to see these messages. Then *force transform* the mesh to see the log messages show up. Usually you should use your DCC tool to see and edit mesh names, but this is a quick way to check.

* `ImportTransform`, `RightDir`, `UpDir`, `FlipForwardDir`: How to rotate or mirror the mesh during import, so that it is oriented correctly for use in ezEngine. See [Mesh Orientation](#mesh-orientation) above.

* `UniformScaling`: Adjusts the size of the mesh, for example to convert a mesh from centimeter to meter scale.

* `PositionOffset`: Moves all vertices of the mesh by this amount. This can be used to center a mesh, or to place its pivot at the bottom, so that this doesn't need to be done with an additional node in a [prefab](../../prefabs/prefabs-overview.md). The offset is applied after the orientation and scaling, so it is specified in the final coordinate system of the mesh. It also applies to procedurally generated meshes.

* `RecalculateNormals`, `RecalculateTangents`: If enabled, information about normals or tangents in the mesh file is ignored, and is instead computed from the vertex data.

* `HighPrecision`: If enabled, normals, tangents and texture coordinates are stored with higher precision. Leave this at the default (disabled), unless you notice precision issues. Higher precision means the mesh takes up more RAM on the GPU and is slightly slower to render.

* `VertexColorConversion`: How to convert the vertex colors during import:
  * `None`: The color values are taken as-is.
  * `Linear To sRGB`: The values are considered to be in linear space, and converted to Gamma space.
  * `sRGB To Linear`: The values are considered to be in Gamme space, and converted to linear space.
  
  Which value to use depends on what the vertex color represents. Blender treats all vertex colors as sRGB but the behavior differs depending on which file format you export to. E.g. for FBX the colors are passed through as is but for GLTF the colors are converted to linear. It now depends on what the shader wants to do with the vertex colors: If used as a color multiplier, treating them as sRGB and converting to linear is correct, so the FBX file would be wrong when imported into EZ. If used as blend weights or other custom data, the sRGB to linear that GLTF does is wrong.

* `ImportMaterials`: If enabled, the mesh import automatically generates [material assets](../../materials/materials-overview.md) for the materials that the mesh file specifies. It also tries to populate those materials with sensible values and if possible also creates [texture assets](../textures/textures-overview.md). Unfortunately this rarely works perfectly, and typically requires you to fix the generated assets afterwards.

  > **Note:**
  >
  > Materials are only generated when the mesh has no materials set yet. After the initial creation of these other assets, you usually need to **transform the mesh a second time** to make them properly show up.

* `Materials`: The list of [materials](../../materials/materials-overview.md) to use. The mesh may have multiple *sub-meshes*, and each sub-mesh uses a different material slot. [Mesh components](mesh-component.md) can override which material is used for which slot.

* `Simplify Mesh`: If enabled, the number of vertices and triangles in the mesh is attempted to be decimated. Note that this is done for exactly this one mesh asset. If you want to have multiple levels-of-detail for a mesh, you need to create several mesh assets that reference the same input mesh and use different simplification settings on each. How well simplification works is highly dependent on the original mesh. You need to play around with the various options to see which ones give the best result. If you build multiple levels-of-detail of a mesh, make sure that each level at least cuts the amount of triangles down to 50% or better 25%, compared to the previous level.

* `Mesh Simplification`: How strongly to attempt to simplify the mesh.

* `Max Simplification Error`: How much the mesh may change during simplification. A higher error threshold may allow for stronger simplification.

* `Normal Weight`: How strongly surface normals influence the simplification. A higher value preserves normal variation better, which is useful for meshes with hard edges or baked normal detail, but may result in less aggressive triangle reduction. The default value of `0.5` balances geometry and normal preservation.

* `Aggressive Simplification`: If enabled, the mesh simplification may throw away even more quality to reach the maximum simplification.

### Procedural Mesh Generation

Through the `PrimitiveType` option you can choose to create a mesh procedurally. In this case object specific options appear. Note that by default objects use a *detail* level of `0` which means that the editor will pick a decent value, depending on the chosen primitive type.

Be aware that some *detail* values seemingly have no effect. For instance, for cones, capsules and cylinders the *detail* represents the number of subdivisions along the circumference, and therefore can't be lower than 3. Therefore the values `1`, `2` and `3` all produce the same result.

## Creating LODs, Colliders and Prefabs from a Mesh

For mesh and animated mesh assets, the editor can generate related assets automatically. These actions are available from the *Asset* menu of the mesh asset document, and in the [asset browser](../../assets/asset-browser.md) from the *Asset* sub-menu of the context menu.

**Create LODs:** Creates additional mesh assets that import the same source file with progressively stronger [mesh simplification](#asset-properties). These can be used with the [LOD mesh component](lod-mesh-component.md) or the [LOD animated mesh component](../../animation/skeletal-animation/lod-animated-mesh-component.md). The mesh asset itself is LOD 0 and is not modified.

**Create Collider:** Creates a [Jolt collision mesh](../../physics/jolt/collision-shapes/jolt-collision-meshes.md) asset from the same source file. Select whether to create a convex hull mesh representation or a full triangle mesh, depending on whether you want to use it for [dynamic actors](../../physics/jolt/actors/jolt-dynamic-actor-component.md) or [static actors](../../physics/jolt/actors/jolt-static-actor-component.md).

**Create Prefab:** Creates a [prefab](../../prefabs/prefabs-overview.md) that renders the mesh, and optionally sets up physics for it.

## See Also

* [Meshes](meshes-overview.md)
* [Materials](../../materials/materials-overview.md)
* [Assets](../../assets/assets-overview.md)
* [Asset Import](../../assets/import-assets.md)

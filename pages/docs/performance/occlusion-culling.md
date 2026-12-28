# Occlusion Culling

*Occlusion Culling* is an optimization to speed up rendering. The general idea is to somehow determine whether an object is *occluded* by other geometry, and if so, to not render it at all, since it won't contribute to the final image anyway.

There are different ways that occlusion culling can be implemented. EZ uses a *software rasterizer* to render *occluder geometry* to an offscreen buffer. For every object that is then supposed to get rendered by the GPU, it can quickly cross-check with the offscreen buffer, whether the object would be fully occluded, and if so, rendering is skipped.

Occlusion culling is available on all platforms. It can be switched off with the [CVar](../debugging/cvars.md) `Spatial.Occlusion.Enable`, for example to check whether a rendering problem is caused by it.

Without occlusion culling, an object that is behind a wall, will be rendered. We can observe this by making a transparent wall:

![No occlusion culling](media/occlusion-off.jpg)

Now if we turn the (transparent) wall into an *occluder*, the engine is able to skip rendering of the object. Of course in practice you would not use transparent walls as occluders, for obvious reasons.

![With occlusion culling](media/occlusion-on.jpg)

Here you can observe that the object isn't visible anymore, but its shadow is. That's because from the point of view of the light source, the object is visible, and in fact the shadow could be visible from the main camera position. If the object was also occluded from the light source's perspective, its shadow would also not get rendered.

## How to Use Occlusion Culling

All rendered objects automatically benefit from occlusion culling. The only thing that's needed is for your level to contain occluders.

The easiest way to do so, is to use [greyboxing geometry](../scenes/greyboxing.md). It is automatically used as occluders and all its shapes are supported. Another option is to use [occluder components](../graphics/occluder-component.md). These components allow you to create invisible occluder geometry, that can also be moved around dynamically.

[Terrain patches](../terrain/terrain-patch-component.md#occlusion-culling) generate occluder geometry for their surface as well. This geometry is only generated when the scene is exported or simulated, so it has no effect in the regular editor viewport.

### Visualizing Occluder Geometry

Use the [CVar](../debugging/cvars.md) `Spatial.Occlusion.VisView` to enable a screen overlay that displays the main view's occlusion buffer:

![Occlusion buffer](media/occlusion-view.jpg)

This allows you to inspect whether occluders are well placed. Close occluders are displayed brighter than distant ones. The CVar `Spatial.Occlusion.ReadbackFarDistance` sets the distance at which they appear black. Areas that are not covered by any occluder are transparent.

### Occluder Limits

Only occluders close to the camera are used. `Spatial.Occlusion.FarPlane` specifies up to which distance occluders are considered. Of those, the closest ones are rasterized first, until the number in `Spatial.Occlusion.MaxOccluders` is reached. Occluders that are hidden behind other occluders are skipped and don't count towards this limit.

### Statistics

In development builds, these [stats](../debugging/stats.md) are available in [ezInspector](../tools/inspector.md):

* `Occlusion/RasterizeObjects (ms)`: The CPU time spent on rasterizing occluders.
* `Occlusion/Visible Objects`: How many objects passed the occlusion test.
* `Occlusion/Occluded Objects`: How many objects were culled, because they are occluded.

The values are summed up across all views that are rendered in a frame.

### Best Practices

You should have few but large occluders. Disable the occluder flag on greybox geometry that is too small to have a significant contribution. Generally try to avoid small occluders as they can create artifacts. The occlusion buffer has a limited resolution and fine details may therefore "occlude" objects, even though they are not actually occluded at full resolution.

Place [occluder components](../graphics/occluder-component.md) inside large objects, such as boulders, cars or furniture. It doesn't matter whether they are static or can move around. Do not add occluder geometry to small or thin objects. If in doubt, don't add occluder geometry.

Use the occlusion buffer visualization to inspect how well occluders are placed around your level. Use the CVar `Spatial.Culling.ShowStats` to see how many objects are rendered at any given time to get a feeling for how well occlusion culling works in your scene.

## Video: Frustum and Occlusion Culling

Click the image below to watch the video:

[![video](https://img.youtube.com/vi/J2peIHEI3as/0.jpg)](https://www.youtube.com/watch?v=J2peIHEI3as)

## See Also

* [Profiling](profiling.md)
* [Greyboxing](../scenes/greyboxing.md)
* [Terrain Patch Component](../terrain/terrain-patch-component.md)

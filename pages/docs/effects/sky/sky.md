# Sky

By default the background of a rendered scene is black. To change this, create a game object in the scene and attach one of the sky components:

* [Skybox Component](skybox-component.md): Displays a cubemap texture as a static background. Use this for a fixed sky, for example one that was rendered or photographed in advance.

* [Atmospheric Scattering Component](atmospheric-scattering-component.md): Computes the sky procedurally from a physical model of a planet's atmosphere. The sky follows the sun direction, so it can be used for sunrises, sunsets and day-night cycles. It can also set the color of a [directional light](../../graphics/lighting/directional-light-component.md) to match the sun.

Both components can apply [fog](../fog.md) to the sky.

To light the scene with the colors of the sky, add a [skylight component](../../graphics/lighting/sky-light-component.md) and give the sky object the `SkyLight` [tag](../../projects/tags.md).

## See Also

* [Fog](../fog.md)
* [Textures](../../graphics/textures/textures-overview.md)
* [Lighting](../../graphics/lighting/lighting-overview.md)

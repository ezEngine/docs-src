# Skybox Component

The *Skybox component* displays a cubemap texture as a static background. The position and scale of the game object have no effect on the sky, it always appears behind all other geometry. The rotation, however, can be used to orient the sky as desired.

For a sky that is computed from the sun direction, for example for a day-night cycle, use the [atmospheric scattering component](atmospheric-scattering-component.md) instead.

## Video: How to set up a Skybox

[![video](https://img.youtube.com/vi/i545O9gm1cw/0.jpg)](https://www.youtube.com/watch?v=i545O9gm1cw)

## Component Properties

* **CubeMap**: The [cubemap texture asset](../../graphics/textures/texture-cube-asset.md) to use.

* **ExposureBias**: This specifies how bright the sky will appear. A higher value results in a brighter sky.

* **InverseTonemap**: Switches the tonemapping mode. For HDR skyboxes this should stay off. For skyboxes that do not have high-dynamic range values, enabling this mode will improve brightness and contrast of the colors.

* **UseFog, VirtualDistance**: If enabled, [fog](../fog.md) will be applied to the sky. In that case *VirtualDistance* is being used to compute how foggy the sky should appear.

## See Also

* [Sky](sky.md)
* [Atmospheric Scattering Component](atmospheric-scattering-component.md)
* [Textures](../../graphics/textures/textures-overview.md)
* [Skylight Component](../../graphics/lighting/sky-light-component.md)
* [Fog](../fog.md)

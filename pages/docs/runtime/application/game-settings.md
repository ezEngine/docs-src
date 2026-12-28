# Game Settings

`ezGameSettings` holds the options that a player can change: display mode and resolution, graphics quality, volumes, and game specific options such as the difficulty. It stores what the player chose, applies it to the engine at startup and whenever it changes, and gives a settings UI the information it needs to display it. The [RmlUi Main Menu component](../../ui/rmlui-main-menu-component.md) builds its whole settings page from it.

## Settings and providers

Each setting has:

* a **name**, for example `Graphics.Shadows`, which is what code and the saved file use,
* a **category**, which a settings UI shows as one tab (`Display`, `Graphics`, `Audio`, ...),
* a **label** to display,
* a **provider**, an object derived from `ezGameSettingProvider`, which defines the valid values, the default, and what happens when a value is applied.

A setting is one of four types: a *Choice* (a key out of a list, for example `low`, `medium`, `high`), a *Bool*, a *Float* with a range, or a *String*.

The provider is what decides how generic or how specific a setting is. Most settings use one of the stock providers:

| Provider | Use |
| --- | --- |
| `ezCVarChoiceSettingProvider` | A choice where each option sets a list of [CVars](../../debugging/cvars.md). *Shadow Quality: Low* sets the shadow map size and the atlas size. |
| `ezCVarSettingProvider` | A bool, number or string that maps directly to one CVar, for example *V-Sync*. |
| `ezSoundGroupVolumeSettingProvider` | The volume of a sound group, or the master volume. |
| `ezValueSettingProvider` | A value that only game code reads, for example the difficulty. Applying it does nothing. |
| `ezMsaaSettingProvider` | The MSAA mode of the default render pipeline, offering only the modes that the GPU supports. |
| Window mode, monitor, resolution | The display settings, which reconfigure the main window. |

Settings with options that are only known at runtime, such as the resolutions of a monitor, use their own provider type. A game can write its own providers the same way.

## What the engine offers by default

`ezGameApplication` sets up these settings at startup:

| Category | Settings |
| --- | --- |
| General | UI Scale, Show FPS |
| Display | Window Mode, Monitor, Resolution |
| Graphics | Anti-Aliasing (MSAA), Resolution Scale, V-Sync, SSAO, Screen Space Shadows, Texture Filtering, Texture Quality, Shadow Quality |
| Audio | Master Volume |

The display settings take their defaults from the project's window configuration (`RuntimeConfigs/Window.ddl`). Changing them only takes effect when they are applied explicitly (the *Apply* button in the menu), so that switching the mode, monitor and resolution changes the window only once. Changing a window at runtime is only implemented on Windows. On other platforms these settings take effect after a restart.

The CVar based settings take their defaults from the CVars' values at startup. A project that changes the CVar defaults through `RuntimeConfigs/CVars.cfg` therefore also changes the defaults of these settings.

## Project configuration

A project adapts the set of settings in `RuntimeConfigs/GameSettings.ddl` in its project folder. Each `Setting` element adds a setting, or changes the one with that name. `Remove` deletes a setting that the game doesn't want to offer:

```cpp
// a game option that game code reads
Setting
{
  string %Name{"Game.Difficulty"}
  string %Category{"Game"}
  string %Label{"Difficulty"}
  Provider
  {
    string %Type{"ezValueSettingProvider"}
    string %ValueType{"Choice"}
    string %Default{"normal"}
    Choice { string %Key{"easy"} string %Label{"Easy"} }
    Choice { string %Key{"normal"} string %Label{"Normal"} }
    Choice { string %Key{"hard"} string %Label{"Hard"} }
  }
}

// a volume slider for a sound group
Setting
{
  string %Name{"Audio.Music"}
  string %Category{"Audio"}
  string %Label{"Music"}
  Provider
  {
    string %Type{"ezSoundGroupVolumeSettingProvider"}
    string %SoundGroup{"Music"}
  }
}

// a different set of shadow quality levels
Setting
{
  string %Name{"Graphics.Shadows"}
  Provider
  {
    string %Type{"ezCVarChoiceSettingProvider"}
    string %Default{"high"}
    Choice
    {
      string %Key{"low"}
      string %Label{"Low"}
      CVar { string %Name{"Rendering.Shadows.MaxShadowMapSize"} string %Value{"512"} }
    }
    Choice
    {
      string %Key{"high"}
      string %Label{"High"}
      CVar { string %Name{"Rendering.Shadows.MaxShadowMapSize"} string %Value{"2048"} }
    }
  }
}

// not offered by this game
Remove { string %Name{"Graphics.SSS"} }
```

A `Setting` that names an existing setting and has no `Provider` only changes its category, label or flags. `Hidden` keeps a setting out of the settings UI, it is still applied and saved.

What a sound group name means depends on the sound plugin: [MiniAudio](../../sound/miniaudio/ma-overview.md) uses the names from its sound group configuration, FMOD expects the GUID of a VCA.

The *Testing Chambers* sample contains such a file.

## Configuration from code

Game code can change the set of settings in C++ as well. `ezGameSettings::s_Events` sends a `Configure` event after the project's file was read and before the player's values are loaded. That is the place to call `ezGameSettings::AddSetting()`, `RemoveSetting()` or `ChangeSetting()`. Settings can also be added or removed later, for example when a plugin is loaded. A settings UI then gets a `SettingsChanged` event and rebuilds itself.

To read a value, use `ezGameSettings::GetString()`, `GetBool()` or `GetFloat()`. To react to changes, handle the `ValueChanged` event, or write a provider whose `Apply()` does the work.

## Saving and applying

The player's values are saved to `:appdata/RuntimeConfigs/GameSettings.ddl`, about a second after the last change and when the application shuts down. Only values that differ from the default are saved, so when a project changes a default later, players who never changed that setting get the new default. Values of settings that don't exist (anymore) are kept in the file.

All settings are applied at the start of the first frame. After that, a changed value is applied at the start of the next frame, on the main thread. `ezGameSettings::Set()` can therefore be called from any thread.

The CVars that a setting writes are owned by the setting. They don't have the `Save` flag, the settings file is the only place where the player's choice is stored.

The command line option `-setting name=value` overrides a setting for one run, without saving it, for example `-setting Graphics.Shadows=low`. The console functions `Settings.List`, `Settings.Get` and `Settings.Set` list, read and change settings at runtime.

## See Also

* [RmlUI Main Menu Component](../../ui/rmlui-main-menu-component.md)
* [CVars](../../debugging/cvars.md)
* [Game States](game-state.md)

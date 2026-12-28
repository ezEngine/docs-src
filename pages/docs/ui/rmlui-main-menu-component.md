# RmlUI Main Menu Component

The *RmlUi Main Menu* component (`ezRmlUiMainMenuComponent`) provides a main menu with a settings page, without any code or UI authoring. Add it to any object in a scene, and pressing *ESC* opens a menu with *Resume*, *Settings* and *Exit*.

The component is part of the *Game Components* [plugin](../editor/editor-plugins.md), which requires the [RmlUi](rmlui.md) plugin. Enabling *Game Components* in a project therefore also enables RmlUi. The component is meant as a sample implementation: a project can use it directly, or copy its code and documents into its own plugin to build a custom version.

![Main Menu](media/rml-main-menu.jpg)

This exists so that samples and new projects have a way to leave the application and to change the most common settings. A finished game will usually want its own menu, either by replacing the documents that this component displays, or by building the UI from scratch, as the [RTS sample](../../samples/rts.md) does.

![Main Menu](media/rml-settings.jpg)

## How it is opened

[ezFallbackGameState](../runtime/application/game-state.md) searches the world for a main menu component. If it finds one, pressing *ESC* opens the menu instead of quitting the application. *ESC* then goes back one page at a time, and closes the menu from the top level page.

`Ctrl+Q` always quits, no matter whether the menu is open. Inside ezEditor both the *Exit* button and `Ctrl+Q` stop the play-the-game mode.

Note that `Ctrl+Q` is only registered in development builds. In an exported game the menu's *Exit* button is the only way out.

A custom game state can also utilize this main menu component, for an example, see the code of the [Monster Attack Sample](../../samples/monster-attack/monster-attack.md).

## Component Properties

**Menu File:** The document to display for the top level menu. Defaults to the built-in `rmlui-menu/ez-main-menu.ezRmlUiAsset`.

**Settings File:** The document to display for the settings page. Defaults to the built-in `rmlui-menu/ez-app-settings.ezRmlUiAsset`. Clearing this leaves the menu without a settings page.

**Input Sets:** The input sets whose actions the *Controls* tab offers for rebinding. When this is empty, every input set is listed, except the ones that the engine registers for itself (the console, the debug keys of `ezGameApplication`, the scene switching of *ezPlayer*, the menu itself). Set this to the input set that the game's own actions use (`Player` in the sample projects) to keep the actions of other systems out of the menu.

**Title:** The text shown at the top of the main menu page, in the element with the ID `menu-title`. If empty, the name of the project directory is shown. The text is displayed as is, it is not interpreted as RML.

**Style Sheet:** An additional RmlUi style sheet (`.rcss`) for both the main menu and the settings document. Its rules are applied after each document's own style sheets, as if it was linked last, so it can override the built-in styles. The built-in documents use the body classes `main-menu` and `app-settings`, which allows the style sheet to tell them apart. See [Restyling the menu](#restyling-the-menu).

**Pause World:** Whether the game gets paused while the menu is open.

## Settings page

The settings page shows the [game settings](../runtime/application/game-settings.md) of the application: one tab for each category, one row for each setting, and a *Controls* tab for the key bindings. Which settings exist, and how they are grouped and labeled, is configured in the project's `RuntimeConfigs/GameSettings.ddl`, not in the menu. A sound group volume slider, for instance, is added there.

The widget for a row follows from the type of the setting: a drop down for a choice, a check box for a bool, a slider for a number and a text field for a string. A setting that can't be changed right now, such as the resolution in fullscreen mode or a volume without a sound plugin, is disabled. Settings that take effect only after a restart say so next to their value.

Tabs that contain settings which have to be applied explicitly (the *Display* tab) get an *Apply* button. Leaving the settings page discards changes that weren't applied. *Restore Defaults* resets the settings of the current tab.

## Using the documents as an RmlUi example

Besides being a working menu, the two documents show most of what a settings UI needs from [RmlUi](rmlui.md): a tab set, tables, buttons, check boxes, sliders, drop downs, images, and tabs and rows that are generated from C++ at runtime. The component's implementation shows how each widget is read and written.

## Restyling the menu

To change only how the menu looks, set the *Style Sheet* property instead of copying the documents. The built-in documents then keep the element IDs that the component expects.

## Replacing the documents

The built-in documents live in `Data/Plugins/GameComponentsPlugin/rmlui-menu/`. This data directory is added by the *Game Components* plugin, so the documents are available in every project that has this plugin enabled. To change the layout or content of the menu, copy them into your project, adjust them, and point the *Menu File* and *Settings File* properties at your copies.

The component addresses elements by their IDs, and the buttons by the identifiers in their `onclick` attributes, so those have to be kept. The settings document needs a `tabset` with the ID `settings-tabs`, which the component fills with the generated tabs. To offer fewer settings, remove them in the project's `GameSettings.ddl` rather than in the document.

## See Also

* [RmlUi](rmlui.md)
* [Game Settings](../runtime/application/game-settings.md)
* [Input System](../input/input-overview.md)
* [Sound](../sound/sound-overview.md)
* [Samples](../../samples/samples-overview.md)

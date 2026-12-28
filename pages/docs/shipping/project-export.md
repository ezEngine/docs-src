# Project Export

*Project Export* is the step to create a package that contains all the files needed to play your game, excluding the files that are only needed for development.

The [data directories](../projects/data-directories.md) of your project contain a lot of files that are only needed during development. Additionally, they are usually stored in various locations, for example the *Base* directory, which is needed by all games, is located in the SDK folder, whereas your project files probably are located somewhere entirely different. Finally, you also need various *binaries* (*EXE* and *DLL* on Windows) to launch your game, which are again located somewhere different.

The project export feature consolidates all these files into a single directory, so that it is easy to distribute.

## Export Project Dialog

To get started with generating a self-contained package of your game, use the *project export dialog* that you find in the editor under *Project > Export Project...*.

![Project Export Dialog](media/project-export-dlg.png)

Select an output folder and click **Export Project**.

The options are:

* **Compile C++ Plugin** builds the project's [C++ code](../custom-code/cpp/cpp-overview.md) before exporting.
* **Transform all Assets** makes sure that the [asset](../assets/assets-overview.md) outputs are up-to-date.
* **Run Post-Export Script** runs the project's [post-export script](#post-export-script), if available.

In case there were any issues, they are written to the log widget.

### Launch Scripts

If the project has its own game executable, which the [C++ project generation](../custom-code/cpp/cpp-project-generation.md) sets up, a single `.bat` file for launching that executable is created. The executable is also added to the exported binaries automatically, and [ezPlayer](../tools/player.md) is not exported in this case.

Otherwise the export generates one `.bat` file for every exported scene. These scripts launch the respective scene with [ezPlayer](../tools/player.md).

## Post-Export Script

To run custom logic on the exported files, for example to remove the launch scripts or to create an archive, add a script named `PostExport` to the `Editor` folder of your project. Files in that folder aren't exported, so the script doesn't end up in your package.

| Platform | Supported scripts |
| --- | --- |
| Windows | `PostExport.py`, `PostExport.ps1` |
| Other | `PostExport.py`, `PostExport.ps1`, `PostExport.sh` |

You should really only have one export script for all platforms, so a single Python or PowerShell script is recommended to handle all platforms.

The script runs after all files were exported, with the output folder as its working directory. It receives these environment variables:

* `EZ_EXPORT_DIR` is the output folder.
* `EZ_PROJECT_DIR` is the project folder.
* `EZ_ASSET_PROFILE` is the name of the exported asset profile.

The export waits for the script and it can't be canceled. Everything the script prints is added to the export log, once it has finished, with anything written to `stderr` counting as a warning. If the script returns a non-zero exit code, the export counts as failed, but the exported files stay in the output folder.

For an example, see `Editor/PostExport.py` in the [Crazy Ball sample](../../samples/crazyball.md). It keeps only the launch script for the main scene and renames it to *Play Crazy Ball.bat*.

## Configuring Project Export

When you export your project for the first time, these files are added to your project directory:

1. `ProjectBinaries.ezExportFilter`
1. `ProjectData.ezExportFilter`

The first file is used to determine which *binaries* should get included in the package.
The second file is used to determine which *data files* should get included.

By default these files `#include` predefined export filters:

1. `Data\Base\CommonData.ezExportFilter`
1. `Data\Base\CommonBinaries.ezExportFilter`

These files set up the rules for typical use-cases. You can extend them in your project config files, or you can remove the `#include` and fully define your own rules.

The ezExportFilter files contain two sections: **[EXCLUDE]** and **[INCLUDE]**. Without any filter, all files are included in the output package.

To exclude certain files or file types, a pattern has to be added to the **[EXCLUDE]** section. However, sometimes you want to exclude all files of a certain type (e.g. *exe*) but include a single one regardless (for example your game.exe). In this case, add it to the **[INCLUDE]** section, to override the exclusion filter.

Each line in the file represents one file path pattern:

* If it starts with a `*`, it matches paths that end with this pattern.
* If it ends with a `*`, it matches paths that start with this pattern.
* If it starts and ends with a `*`, it matches paths that contain this pattern.
* At any other location, `*` is not allowed.
* All paths are considered to be relative to their respective data directory.

> **Note:**
>
> For inspiration how to use these path patterns, see the files `Data\Base\CommonData.ezExportFilter` and `Data\Base\CommonBinaries.ezExportFilter`.

### Exporting only Used Assets

By default, every [asset](../assets/assets-overview.md) that passes the filters is exported, whether the game uses it or not. To export only the assets that are in use, add a file named `ProjectRoots.ezExportFilter` to your project directory:

```
#include <CommonRoots.ezExportFilter>

[INCLUDE]

// additional assets to export
```

The export then starts with these *root* assets:

* All scenes that pass the filter in `ProjectData.ezExportFilter`.
* All assets whose GUID appears as text in an exported file that is not an asset itself, for example in a DLL or a config file.
* All assets that are listed in the **[INCLUDE]** section of `ProjectRoots.ezExportFilter`. Each line is either a file path pattern, as described above, or the GUID of an asset, such as `{ 6ef63095-32fb-4814-b518-a79fa3a1dabf }`. The export logs a warning for every line that doesn't match any asset. The **[EXCLUDE]** section has no effect in this file.

All assets that the root assets depend on, directly or indirectly, are exported as well. This includes assets whose GUID is only mentioned in the code of a script asset, for example an [AngelScript](../custom-code/angelscript/angelscript-overview.md) that spawns a prefab. Everything else is skipped. Files that are not assets, such as shaders, are not affected.

The included file `CommonRoots.ezExportFilter` lists the assets that the engine itself loads by path, so you should always keep that line.

If your code loads an asset by its path, or with a GUID that it puts together at runtime, the export can't detect this, and you have to list the asset yourself. The export log mentions every asset that was skipped, including its size. Check there first, if something is missing in the exported game.

An asset that `ProjectData.ezExportFilter` excludes is never exported, even if it is in use or listed as a root. If it is in use, the export log mentions it.

> **Tip:**
>
> Test scenes often reference many assets that the final game doesn't need. Exclude such scenes in `ProjectData.ezExportFilter`, so that the assets that only they use are skipped as well.

## Limitations

* Which DLLs are exported is not determined by analyzing what the game actually uses. The core engine DLLs listed in `CommonBinaries.ezExportFilter` are always included, plus the DLLs of the [engine plugins](../projects/plugin-selection.md) that are selected for the project and of all plugins that those require, along with the dependencies their plugin bundles declare. Edit your `ProjectBinaries.ezExportFilter` to add or remove files.
* The exported package contains no [shader cache](polishing-your-game.md), so shaders are compiled on the machine of every player, during the first launch.

## See Also

* [Polishing an Exported Project](polishing-your-game.md)
* [Profiling](../performance/profiling.md)
* [Supported Platforms](../build/supported-platforms.md)
* [ezPlayer](../tools/player.md)

> ### ⚠️ This page is currently work in progress!

There are two ways you can use this datapack library as a dependency: you can either bundle the datapack library or use it as a standalone `.zip` and check for the version of the loaded datapack library.
<br>

## Bundling

This is the recommended method for using this datapack library as a dependency. To start off, download the release marked with 'API' in the [releases](https://github.com/eggohito/origins-limiter/releases) section of the GitHub repository. Then, you'll need to unzip the `.zip` file.

After unzipping the `.zip` file, you can copy the contents of the `data` folder of the datapack library and paste it to the `data` folder of **your** datapack. There's an additional step that you'll have to do if you're using the `#minecraft:load` (`data/minecraft/tags/functions/load.json`) function tag.

Instead of placing your load function inside the `#minecraft:load` (`data/minecraft/tags/functions/load.json`) function tag, you can place your load function in the `#load:load` (`data/load/tags/functions/load.json`) function tag.

<details>
<summary>Example (click me!)</summary>

```json
{
    "values": [
        "#origins-limiter:load",
        "namespace:path/to/function"
    ]
}
```
* `namespace` being the folder that you're using in your datapack's `data` folder. <br>
(e.g: in `data/example`, `example` will be your namespace folder.)
* `path/to/function` being the `.mcfunction` file that will serve as your load function. <br>
(e.g: in `data/example/functions/load.mcfunction`, `example:load` will be the full namespace, path and ID of the function.)

</details>


## Standalone

In order to depend on the datapack library in a standalone form, you'll need to copy the `minecraft` and `load` folder from the [Lantern Load](https://github.com/LanternMC/Load) GitHub repository.

After copying and pasting the said folders to the `data` folder of your datapack, you can place your load function in the `#load:post_load` (`data/load/tags/functions/post_load.json`) function tag.

<details>
<summary>Example (click me!)</summary>

```json
{
    "values": [
        "namespace:path/to/function"
    ]
}
```
* `namespace` being the folder that you're using in your datapack's `data` folder. <br>
(e.g: in `data/example`, `example` will be your namespace folder.)
* `path/to/function` being the `.mcfunction` file that will serve as your load function. <br>
(e.g: in `data/example/functions/load.mcfunction`, `example:load` will be the full namespace, path and ID of the function.)

</details>
<br>

If you want to check if a specific version of the datapack library is loaded, you can check the scores of the `origins-limiter.major`, `origins-limiter.minor` and/or `origins-limiter.patch` score holders in the `load` (or `load.status` if you're using the version for 1.17.x) scoreboard objective.

There is also the `root.semver.major`, `root.semver.minor` and `root.semver.patch` NBT paths in the `origins-limiter:main` that you can check.

<details>
<summary>Example (click me!)</summary>

```mcfunction
#   Check if v3.1.0 of the datapack library or higher is currently loaded
execute if score origins-limiter.major load.status matches 3.. if score origins-limiter.minor load.status matches 1.. run say Datapack loaded! :D


#   Check if v3.1.0 of the datapack library or higher is NOT currently loaded
execute unless score origins-limiter.major load.status matches 3.. unless score origins-limiter.minor load.status matches 1.. run say Missing origins-limiter_api_v3.1.0 dependency D:
```

</details>
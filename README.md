# Mouse mat

One adjustable mouse mat for Blender, rectangular or round, that can lie flat or curl at a corner.

![A navy mouse mat with a curled corner, a round one with a printed top, and a plain black one](images/preview.jpg)

- **Any size:** rectangular with rounded corners, or round
- **Not perfectly flat:** one corner can lift, and the whole mat can be slightly wavy
- **Two layers:** a thin top on a thick base, each with its own material
- **Printed tops:** fit any picture across it with one setting
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Mouse mat.blend`, or append the **Mouse mat** object to your scene. Select it and change the settings in its **Mouse mat** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Top** and **Base** with [Foam rubber](https://github.com/StoryUniverseStudio/foam-rubber), which has thin cloth for the top. For a printed top, use [Poster art](https://github.com/StoryUniverseStudio/poster-art).

It lies on the table, and the origin is under its middle. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Shape | Rectangle, Round |
| Width | Side to side, or across a round one |
| Depth | Front to back. A round one ignores it |
| Thickness | The thickness |
| Corner radius | Corner radius |
| Curl | The front right corner lifts off the table |
| Waves | Slightly uneven, from being rolled up or leaned on |
| Picture width | For a printed top: how much of the picture fits across the mat. 0 leaves a material at its real size |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Top, Base | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "mouse-mat:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Mouse mat | 235 × 197 × 6.3 mm | A normal cloth-topped mat |
| Mouse mat curled | 235 × 197 × 28 mm | An older one with a lifted corner |
| Mouse mat round | 200 × 200 × 6.3 mm | 20 cm across |

Sizes are X × Y × Z.

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

The normal size is 235 × 197 mm (9.25 × 7.75 in) and 6 mm thick, which this [size guide](https://madegooddesigns.com/tools/mouse-pad-size/) gives as the standard. It isn't a copy of any maker's. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Foam rubber](https://github.com/StoryUniverseStudio/foam-rubber) and [Poster art](https://github.com/StoryUniverseStudio/poster-art).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version

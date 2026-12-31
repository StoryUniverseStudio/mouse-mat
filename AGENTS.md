# Mouse mat: notes for AI agents

One adjustable mouse mat for Blender, rectangular or round, that can lie flat or curl at a corner. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Mouse mat.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Mouse mat.blend", link=False) as (src, dst):
    dst.objects = ["Mouse mat"]
mouse_mat = dst.objects[0]
bpy.context.scene.collection.objects.link(mouse_mat)

modifier = mouse_mat.modifiers["Mouse mat"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Shape"]).value = 'Round'
getattr(modifier.properties.inputs, ids["Width"]).value = 0.2
getattr(modifier.properties.inputs, ids["Curl"]).value = 0.5
mouse_mat.update_tag()
```

## What to rely on

- **Origin:** under the middle. The front is -Y.
- **Material slots:** `Top`, `Base`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **A material keeps its real size** unless **Picture width** is above 0. The picture then starts at the lower left of the mat.
- **Depth does nothing on a round mat.**

## Change it

The script is `mouse-mat/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render both shapes, flat and curled, at all three detail levels.

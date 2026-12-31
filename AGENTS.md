# Computer keyboard: notes for AI agents

One adjustable full-size computer keyboard for Blender, with 104 separate keys. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Computer keyboard.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Computer keyboard.blend", link=False) as (src, dst):
    dst.objects = ["Computer keyboard"]
keyboard = dst.objects[0]
bpy.context.scene.collection.objects.link(keyboard)

modifier = keyboard.modifiers["Computer keyboard"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Slope"]).value = 0.13
keyboard.update_tag()
```

## What to rely on

- **Origin:** on the table, under the middle. The front edge is towards -Y.
- **The cable** starts at X 0, in the middle of the back edge.
- **Material slots:** `Case`, `Keys`, `Trim`, `Lights`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **The cable is separate.** [Computer cable](https://github.com/StoryUniverseStudio/computer-cable) fits.
- **Changing Width or Depth** stretches the keys too.

## Change it

The script is `computer-keyboard/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it from above and from the side, and count the keys, at all three detail levels.

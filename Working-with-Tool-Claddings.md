# Definition
Tool cladding materials are defined in the directory `data/[namespace]/subterrous/cladding_materials/[material].json`:
```
{
  "namespace": "subterrous",
  "asset_name": "amethyst",
  "description": {
    "color": "#9A5CC6",
    "translate": "cladding_material.minecraft.amethyst"
  },
  "ingredient": "minecraft:amethyst_shard",
  "effects": {
    "subterrous:particle_effect": {
      "type": "subterrous:amethyst_cladding_effect"
    },
    "subterrous:interact_sound": {
      "sound_id": "minecraft:block.amethyst_block.chime"
    }
  }
}
```
- `"namespace"` - the namespace that should be used for the material.
- `"asset_name"` - the id for the material that should be used when locating associated asset files like color palettes.
- `"description"` - the text component that is appended to the item's tooltip.
- `"ingredient"` - the id of the item used to apply the cladding material to items.
- `"effects"` - a data component map containing all visual effects associated the material. Only one of each kind of cladding effect can be used per material. The options are as follows:
  - `"subterrous:particle_effect"` - spawns this kind of particle when performing actions with this item (mining, attacking, shooting, etc)
  - `"subterrous:interact_sound"` - plays this sound effect when performing actions with this item (mining, attacking, shooting, etc)
  - `"subterrous:remove_interact_sound"` - disables sound effects that normally would play when interacting with an item (block breaking sounds, entity hurt sounds)
  - `"subterrous:glow"` - renders the entire item at full brightness regardless of local light level
# Assets
Overlay textures are automatically generated and applied to suitable items - items in the `subterrous:claddable_tools` item tag that also have an associated template texture. 
These textures are generated in a similar way to paletted permutations, where a palette texture is applied to a template texture for each combination of template and palette.
### Defining material asset locations
Asset "pointer" files for materials are located in the directory `assets/[namespace]/tool_cladding/color_palettes/[material].json`:
```
{
  "definition": "subterrous:amethyst",
  "palette_location": "subterrous:tool_cladding/color_palettes/amethyst"
}
```
- `"definition"` - the namespace and name of the associated material definition
- `"palette_location"` - the directory of the color palette texture that should be used for this material. typically placed under `textures/tool_cladding/color_palettes/[material].png`

The color palette texture should be a gradient of 5 colors that will be mapped onto each of the template textures, [like so](https://github.com/Heccology/Subterrous/blob/main/common/src/main/resources/assets/subterrous/textures/tool_cladding/color_palettes/amethyst.png).

### Defining overlay template asset locations
For vanilla tools (swords, pickaxes, axes, etc.) that are already set up to support tool claddings, creating these are most likely not necessary. However, if a specific tool type has a unique shape, or an entirely new tool type is being made to support tool claddings, a new template texture for the cladding overlay will need to be made.

Asset "pointer" files for overlay templates are located in the directory `assets/[namespace]/tool_cladding/overlay_templates/[material].json`:
```
{
  "tool": "#minecraft:pickaxes",
  "template_location": "subterrous:tool_cladding/overlay_templates/pickaxe"
}
```
or:
```
{
  "tool": "subterrous:wolfram_axe",
  "template_location": "subterrous:tool_cladding/overlay_templates/wolfram_axe"
}
```
- `"tool"` - either an item id or item tag associated with this template texture. These item/s should be ensured to visually match up with the overlay to ensure it looks visually correct.
- `"template_location"` - the directory of the template texture that should be used for this tool type. typically placed under `textures/tool_cladding/overlay_templates/[material].png`

The overlay template texture should be a grayscale version of the specific elements of the tool texture that should appear cladded (its blade, tip, hilt, etc.) It should be ensured that only the 5 brightness values in the template palette texture are used, or material palettes will not be able to be mapped to it, [like so](https://github.com/Heccology/Subterrous/blob/main/common/src/main/resources/assets/subterrous/textures/tool_cladding/overlay_templates/pickaxe.png).

### Overrides

Override overlay textures can be defined in the directory `assets/[material's namespace]/textures/tool_cladding/overrides/[material]/[overlay template texture's namespace]/[overlay template texture's file name]`

If an override overlay texture is recognized for a specific combination of material and template, it will be used over all.

For example, `assets/dungeonsdelight/textures/tool_cladding/overrides/stained/farmersdelight/knife.png` would be used for when a tool cladding with the stained material from Dungeon's Delight is used on a knife from Farmer's Delight.
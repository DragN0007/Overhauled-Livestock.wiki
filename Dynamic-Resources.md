## Licensing & Copyrights

You do not have permission to redistribute this mod's assets. 

**Asset** licensing goes under **All Rights Reserved**; 
you may ***not*** use models, textures, animations, or any other assets in your standalone mod(s) or other projects.
Altering and re-distribution/ sale of my assets is not permitted, under any circumstance.

You also may ***not*** sell my assets or anything pertaining to, or within my mod(s), in your own shop for real
currency. This includes the selling and buying of textures, creatures, items, blocks, and anything in-between in 'server shops' or websites for real money. (In-game currency sales are fine, as long as it's not a premium/ buy-only currency.)

Dynamic Texture Packs are okay, and encouraged, provided they're free. You may also post them publicly to CurseForge!

## Livestock Overhaul Custom Resources
Livestock Overhaul comes with a built-in custom texture option for its animals.
This means you can create your own textures, whilst still keeping the OG ones from the mod intact.
No coding from you required. It's as simple as a texture pack!

I would suggest putting the pack server-side and having your players always have it on. If they remove it
and re-enable it, and they still can't see the texture, they should restart their game.

The only downside to this method of creating a resource pack is that dynamic textures can’t spawn naturally in-game, and must be spawned via commands.

### Make sure to set your resource pack up correctly.
Import the GeckoLib geo models into Blockbench and create your texture.

For example, import 'horse_overhauled.geo.json' into Blockbench, and create your new texture(s).

You must have an 'assets' folder within your texture pack, and a working MCMETA file. Example:

```
my_wondrous_texture_pack > assets & mcmeta > horse_textures > my_horsie.png
                                             ^ start with this folder when using the summon commands, NOT the pack name!
```

## Tester Template For Beginners

There's a 'readme_custom_textures_template.zip' texture pack added to this repository. You can use it to make your own
resource pack with ease. It comes with a pre-made "test_horsie.png" texture that you can spawn in to make sure it works.
If you do not want test_horsie (as beautiful as his big-red-self is), simply delete him. 

Examples for the Template Texture Pack:

**Custom Base Color**
```
/summon dragnlivestock:o_horse ~ ~ ~ {Variant_Texture:"base_colors:test_horsie.png"} 
```
**Custom Pattern Overlay**
```
/summon dragnlivestock:o_horse ~ ~ ~ {Overlay_Texture:"pattern_overlays:test_pattern.png"} 
```
**Both**
```
/summon dragnlivestock:o_horse ~ ~ ~ {Variant_Texture:"base_colors:my_custom_texture_name.png", Overlay_Texture:"pattern_overlays:my_custom_pattern_name.png"}
```

### Animals That Currently Have Dynamic Resources
Don't see the animal you want to add a texture to? Suggest it in this repo's Issues!

```
O-Horse
/summon dragnlivestock:o_horse ~ ~ ~ {Texture:".png"}

O-Mule
/summon dragnlivestock:o_mule ~ ~ ~ {Texture:".png"}

O-Donkey
/summon dragnlivestock:o_donkey ~ ~ ~ {Texture:".png"}

O-Rabbit
/summon dragnlivestock:o_rabbit ~ ~ ~ {Texture:".png"}

Caribou
/summon dragnlivestock:caribou ~ ~ ~ {Texture:".png"}

Overworld Unicorn
/summon dragnlivestock:overworld_unicorn ~ ~ ~ {Texture:".png"}

Nether Unicorn
/summon dragnlivestock:nether_unicorn ~ ~ ~ {Texture:".png"}

End Unicorn
/summon dragnlivestock:end_unicorn ~ ~ ~ {Texture:".png"}
```

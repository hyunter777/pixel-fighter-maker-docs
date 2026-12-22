# Parts and recipes

A hero is a set of parts, one per slot. The names below are the ones on the cards, and the ids are used in
[recipes](#recipes). Outfit and Hair always wear a part; every other slot can be empty.

## The slots

### Outfit

| Part | Id |
|---|---|
| Base | `base` |
| Knight | `outfit_b` |
| Pilgrim | `outfit_c` |
| Ranger | `outfit_d` |
| Mercenary | `outfit_e` |
| Wanderer | `outfit_f` |
| Rogue | `outfit_g` |
| Duelist | `outfit_h` |
| Hunter | `outfit_i` |
| Vanguard | `outfit_j` |
| Nomad | `outfit_k` |
| Ronin | `outfit_l` |
| Samurai | `outfit_m` |
| Mage | `outfit_n` |

### Headgear

| Part | Id |
|---|---|
| None | `headgear_none` |
| Helm | `headgear_helm` |
| Hood | `headgear_hood` |
| Headband | `headgear_headband` |
| Cap | `headgear_cap` |
| Bandana | `headgear_bandana` |
| Wide-Brim Hat | `headgear_widebrim` |
| Brow Guard | `headgear_browguard` |
| Straw Kasa | `headgear_kasa` |
| Samurai Helmet | `headgear_kabuto` |
| Wizard Hat | `headgear_wizard` |

### Hair

| Part | Id |
|---|---|
| Shaved | `hair_shaved` |
| Short Hair | `hair_short` |
| Cropped Hair | `hair_crop` |
| Ponytail | `hair_ponytail` |
| Shaggy Hair | `hair_shaggy` |
| Long Hair | `hair_long` |
| Spiky Hair | `hair_spiky` |
| Swept Back | `hair_swept` |
| Quiff | `hair_quiff` |

### Face

| Part | Id |
|---|---|
| None | `face_none` |
| Face Scarf | `face_scarf` |
| Half Mask | `face_halfmask` |
| Eyepatch | `face_eyepatch` |
| Beard | `face_beard` |
| Goggles | `face_goggles` |
| War Stripes | `face_warpaint` |
| Bandage | `face_bandage` |

### Shoulders

| Part | Id |
|---|---|
| Plate Pauldrons | `pauldron_a` |
| Leather Guards | `pauldron_b` |
| Single Pauldron | `pauldron_single` |
| Fur Pauldrons | `pauldron_fur` |
| Lacquered Sode | `pauldron_sode` |
| Spiked Pauldron | `pauldron_spiked` |
| Beast Skull | `pauldron_skull` |

### Chest

| Part | Id |
|---|---|
| None | `chest_none` |
| Leather Vest | `chest_leather` |
| Breastplate | `chest_plate` |
| Brigandine | `chest_brigandine` |
| Mail Shirt | `chest_mail` |
| Harness | `chest_strapped` |
| Lamellar Cuirass | `chest_lamellar` |
| Fur Vest | `chest_fur` |

### Gloves

| Part | Id |
|---|---|
| None | `gloves_none` |
| Leather Gloves | `gloves_leather` |
| Plated Gauntlet | `gloves_gauntlet` |
| Cloth Wraps | `gloves_wrap` |
| Fur Gloves | `gloves_fur` |
| Studded Gloves | `gloves_studded` |
| Leather Bracer | `gloves_bracer` |

### Belt

| Part | Id |
|---|---|
| None | `belt_none` |
| Pouch Belt | `belt_pouches` |
| Cloth Sash | `belt_sash` |
| Hip Guards | `belt_tassets` |
| Bandolier | `belt_bandolier` |
| Wide Buckle Belt | `belt_buckle` |
| Scabbard Sash | `belt_scabbard` |
| Rope Belt | `belt_rope` |

### Boots

| Part | Id |
|---|---|
| None | `boots_none` |
| Leather Boots | `boots_leather` |
| Steel Greaves | `boots_greaves` |
| Cloth Wraps | `boots_wrapped` |
| Sandals | `boots_sandal` |
| Fur Boots | `boots_fur` |
| Splint Greaves | `boots_splint` |
| Cavalier Boots | `boots_cavalier` |

### Cape

| Part | Id |
|---|---|
| Cape | `cape` |
| Capelet | `cape_short` |
| Tattered Cape | `cape_tattered` |
| Fur Cape | `cape_fur` |
| Long Scarf | `cape_scarf` |
| Half Cloak | `cape_half` |

### Back

| Part | Id |
|---|---|
| None | `back_none` |
| Arrow Quiver | `back_quiver` |
| Travel Pack | `back_pack` |
| Greatsword | `back_greatsword` |
| Round Shield | `back_shield` |
| Scroll Case | `back_scroll` |
| War Banner | `back_banner` |
| Lute | `back_lute` |

### Weapon

| Part | Id |
|---|---|
| Broadsword | `weapon_a` |
| Axe | `weapon_b` |
| Spear | `weapon_c` |
| Saber | `weapon_d` |
| Rapier | `weapon_e` |
| Scimitar | `weapon_f` |
| Greatsword | `weapon_g` |
| Battle Axe | `weapon_h` |
| War Hammer | `weapon_i` |
| Halberd | `weapon_j` |
| Katana | `weapon_k` |
| Great Axe | `weapon_l` |
| Horned Axe | `weapon_m` |
| Mage Staff | `weapon_n` |

### Shield

| Part | Id |
|---|---|
| Round Shield | `shield_a` |
| Kite Shield | `shield_b` |
| Buckler | `shield_buckler` |
| Wooden Shield | `shield_wood` |
| Tower Shield | `shield_tower` |
| Crescent Shield | `shield_crescent` |
| Spiked Shield | `shield_spiked` |

## Colors

| Palette | Id |
|---|---|
| Blue Silver | `blue_silver` |
| Black Gold | `black_gold` |
| Green Brown | `green_brown` |
| Crimson Gold | `crimson_gold` |
| Violet Silver | `violet_silver` |
| White Blue | `white_blue` |
| Mud Grey | `mud_grey` |

A color of your own is written as its hex value, for example `#395438`.

Skin tones: `default` (Light), `pale`, `tan`, `brown` and `deep`.

## Recipes

A saved hero keeps its combination as one line of text on its `HeroUnit`:

```
Outfit=base Headgear=headgear_helm Hair=hair_ponytail Cape=cape Weapon=weapon_a
Skin=tan Outfit=outfit_c:black_gold Hair=hair_ponytail:black_gold Chest=chest_plate Weapon=weapon_j
```

- Each entry is `Slot=part`, with an optional `:palette`. `Skin=` sets the skin tone.
- The slot ids are `Outfit`, `Headgear`, `Hair`, `Face`, `Pauldron`, `Chest`, `Gloves`, `Belt`, `Boots`, `Cape`, `Back`, `Weapon`, `Shield`.
- A recipe that names a part the package does not have loads with that slot empty and a warning.

Read one in code with `HeroRecipe.Parse(text)`.

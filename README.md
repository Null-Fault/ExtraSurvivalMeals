<<<<<<< Updated upstream
# ExtraSurvivalMeals
Rimworld mod. Expands the types of survival meals, quality, and is an XML only mod. Intended to be balanced and as similar to native as possible without introducing any new assets. Similar to BetterSurvivalMeals and other survival meal mods, but XML only.
=======
# Extra Survival Meals

A 100% XML-only RimWorld 1.7 mod that expands packaged survival meals across **simple**, **fine**, and **lavish** tiers, including **vegetarian** and **carnivore** variants for each—balanced with vanilla-style preservation overhead so fresh colony meals remain worthwhile.

## Features

- **9 Packaged Survival Meals**: Simple, fine, and lavish tiers, plus vegetarian and carnivore variants for each, with single (`x1`) and bulk (`x4`) recipes.
- **Vanilla-Style Preservation Overhead**:
  - **+20% ingredient waste** across every tier compared to perishable meals (matching vanilla's `0.50 → 0.60` preservation ratio).
  - **+50% cooking work** (`450 / 675 / 1200`), keeping vanilla's **20% bulk speed discount** (`1440 / 2160 / 3840`).
  - **Cooking skill progression**: **8** (Simple, matching vanilla), **9** (Fine), and **10** (Lavish, compatible with Biotech Fabricor mechanoids).
  - **Balanced Market Values (`24 / 28 / 50`)**: Tuned to vanilla `MealSurvivalPack` silver-per-work ratios to prevent trade exploits and raid-wealth inflation.
  - **Smart Food Optimality (`-5 / -43 / -97`)**: Offset against Fine (`+5`) and Lavish (`+12`) mood bonuses so colonists prefer eating fresh colony meals at home while still prioritizing higher-tier survival meals on caravans.
- **Vanilla & Mod Integration**:
  - Patches vanilla `MealSurvivalPack` (`CookMealSurvival` / `CookMealSurvivalBulk`) into the simple packaged survival meal so existing saves, starting scenarios, traders, and quests integrate seamlessly.
  - Dynamically injects all 16 new recipes into any vanilla or modded stove that supports `CookMealSurvival` (`ElectricStove`, `FueledStove`, and modded stoves).
  - Adds occasional small stocks of fine and lavish survival meals to traders that carry `MealSurvivalPack`.
- **DLC-Ready**:
  - **Ideology**: Vegetarian and carnivore survival meals set `noIngredientsFoodKind` (`NonMeat` / `Meat`) on `CompProperties_Ingredients`, matching vanilla vegetarian and carnivore meals.
  - **Royalty**: Fine and lavish survival meals satisfy noble title food requirements.
  - **Anomaly & Biotech**: Inherits `CompProperties_MetalhorrorInfectible` and `Meat_Twisted` filters cleanly; all recipes remain within Fabricor skill limits (`≤ 10`).
- **100% XML-Only Visuals**: Uses the vanilla survival meal sprite (`Things/Item/Meal/SurvivalPack`) with distinct XML `<color>` and `<uiIconColor>` tints—no custom textures or C# assemblies required.
- **Research Prerequisite**: All survival meal recipes require the **Packaged Survival Meal** research project.

## Meal Matrix

| Meal | DefName | Tier | Variant | Nutrition | Work (x1 / x4) | Skill | Ingredients (x1 / x4) | Mood | Market Value | Optimality Offset | Color Tint |
|---|---|---|---|---:|---:|---:|---|---:|---:|---:|---|
| Simple packaged survival meal | `MealSurvivalPack` *(patched)* | Simple | — | 0.9 | 450 / 1440 | 8 | 0.60 / 2.40 raw food | 0 | 24 | -5 | Vanilla tan |
| Vegetarian simple packaged survival meal | `ESM_MealSurvivalPackSimple_Veg` | Simple | Vegetarian | 0.9 | 450 / 1440 | 8 | 0.60 / 2.40 vegetarian ingredients | 0 | 24 | -5 | `(200, 255, 175)` light lime |
| Carnivore simple packaged survival meal | `ESM_MealSurvivalPackSimple_Meat` | Simple | Carnivore | 0.9 | 450 / 1440 | 8 | 0.60 / 2.40 meat | 0 | 24 | -5 | `(255, 190, 155)` peach |
| Fine packaged survival meal | `ESM_MealSurvivalPackFine` | Fine | — | 0.9 | 675 / 2160 | 9 | 0.30+0.30 / 1.20+1.20 protein + plant | +5 | 28 | -43 | `(135, 195, 255)` sky blue |
| Vegetarian fine packaged survival meal | `ESM_MealSurvivalPackFine_Veg` | Fine | Vegetarian | 0.9 | 675 / 2160 | 9 | 0.90 / 3.60 vegetarian ingredients | +5 | 28 | -43 | `(100, 240, 120)` leaf green |
| Carnivore fine packaged survival meal | `ESM_MealSurvivalPackFine_Meat` | Fine | Carnivore | 0.9 | 675 / 2160 | 9 | 0.90 / 3.60 meat | +5 | 28 | -43 | `(255, 115, 115)` crimson red |
| Lavish packaged survival meal | `ESM_MealSurvivalPackLavish` | Lavish | — | 1.0 | 1200 / 3840 | 10 | 0.60+0.60 / 2.40+2.40 protein + plant | +12 | 50 | -97 | `(210, 145, 255)` royal lavender |
| Vegetarian lavish packaged survival meal | `ESM_MealSurvivalPackLavish_Veg` | Lavish | Vegetarian | 1.0 | 1200 / 3840 | 10 | 1.50 / 6.00 vegetarian ingredients | +12 | 50 | -97 | `(85, 235, 220)` jade teal |
| Carnivore lavish packaged survival meal | `ESM_MealSurvivalPackLavish_Meat` | Lavish | Carnivore | 1.0 | 1200 / 3840 | 10 | 1.50 / 6.00 meat | +12 | 50 | -97 | `(245, 95, 185)` ruby magenta |

## Installation

Copy the `About/`, `Defs/`, and `Patches/` folders (plus `LICENSE`/`README.md`, excluding `.git/`) into a `RimWorld/Mods/ExtraSurvivalMeals/` directory and enable **Extra Survival Meals** in the in-game Mod Manager.

## License

Licensed under the [MIT License](LICENSE).
>>>>>>> Stashed changes

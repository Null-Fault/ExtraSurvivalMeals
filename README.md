# Extra Survival Meals

A 100% XML-only RimWorld 1.7 mod that expands packaged survival meals across **simple**, **fine**, and **lavish** tiers, including **vegetarian** and **carnivore** variants for fine and lavish meals—matching native meal structure with vanilla-style preservation overhead so fresh colony meals remain worthwhile.

## Features

- **7 Packaged Survival Meals**: Simple, fine, and lavish tiers, plus vegetarian and carnivore variants for fine and lavish (matching native RimWorld meals), with single (`x1`) and bulk (`x4`) recipes.
- **Vanilla-Style Preservation Overhead**:
  - **+20% ingredient waste** across every tier compared to perishable meals (matching vanilla's `0.50 → 0.60` preservation ratio).
  - **Progressive `×1.5` cooking work** (`600 / 900 / 1350`), with **no bulk work discount** (`2400 / 3600 / 5400`, matching native perishable bulk meals so fresh colony meals remain far faster to cook).
  - **Cooking skill progression**: **8** (Simple, matching vanilla), **9** (Fine), and **10** (Lavish, compatible with Biotech Fabricor mechanoids).
  - **Progressive `×1.5` Market Values (`16 / 24 / 36`) + `0.45` Sell Price Multiplier**: Keeps trader buy prices and colony wealth realistic while capping effective sell value (`7.2 / 10.8 / 16.2`) strictly below every recipe's raw ingredients—eliminating crop, vegetarian lavish, and cheap-meat laundering exploits.
  - **Smart Food Optimality (`-5 / -43 / -97`)**: Offset against Fine (`+5`) and Lavish (`+12`) mood bonuses so colonists prefer eating fresh colony meals at home while still prioritizing higher-tier survival meals on caravans.
- **Vanilla & Mod Integration**:
  - Patches vanilla `MealSurvivalPack` (`CookMealSurvival` / `CookMealSurvivalBulk`) into the simple packaged survival meal so existing saves, starting scenarios, traders, and quests integrate seamlessly.
  - Dynamically injects all new recipes into any vanilla or modded stove that supports `CookMealSurvival` (`ElectricStove`, `FueledStove`, and modded stoves).
  - Adds occasional small stocks of fine and lavish survival meals to traders that carry `MealSurvivalPack`.
- **DLC-Ready**:
  - **Ideology**: Vegetarian and carnivore survival meals set `noIngredientsFoodKind` (`NonMeat` / `Meat`) on `CompProperties_Ingredients`, matching vanilla vegetarian and carnivore meals.
  - **Royalty**: Fine and lavish survival meals satisfy noble title food requirements.
  - **Anomaly & Biotech**: Inherits `CompProperties_MetalhorrorInfectible` and `Meat_Twisted` filters cleanly; all recipes remain within Fabricor skill limits (`≤ 10`).
- **Optional XML Extensions Support**: When [XML Extensions](https://steamcommunity.com/sharedfiles/filedetails/?id=2574315206) (`imranfish.xmlextensions`) is active, an in-game Mod Settings menu is loaded via `LoadFolders.xml` to toggle preservation overhead, smart food optimality, and trader stock, or adjust cooking skill requirements, market values, and sell price multiplier (no hard dependency if XML Extensions is not installed).
- **100% XML-Only Visuals**: Uses the vanilla survival meal sprite (`Things/Item/Meal/SurvivalPack`) with distinct XML color tints for both map graphics and UI icons—no custom textures or C# assemblies required.
- **Research Prerequisite**: All survival meal recipes require the **Packaged Survival Meal** research project.

## Meal Matrix

| Meal | DefName | Tier | Variant | Nutrition | Work (x1 / x4) | Skill | Ingredients (x1 / x4) | Mood | Market Value | Sell Factor | Optimality Offset | Color Tint |
|---|---|---|---|---:|---:|---:|---|---:|---:|---:|---:|---|
| Simple packaged survival meal | `MealSurvivalPack` *(patched)* | Simple | — | 0.9 | 600 / 2400 | 8 | 0.60 / 2.40 raw food | 0 | 16 | 0.45 | -5 | Vanilla tan |
| Fine packaged survival meal | `ESM_MealSurvivalPackFine` | Fine | — | 0.9 | 900 / 3600 | 9 | 0.30+0.30 / 1.20+1.20 protein + plant | +5 | 24 | 0.45 | -43 | `(175, 140, 210)` warm taupe-brown |
| Vegetarian fine packaged survival meal | `ESM_MealSurvivalPackFine_Veg` | Fine | Vegetarian | 0.9 | 900 / 3600 | 9 | 0.90 / 3.60 vegetarian ingredients | +5 | 24 | 0.45 | -43 | `(120, 255, 55)` bright lime green |
| Carnivore fine packaged survival meal | `ESM_MealSurvivalPackFine_Meat` | Fine | Carnivore | 0.9 | 900 / 3600 | 9 | 0.90 / 3.60 meat | +5 | 24 | 0.45 | -43 | `(255, 75, 35)` bright scarlet red |
| Lavish packaged survival meal | `ESM_MealSurvivalPackLavish` | Lavish | — | 1.0 | 1350 / 5400 | 10 | 0.60+0.60 / 2.40+2.40 protein + plant | +12 | 36 | 0.45 | -97 | `(255, 175, 10)` vivid amber-gold |
| Vegetarian lavish packaged survival meal | `ESM_MealSurvivalPackLavish_Veg` | Lavish | Vegetarian | 1.0 | 1350 / 5400 | 10 | 1.50 / 6.00 vegetarian ingredients | +12 | 36 | 0.45 | -97 | `(20, 140, 75)` deep forest green |
| Carnivore lavish packaged survival meal | `ESM_MealSurvivalPackLavish_Meat` | Lavish | Carnivore | 1.0 | 1350 / 5400 | 10 | 1.50 / 6.00 meat | +12 | 36 | 0.45 | -97 | `(150, 22, 10)` deep crimson |

## Installation

- **Steam Workshop (Recommended)**: Subscribe to [Extra Survival Meals on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3867070863) and enable **Extra Survival Meals** in the in-game Mod Manager.
- **Manual Installation**: Clone this repository directly into your `RimWorld/Mods/` directory (`git clone https://github.com/Null-Fault/ExtraSurvivalMeals.git`)—or download and extract the ZIP into `RimWorld/Mods/ExtraSurvivalMeals/`—and enable **Extra Survival Meals** in the in-game Mod Manager.

## License

Licensed under the [MIT License](LICENSE).

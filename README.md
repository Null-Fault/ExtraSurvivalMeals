# Extra Survival Meals

A 100% XML-only RimWorld 1.7 mod that expands packaged survival meals across **simple**, **fine**, and **lavish** tiers—including **vegetarian** and **carnivore** variants for fine and lavish meals—matching RimWorld's native meal structure with vanilla-style preservation overhead so fresh colony meals remain worthwhile.

## Features

- **7 Packaged Survival Meals (14 Stove Recipes)**:
  - Simple, fine, and lavish tiers, plus vegetarian and carnivore variants for fine and lavish meals, each with single (`x1`) and bulk (`x4`) recipes.
  - All survival meal recipes require the **Packaged Survival Meal** research project (`PackagedSurvivalMeal`).
- **Vanilla `MealSurvivalPack` Integration**:
  - Patches vanilla `MealSurvivalPack` (`CookMealSurvival` / `CookMealSurvivalBulk`) into the **simple packaged survival meal** so existing saves, starting scenarios, traders, backstories, and quests integrate seamlessly.
  - Updates `CookMealSurvival` / `CookMealSurvivalBulk` ingredients from vanilla's protein + plant split (`0.30 + 0.30`) to any raw food (`0.60` / `2.40` `FoodRaw`), matching the Simple meal tier.
- **Vanilla-Style Preservation Overhead**:
  - **+20% ingredient cost** across every tier compared to perishable meals (matching vanilla's `0.50 → 0.60` preservation ratio).
  - **Uniform `×1.5` cooking work** (`450 / 675 / 1200` vs. perishable `300 / 450 / 800`, keeping vanilla's `450` Simple Survival work), with **no bulk work discount** (`1800 / 2700 / 4800`, matching perishable bulk meals rather than vanilla's `1440` bulk survival meal work).
  - **Cooking skill progression**: **8** (Simple, matching vanilla), **9** (Fine), and **10** (Lavish, compatible with Biotech Fabricor mechanoids).
  - **Vanilla-aligned `×1.2` Market Values (`18 / 24 / 48`) + `0.65` Sell Price Multiplier**: Scales strictly above perishable meals (`15 / 20 / 40`) in line with `+20%` ingredient costs while capping effective sell bases (`11.7 / 15.6 / 31.2`) below normal crops, mixed fine ingredients, and vegetarian lavish recipes.
  - **Smart Food Optimality (`-5 / -43 / -97`)**: Offsets Fine (`+5` mood → `+40` optimality) and Lavish (`+12` mood → `+96` optimality) bonuses down to **`-5 / -3 / -1` effective optimality**, keeping colonists eating fresh colony meals (`+16`) and pemmican (`+6`) at home while preferring higher-tier survival meals on caravans.
- **Stove & Trader Integration**:
  - Dynamically injects all 12 new recipes into any vanilla or modded stove whose `<recipes>` list includes `CookMealSurvival` (`ElectricStove`, `FueledStove`, and compatible modded stoves).
  - Groups all 14 survival meal recipes at the bottom of stove bill menus (`displayPriority` `2000`–`2013`), ordered Standard → Vegetarian → Carnivore.
  - Adds occasional small stocks of mixed fine (`-3~5`) and lavish (`-5~3`) survival meals to traders that explicitly stock `MealSurvivalPack` (Outlander visitors in vanilla). Mixed fine and lavish survival meals also appear in `FoodMeals` category traders (Outlander/Empire settlements and Orbital Bulk Goods traders), while vegetarian and carnivore variants are `Sellable`-only to avoid diluting trader food pools.
- **DLC Support**:
  - **Ideology**: Mixed survival meals set `splitTransferableFoodKind = true`; vegetarian and carnivore variants set `noIngredientsFoodKind` (`NonMeat` / `Meat`) on `CompProperties_Ingredients`. Lavish survival meals are excluded from `BiosculpterPod` default nutrition storage filters (matching vanilla `MealLavish*`).
  - **Royalty**: Fine (`MealFine`) and lavish (`MealLavish`) survival meals satisfy noble title meal requirements.
  - **Biotech**: All recipes remain at or below Cooking skill `10` for Fabricor mechanoids, and lavish survival meals are excluded from `GrowthVat` default nutrition storage filters (plus any modded building that excludes `MealLavish`).
  - **Anomaly**: Inherits `CompProperties_MetalhorrorInfectible` and default `Meat_Twisted` recipe exclusions from vanilla meal bases.
- **100% XML-Only Visuals**: Reuses the vanilla survival meal graphic (`Things/Item/Meal/SurvivalPack`, `Graphic_MealVariants`) with distinct XML color tints on both map sprites and UI icons—no custom textures or C# assemblies required.
- **Optional XML Extensions Settings**: When [XML Extensions](https://steamcommunity.com/sharedfiles/filedetails/?id=2574315206) (`imranfish.xmlextensions`) is active, an in-game Mod Settings menu is loaded automatically via `LoadFolders.xml` (no hard dependency if not installed).

## Meal Matrix

All packaged survival meals share `Mass = 0.3`, `StackLimit = 10`, `DeteriorationRate = 0.25`, `MaxHitPoints = 50`, `SellPriceFactor = 0.65`, `optimalityOffsetFeedingAnimals = -100`, `allowedArchonexusCount = 40`, and never rot.

| Meal | DefName | Nutrition | Work (x1 / x4) | Skill | Ingredients (x1 / x4) | Mood | Market Value | Tradeability | Optimality Offset (Eff.) | Color Tint (on tan sprite) |
|---|---|---:|---:|---:|---|---:|---:|---|---:|---|
| Simple packaged survival meal | `MealSurvivalPack` *(patched)* | 0.9 | 450 / 1800 | 8 | 0.60 / 2.40 raw food (`FoodRaw`) | 0 | 18 | `All` | -5 (-5) | Vanilla tan |
| Fine packaged survival meal | `ESM_MealSurvivalPackFine` | 0.9 | 675 / 2700 | 9 | 0.30+0.30 / 1.20+1.20 protein + plant | +5 | 24 | `All` | -43 (-3) | `(175, 140, 210)` warm taupe-brown |
| Vegetarian fine packaged survival meal | `ESM_MealSurvivalPackFine_Veg` | 0.9 | 675 / 2700 | 9 | 0.90 / 3.60 vegetarian ingredients | +5 | 24 | `Sellable` | -43 (-3) | `(120, 255, 55)` bright lime green |
| Carnivore fine packaged survival meal | `ESM_MealSurvivalPackFine_Meat` | 0.9 | 675 / 2700 | 9 | 0.90 / 3.60 meat | +5 | 24 | `Sellable` | -43 (-3) | `(255, 75, 35)` bright scarlet red |
| Lavish packaged survival meal | `ESM_MealSurvivalPackLavish` | 1.0 | 1200 / 4800 | 10 | 0.60+0.60 / 2.40+2.40 protein + plant | +12 | 48 | `All` | -97 (-1) | `(255, 175, 10)` vivid amber-gold |
| Vegetarian lavish packaged survival meal | `ESM_MealSurvivalPackLavish_Veg` | 1.0 | 1200 / 4800 | 10 | 1.50 / 6.00 vegetarian ingredients | +12 | 48 | `Sellable` | -97 (-1) | `(20, 140, 75)` deep forest green |
| Carnivore lavish packaged survival meal | `ESM_MealSurvivalPackLavish_Meat` | 1.0 | 1200 / 4800 | 10 | 1.50 / 6.00 meat | +12 | 48 | `Sellable` | -97 (-1) | `(150, 22, 10)` deep crimson |

## Mod Settings (Optional — XML Extensions)

If [XML Extensions](https://steamcommunity.com/sharedfiles/filedetails/?id=2574315206) is enabled, open **Options → Mod Settings → Extra Survival Meals** (restart RimWorld after changing values):

| Setting | Key | Type | Default | Range / Behavior |
|---|---|---|---:|---|
| Use vanilla-style preservation overhead | `ESM_PreservationOverhead` | Checkbox | `true` | `true`: `+20%` ingredients & `×1.5` work (`450 / 675 / 1200`, bulk `1800 / 2700 / 4800`). `false`: 1:1 perishable meal ingredient and work parity (`300 / 450 / 800`, bulk `1200 / 1800 / 3200`). |
| Simple survival meal optimality offset | `ESM_SimpleOptimality` | Slider | `-5` | `-150` to `50` |
| Fine survival meal optimality offset | `ESM_FineOptimality` | Slider | `-43` | `-150` to `50` |
| Lavish survival meal optimality offset | `ESM_LavishOptimality` | Slider | `-97` | `-150` to `50` |
| Simple survival meal cooking skill | `ESM_SimpleCookingSkill` | Slider | `8` | `0` to `15` |
| Fine survival meal cooking skill | `ESM_FineCookingSkill` | Slider | `9` | `0` to `15` |
| Lavish survival meal cooking skill | `ESM_LavishCookingSkill` | Slider | `10` | `0` to `15` |
| Simple survival meal market value | `ESM_SimpleMarketValue` | Slider | `18` | `10` to `60` |
| Fine survival meal market value | `ESM_FineMarketValue` | Slider | `24` | `15` to `80` |
| Lavish survival meal market value | `ESM_LavishMarketValue` | Slider | `48` | `25` to `120` |
| Survival meal sell price multiplier | `ESM_SellPriceFactor` | Slider | `0.65` | `0.10` to `1.00` |
| Add Fine and Lavish survival meals to traders | `ESM_TraderStock` | Checkbox | `true` | `true`: Outlander visitors occasionally stock Fine (`-3~5`) and Lavish (`-5~3`) survival meals, and settlements/orbital traders can stock mixed Fine/Lavish packs via `FoodMeals`. `false`: removes visitor stock entries and sets mixed Fine/Lavish packs to `Sellable`-only so no trader sells them (you can still sell yours). |

## Food Optimality Design (`FoodOptimalityEffectFromMoodCurve`)

RimWorld chooses what a hungry colonist eats via `FoodUtility.FoodOptimality`, which adds each meal's XML `optimalityOffsetHumanlikes` to the mood bonus evaluated through `FoodUtility.FoodOptimalityEffectFromMoodCurve` (`+8` optimality per positive mood point from `0` to `+100` mood):

| Meal | Mood Effect | Mood Optimality (`×8`) | XML `optimalityOffsetHumanlikes` | Effective Optimality |
|---|---:|---:|---:|---:|
| Fresh Simple / Fine / Lavish *(vanilla)* | `0` / `+5` / `+12` | `0` / `+40` / `+96` | `+16` | `+16` / `+56` / `+112` |
| Pemmican *(vanilla)* | `0` | `0` | `+6` | `+6` |
| **Lavish survival meal** | `+12` (`AteLavishMeal`) | `+96` | **`-97`** | **`-1`** |
| **Fine survival meal** | `+5` (`AteFineMeal`) | `+40` | **`-43`** | **`-3`** |
| **Simple survival meal** *(vanilla default)* | `0` | `0` | **`-5`** | **`-5`** |

- **Why `-5 / -43 / -97`?** Without offsetting `FoodOptimalityEffectFromMoodCurve`, Fine (`-5 + 40 = +35`) and Lavish (`-5 + 96 = +91`) survival meals would outscore fresh Simple (`+16`) and Fine (`+56`) colony meals, causing colonists at home to burn through emergency/caravan rations before eating perishable food.
- **Closest to native behavior:** Offsetting `-43` and `-97` pins all three survival tiers tightly around vanilla's `-5` survival meal baseline (`-5 / -3 / -1`), keeping them strictly below fresh colony meals (`+16`) and pemmican (`+6`) while preserving a clean **Lavish (`-1`) > Fine (`-3`) > Simple (`-5`)** preference order when only survival meals are available (such as on caravans).
- **Note on Ascetic pawns & customization:** Because XML offsets apply statically even when a trait or precept suppresses `AteFineMeal`/`AteLavishMeal` (e.g., Ascetic pawns), players who prefer higher survival-meal priority can adjust `ESM_SimpleOptimality`, `ESM_FineOptimality`, and `ESM_LavishOptimality` in XML Extensions settings.

## Installation

- **Steam Workshop (Recommended)**: Subscribe to [Extra Survival Meals on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3867070863) and enable **Extra Survival Meals** in the in-game Mod Manager.
- **Manual Installation**: Clone this repository into your `RimWorld/Mods/` directory (`git clone https://github.com/Null-Fault/ExtraSurvivalMeals.git`)—or download and extract the ZIP into `RimWorld/Mods/ExtraSurvivalMeals/`—and enable **Extra Survival Meals** in the in-game Mod Manager.
- **Load Order**: Load after `Ludeon.RimWorld` and `imranfish.xmlextensions` (if used).

## License

Licensed under the [MIT License](LICENSE).

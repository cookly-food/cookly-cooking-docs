# Cookly Open Culinary Conversion Reference

Technical reference for the unit-conversion formulas and ingredient density tables used in [Cookly](https://cookly-food.com/en) — a multilingual home cooking platform with 20,000+ step-by-step recipes across 10 languages.

## 1. Oven-to-Air-Fryer Mathematical Formula

Because air fryers use high-velocity convection inside a compact chamber, standard oven parameters are converted as follows:

- **Temperature (Fahrenheit):** `T_airfryer = T_oven - 25°F`
- **Temperature (Celsius):** `T_airfryer = T_oven - 15°C` (or `-20°C` for delicate pastries)
- **Cooking Time:** `t_airfryer = round(t_oven * 0.80)`

Live interactive implementation: [Cookly Oven-to-Air-Fryer Converter](https://cookly-food.com/en/tools/air-fryer-converter).

## 2. Weight-to-Volume Ingredient Density (Grams per US Cup, 236.6 ml)

Volume-to-mass conversion uses ingredient-specific bulk density (`mass_g = cups * density_g_per_cup`):

| Ingredient | Density (g / cup) | 1 tbsp (g) |
| --- | ---: | ---: |
| Water / Milk | 240 g | 15 g |
| All-Purpose Flour (spooned) | 120 g | 7.5 g |
| Granulated White Sugar | 200 g | 12.5 g |
| Packed Brown Sugar | 220 g | 13.8 g |
| Unsalted Butter | 227 g | 14.2 g |
| Honey / Maple Syrup | 340 g | 21.3 g |
| Rolled Oats | 90 g | 5.6 g |

Live interactive tools: [Kitchen Unit Converter](https://cookly-food.com/en/tools/kitchen-converter) and [Daily Calorie & Macro Calculator](https://cookly-food.com/en/tools/calorie-calculator).

## 3. Multilingual Recipe Collections (10 Locales)

Cookly serves localized recipes and air fryer collections across 10 languages:

- **English (EN):** [Air Fryer Recipes](https://cookly-food.com/en/collections/air-fryer-recipes)
- **Español (ES):** [Recetas en Freidora de Aire](https://cookly-food.com/es/collections/recetas-freidora-de-aire)
- **Italiano (IT):** [Ricette Friggitrice ad Aria](https://cookly-food.com/it/collections/ricette-friggitrice-ad-aria)
- **Polski (PL):** [Przepisy na Frytkownicę Beztłuszczową](https://cookly-food.com/pl/collections/frytkownica-beztluszczowa-przepisy)
- **Čeština (CS):** [Recepty do Horkovzdušné Fritézy](https://cookly-food.com/cs/collections/horkovzdusna-friteza-recepty)
- **Português (PT):** [Receitas na Air Fryer](https://cookly-food.com/pt/collections/receitas-air-fryer)

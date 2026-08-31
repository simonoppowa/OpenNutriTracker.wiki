# Calculations

This page documents **every internal calculation** OpenNutriTracker performs — daily calorie target, macronutrients, exercise calories, BMI, micronutrient references, water goal, and the smaller helper conversions. Each section states the exact formula as implemented in the app, the scientific source it is based on, and links to the source file so you can verify it yourself.

All calculation code lives in [`lib/core/utils/calc/`](https://github.com/simonoppowa/OpenNutriTracker/tree/main/lib/core/utils/calc) — it is deliberately kept in small, dependency-free classes so anyone can audit it.

## Table of Contents

1. [Introduction](#introduction)
2. [Daily Calorie Goal — Overview](#daily-calorie-goal--overview)
3. [Total Daily Energy Expenditure (TDEE)](#total-daily-energy-expenditure-tdee)
4. [Physical Activity Level (PAL) and PA Coefficients](#physical-activity-level-pal-and-pa-coefficients)
5. [Calorie Profiles for Non-Binary Users](#calorie-profiles-for-non-binary-users)
6. [Weight-Goal Adjustment](#weight-goal-adjustment)
7. [Target-Weight Taper (optional)](#target-weight-taper-optional)
8. [Low-Calorie Warning](#low-calorie-warning)
9. [Exercise Calories (MET)](#exercise-calories-met)
10. [Macronutrient Distribution](#macronutrient-distribution)
11. [Per-Meal Calorie Distribution](#per-meal-calorie-distribution)
12. [Body Mass Index (BMI)](#body-mass-index-bmi)
13. [Micronutrient Reference Values (DRI)](#micronutrient-reference-values-dri)
14. [Daily Water Goal](#daily-water-goal)
15. [Diary Day Rating](#diary-day-rating)
16. [Diary Day Boundary](#diary-day-boundary)
17. [Energy Units (kcal / kJ)](#energy-units-kcal--kj)
18. [Measurement Unit Conversions](#measurement-unit-conversions)

---

## Introduction

Internal calculations are based on recommendations from scientific institutions such as the Institute of Medicine (IOM, now the National Academies' Health and Medicine Division), the World Health Organization (WHO), and the European Food Safety Authority (EFSA). Each section below cites its specific source.

Two general conventions used throughout:

- **Age** is derived from the birthday you enter: `age = (days since birthday) ÷ 365`, rounded down.
- **Energy is always stored internally in kcal.** If you switch the app to kilojoules, values are converted for display only (see [Energy Units](#energy-units-kcal--kj)).

> **Disclaimer:** OpenNutriTracker is not a medical application. The formulas below are population-level estimates — individual needs vary. Consult a professional for personal dietary advice.

---

## Daily Calorie Goal — Overview

Source: [`calorie_goal_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/calorie_goal_calc.dart)

The calorie goal shown on the home screen is composed of four parts:

```
Daily kcal goal = TDEE
                + weight-goal adjustment   (see "Weight-Goal Adjustment"; optionally tapered)
                + manual kcal offset       (user-set in Settings → Calculations, 0 if unset)
                + exercise calories        (sum of today's logged activities)
```

Notes on each part:

- **TDEE** is your estimated maintenance energy — the next section explains it in full.
- **Weight-goal adjustment** is the deficit or surplus that moves you toward your goal (lose / maintain / gain).
- **Manual kcal offset** lets you shift the computed goal by a fixed amount if you know your needs differ from the estimate.
- **Exercise calories** are added *on top of* the goal. Logging a workout raises the day's calorie budget by the burned amount, so your planned deficit/surplus relative to your true expenditure stays constant whether or not you exercise.

The "calories left" number on the home screen is simply:

```
kcal left = daily kcal goal − kcal eaten today
```

---

## Total Daily Energy Expenditure (TDEE)

Source: [`tdee_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/tdee_calc.dart)

TDEE is the total energy a person uses per day. OpenNutriTracker uses the **IOM 2005 equations** from *Dietary Reference Intakes for Energy, Carbohydrate, Fiber, Fat, Fatty Acids, Cholesterol, Protein, and Amino Acids*, p. 204 ([National Academies Press, doi:10.17226/10490](https://doi.org/10.17226/10490)).

These are the equations for *normal-weight, overweight and obese adults ages 19 years and older*. Note where the brackets fall: **PA multiplies the weight and height terms together**, not the weight term alone.

**Male reference formula**

```
TDEE (kcal/day) = 864 − 9.72 × age
                + PA × (14.2 × weight (kg) + 503 × height (m))
```

**Female reference formula**

```
TDEE (kcal/day) = 387 − 7.31 × age
                + PA × (10.9 × weight (kg) + 660.7 × height (m))
```

where **PA** is the physical activity coefficient described in the next section.

**Worked example** — female profile, 28 years, 65 kg, 168 cm, "low active" (PA = 1.14):

```
TDEE = 387 − 7.31 × 28 + 1.14 × (10.9 × 65 + 660.7 × 1.68)
     = 387 − 204.68 + 1.14 × 1818.48
     = 182.32 + 2073.06
     ≈ 2255 kcal/day
```

> **Corrected in 2.2.0.** Up to and including 2.1.0 the app applied PA to the weight term only, leaving the height term unscaled. That produced a TDEE too low by `(PA − 1) × 503 × height` for the male reference and `(PA − 1) × 660.7 × height` for the female one — roughly 100 to 500 kcal/day, growing with height and activity level. Sedentary users were unaffected, because PA is 1.00 for them. Days already tracked keep the goal they were tracked against; only current and future goals changed. Reported in [#987](https://github.com/simonoppowa/OpenNutriTracker/issues/987).

**Age range.** The equations above are published for ages 19 and older. The app accepts ages 13+ and shows a notice below 19 saying the goal comes from adult reference equations, rather than silently substituting them.

**How accurate is this?** The IOM reports standard deviations of the residuals ranging from 182 to 321 kcal/day for these equations. The single number the app shows carries that uncertainty — treat it as a starting estimate to adjust from, not a measurement.

**Which formula applies to you:**

- Male profile → male formula
- Female profile → female formula
- Non-binary profile → see [Calorie Profiles for Non-Binary Users](#calorie-profiles-for-non-binary-users)

> **Note for auditors:** the IOM 2005 equations above are the only path to the calorie goal. Earlier versions also carried unused implementations of the Harris–Benedict (1918), revised Harris–Benedict (1984), Mifflin–St. Jeor (1990) and Schofield (1985) BMR equations plus a WHO/FAO/UNU-style `TDEE = BMR × PAL` variant; nothing called them, and they were removed in 2.2.0 rather than left looking active.

> **Verifying this yourself:** IOM 2005 Tables 5-29 and 5-30 (pp. 206–213) tabulate TEE for 30-year-old men and women by height and BMI, and the app's test suite checks its output against 26 of those printed cells. One trap if you do the same: those tables are *mixed*. Page 208 states that the normal-weight columns were computed with the p. 185 EER equations, and only the **BMI ≥ 25** columns use the p. 204 set documented here.

---

## Physical Activity Level (PAL) and PA Coefficients

Source: [`pal_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/pal_calc.dart)

During onboarding you pick one of four activity categories. The four categories and their PAL ranges come from IOM 2005 itself (pp. 185 and 204, the same pages as the equations). Each category maps to a representative **PAL value** (physical activity level), which is then translated into the **PA coefficient** the TDEE formula needs — and that coefficient differs slightly between the male and female formulas:

| Category | PAL value used | PA (male formula) | PA (female formula) |
|---|---|---|---|
| Sedentary | 1.25 | 1.00 | 1.00 |
| Low active | 1.5 | 1.12 | 1.14 |
| Active | 1.75 | 1.27 | 1.27 |
| Very active | 2.2 | 1.54 | 1.45 |

The underlying PAL→PA cut-offs (from the IOM tables) are: PAL < 1.4 → PA 1.0; 1.4 ≤ PAL < 1.6 → 1.12 (male) / 1.14 (female); 1.6 ≤ PAL < 1.9 → 1.27; PAL ≥ 1.9 → 1.54 (male) / 1.45 (female).

The **PAL values** in the middle column (1.25 / 1.5 / 1.75 / 2.2) are *not* from a published table — no source prints that set. They are representatives this project picked inside each IOM band, and each one lands in its intended band, so the category → PA mapping is unaffected by the choice. The **PA coefficients** on the right are published, on p. 204.

The activity category describes your **baseline lifestyle** (job, daily movement). Individual workouts are *not* part of it — they are logged separately and credited via the [MET calculation](#exercise-calories-met).

---

## Calorie Profiles for Non-Binary Users

Sources: [`tdee_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/tdee_calc.dart), [`calories_profile_entity.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/domain/entity/calories_profile_entity.dart)

The published energy equations are sex-stratified and there is no published non-binary baseline. Rather than silently picking one, the app decouples *self-identification* from the *formula reference body chemistry*. Users with a non-binary profile can choose a **calories profile**:

| Calories profile | What is calculated |
|---|---|
| **Averaged** (default) | The mean of the male-formula and female-formula results: `(TDEE_male + TDEE_female) / 2`. Each half uses its own PA coefficient (male PA in the male half, female PA in the female half). |
| **Estrogen-typical** | The female reference formula. |
| **Testosterone-typical** | The male reference formula. |

The averaged default is a comfort-and-privacy choice, not a statistical claim: it produces a neutral midpoint bounded by the two reference outputs and lets a user get started without disclosing their hormone profile. The same profile selection is reused consistently for the [water goal seed](#daily-water-goal), the [low-calorie warning floor](#low-calorie-warning), and the [micronutrient references](#micronutrient-reference-values-dri), so the reference body chemistry is only stated once. The manual kcal offset in Settings remains available for fine-tuning in every case.

---

## Weight-Goal Adjustment

Source: [`calorie_goal_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/calorie_goal_calc.dart)

The adjustment added to TDEE depends on how you configured your goal:

**1. Simple goal (default):**

| Goal | Adjustment |
|---|---|
| Lose weight | −500 kcal/day |
| Maintain weight | 0 kcal/day |
| Gain weight | +500 kcal/day |

**2. Weekly rate goal (if you set a kg-per-week rate in Profile):**

```
Adjustment (kcal/day) = weekly rate (kg/week) × 1100
```

The factor 1100 comes from the common approximation that 1 kg of body fat stores ≈ 7700 kcal, spread over 7 days: `7700 ÷ 7 = 1100 kcal/day per kg/week`. The rate slider ranges from −1.0 kg/week (lose) to +1.0 kg/week (gain) in 0.25 kg steps, so the adjustment ranges from −1100 to +1100 kcal/day. When a weekly rate is set, it **replaces** the flat ±500 value.

---

## Target-Weight Taper (optional)

Source: [`calorie_goal_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/calorie_goal_calc.dart) (`applyTargetWeightTaper`)

If you set a **target weight** in your profile, you can additionally enable a taper (off by default). It gradually scales the weight-goal adjustment down as your current weight approaches the target, so the final stretch becomes maintenance rather than an abrupt jump. With `distance = |target weight − current weight|`:

| Situation | Effective adjustment |
|---|---|
| Taper disabled, no target weight set, or goal is "maintain" | full adjustment (taper does nothing) |
| Target already reached or overshot (direction-aware) | 0 (maintenance) |
| distance ≤ 1 kg | 0 (maintenance) |
| distance ≥ 5 kg | full adjustment |
| 1 kg < distance < 5 kg | linear interpolation: `adjustment × (distance − 1) / (5 − 1)` |

"Direction-aware" means: for a lose-weight goal the target counts as reached once current weight ≤ target; for a gain-weight goal once current weight ≥ target.

**Example:** goal −500 kcal/day, target 70 kg, current 73 kg → distance 3 kg → factor (3−1)/4 = 0.5 → effective adjustment −250 kcal/day.

---

## Low-Calorie Warning

Sources: [`calorie_goal_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/calorie_goal_calc.dart), [`ranges_const.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/bounds/ranges_const.dart)

If the computed daily goal falls **below** a research-backed minimum, the app shows a non-blocking warning card suggesting you consult a professional. The goal is *not* clamped — the warning is informational only.

| Reference profile | Floor |
|---|---|
| Male, or non-binary with testosterone-typical profile | 1500 kcal/day |
| Female, non-binary with estrogen-typical profile, or non-binary with averaged/unset profile | 1200 kcal/day |

The figures follow the commonly cited safe minimums for sustained intake ([Harvard Health](https://www.health.harvard.edu/healthy-aging-and-longevity/calorie-counting-made-easy)). A goal sitting *exactly* on the floor does not trigger the warning. Non-binary users on the averaged profile use the lower floor because their TDEE is itself a midpoint.

---

## Exercise Calories (MET)

Source: [`met_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/met_calc.dart)

The [Metabolic Equivalent of Task (MET)](https://en.wikipedia.org/wiki/Metabolic_equivalent_of_task) quantifies the energy cost of a physical activity relative to sitting at rest (1 MET ≈ 3.5 ml O₂ per kg body weight per minute). Calories burned by a logged activity are computed as:

```
kcal burned = MET × weight (kg) × duration (min) ÷ 60
```

**Example:** an activity with MET 8.0, body weight 70 kg, 30 minutes → `8.0 × 70 × 0.5 = 280 kcal`.

The MET values for the selectable activities are taken from the **2024 Adult Compendium of Physical Activities** (Herrmann et al., [PMID 38242596](https://pubmed.ncbi.nlm.nih.gov/38242596/)). Burned calories are added to the day's calorie goal (see [overview](#daily-calorie-goal--overview)).

---

## Macronutrient Distribution

Source: [`macro_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/macro_calc.dart)

Macronutrient gram targets are derived from the daily calorie goal. The energy densities follow WHO, *Obesity: Preventing and Managing the Global Epidemic*, p. 104 (ISBN 92-4-120894-5):

| Macronutrient | Energy density | Default share of calorie goal |
|---|---|---|
| Carbohydrates | 4 kcal/g | 60 % |
| Fats | 9 kcal/g | 25 % |
| Proteins | 4 kcal/g | 15 % |

The gram goal for each macronutrient is:

```
gram goal = (daily kcal goal × share) ÷ energy density (kcal/g)
```

The default 60/25/15 split can be **fully customized** in Settings → Calculations; your custom percentages then replace the defaults in the formula above.

**Worked example** with a 2100 kcal goal and default shares:

```
Carbs:   2100 × 0.60 ÷ 4 = 315.0 g
Fat:     2100 × 0.25 ÷ 9 ≈  58.3 g
Protein: 2100 × 0.15 ÷ 4 ≈  78.8 g
```

---

## Per-Meal Calorie Distribution

Source: [`config_entity.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/domain/entity/config_entity.dart)

The suggested calorie target for each meal is a percentage share of the daily goal:

```
meal target = daily kcal goal × meal share (%) ÷ 100
```

| Meal | Default share |
|---|---|
| Breakfast | 30 % |
| Lunch | 40 % |
| Dinner | 20 % |
| Snacks | 10 % |

The defaults sum to 100 % and are a practical starting point, not a medical prescription. They can be customized in Settings.

---

## Body Mass Index (BMI)

Source: [`bmi_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/bmi_calc.dart)

[BMI](https://en.wikipedia.org/wiki/Body_mass_index) is calculated from height and weight:

```
BMI = weight (kg) ÷ height (m)²
```

The nutritional status shown next to the value follows the [WHO classification](https://www.who.int/europe/news-room/fact-sheets/item/a-healthy-lifestyle---who-recommendations):

| BMI | Classification |
|---|---|
| < 18.5 | Underweight |
| 18.5 – 24.9 | Normal weight |
| 25.0 – 29.9 | Pre-obesity |
| 30.0 – 34.9 | Obesity class I |
| 35.0 – 39.9 | Obesity class II |
| ≥ 40.0 | Obesity class III |

BMI is a population-level screening measure; it does not distinguish muscle from fat and is not a diagnosis.

---

## Micronutrient Reference Values (DRI)

Source: [`dri_reference.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/dri_reference.dart)

The daily nutrient panel (Settings → enable micronutrients) compares your intake against the **IOM Dietary Reference Intakes** ([summary tables](https://www.nationalacademies.org/our-work/summary-report-of-the-dietary-reference-intakes)). Three kinds of reference are used, and the panel labels them accordingly:

- **RDA** — Recommended Dietary Allowance (a target to reach)
- **AI** — Adequate Intake (used where the IOM publishes no RDA)
- **UL / CDRR** — an upper **limit**, not a target (only sodium uses this)

Values are banded by age and by the reference profile (see [Calorie Profiles](#calorie-profiles-for-non-binary-users) — non-binary users with the averaged profile get the midpoint of the male and female rows):

| Nutrient | Basis | Male reference | Female reference |
|---|---|---|---|
| Fiber | AI | 38 g (19–50 y), 30 g (51+ y) | 25 g (19–50 y), 21 g (51+ y) |
| Sodium | UL (limit) | 2300 mg (all ages) | 2300 mg (all ages) |
| Calcium | RDA | 1000 mg (19–70 y), 1200 mg (71+ y) | 1000 mg (19–50 y), 1200 mg (51+ y) |
| Iron | RDA | 8 mg (all ages) | 18 mg (19–50 y), 8 mg (51+ y) |
| Potassium | AI | 3400 mg (all ages) | 2600 mg (all ages) |
| Magnesium | RDA | 400 mg (19–30 y), 420 mg (31+ y) | 310 mg (19–30 y), 320 mg (31+ y) |
| Vitamin D | RDA | 15 µg (19–70 y), 20 µg (71+ y) | 15 µg (19–70 y), 20 µg (71+ y) |
| Vitamin B12 | RDA | 2.4 µg (all ages) | 2.4 µg (all ages) |

Additional notes:

- **Saturated fat and added sugar** have no IOM RDA/AI, so the panel shows those rows without a reference bar rather than inventing one.
- **Sodium** uses the 2019 Chronic Disease Risk Reduction intake (CDRR) — the same figure the FDA Daily Value uses — and is displayed as a *limit*.
- **Pregnancy and lactation** reference rows are not yet implemented; those users currently see the female 19–30 values. (App use during pregnancy/lactation is generally not recommended — see the disclaimer.)
- You can **override any nutrient target** with your own value in Settings → Calculations; your value then replaces the IOM reference for that nutrient.

---

## Daily Water Goal

Source: [`config_entity.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/domain/entity/config_entity.dart)

Unless you set your own goal, the water chip seeds a default derived from the **EFSA 2010 Adequate Intake** for total water (2.0 L/day for women, 2.5 L/day for men — *EFSA Journal* 2010;8(3):1459), minus the ~20 % EFSA attributes to moisture in food:

| Reference profile | Seed goal |
|---|---|
| Male / testosterone-typical | 1900 ml |
| Female / estrogen-typical | 1500 ml |
| Non-binary, averaged or unset | 1700 ml |

The popular "8 × 8 oz = 2 L of plain water" rule was deliberately *not* used: it has no scientific basis (Valtin 2002, *AJP-Regulatory* — the claim traces to a misread 1945 note that explicitly counted water contained in food). The seed values are also consistent with the [NHS Eatwell guidance](https://www.nhs.uk/live-well/eat-well/food-guidelines-and-food-labels/water-drinks-nutrition/) of 6–8 cups/glasses of fluid a day.

You can set any goal from **100 to 10 000 ml** in Settings → Calculations; a stored value outside that range is treated as corrupt and falls back to the seed.

---

## Diary Day Rating

Source: [`tracked_day_entity.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/domain/entity/tracked_day_entity.dart)

The diary calendar colors each tracked day by how close the tracked intake landed to that day's goal. A day counts as **on target** when:

```
intake < goal + 500 kcal   AND   intake > goal − 1000 kcal
```

In other words: overshooting the goal by 500 kcal or more, or undershooting it by 1000 kcal or more, marks the day as off target. The asymmetry is intentional — a moderate under-goal day is more tolerable than the same-sized overshoot, but a very large deficit is flagged too.

---

## Diary Day Boundary

Source: [`day_boundary_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/day_boundary_calc.dart)

By default a diary day runs from midnight to midnight. Night-shift workers and late eaters can move the day boundary in Settings → Calculations (hour and minute, e.g. 04:00). An entry logged *before* the boundary time is counted toward the **previous** day:

```
logical day of an entry = calendar date of (entry time − boundary offset)
```

Only the day grouping changes — timestamps are stored as real wall-clock times, and notification scheduling is unaffected. Meal, activity, and water entries all respect the same boundary.

---

## Energy Units (kcal / kJ)

Source: [`unit_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/unit_calc.dart)

All energy values are stored in kcal. When the kilojoule display option is enabled, values are converted with the thermochemical factor used by Open Food Facts, USDA FoodData Central, and EU food-labelling regulations:

```
kJ = kcal × 4.184        kcal = kJ ÷ 4.184
```

---

## Measurement Unit Conversions

Source: [`unit_calc.dart`](https://github.com/simonoppowa/OpenNutriTracker/blob/main/lib/core/utils/calc/unit_calc.dart)

For users of imperial units, the app converts with the standard factors:

| Conversion | Factor |
|---|---|
| Height | 1 inch = 2.54 cm; 1 foot = 30.48 cm |
| Body weight | 1 kg = 2.20462 lb; 1 stone = 14 lb |
| Food weight | 1 oz = 28.3495 g |
| Volume | 1 fl oz (US) = 29.5735 ml |

Display conventions: pounds are shown with one decimal, stone-and-pounds displays keep two decimals on the pounds part, and feet-and-inches displays round to the nearest whole inch (rolling 12 in over into the next foot). Conversions round-trip (e.g. lb → kg → lb) without drifting.


---

> **⚠️ Disclaimer:** OpenNutriTracker is **not a medical application**. All calculations on this page are population-level estimates, and all information — in the app and in this documentation — should be taken with caution: mistakes can happen, in the formulas, their implementation, and the underlying food data. Nothing here is medical advice. If you have any health concerns, or before making significant dietary changes, please consult a qualified professional. If you spot an error, please [open an issue](https://github.com/simonoppowa/OpenNutriTracker/issues).

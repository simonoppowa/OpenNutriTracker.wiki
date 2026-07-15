# OpenNutriTracker Wiki

Welcome! This wiki is the user- and contributor-facing documentation for **OpenNutriTracker** — a free, open-source calorie and nutrition tracker for iOS and Android, built with Flutter and licensed under the [GPLv3](https://github.com/simonoppowa/OpenNutriTracker/blob/main/LICENSE).

- 🌐 [Website](https://simonoppowa.github.io/OpenNutriTracker/) · 📦 [Source code](https://github.com/simonoppowa/OpenNutriTracker)
- 📱 [App Store](https://apps.apple.com/us/app/opennutritracker/id6451490901) · [Google Play](https://play.google.com/store/apps/details?id=com.opennutritracker.ont.opennutritracker)

## Wiki Pages

| Page | What you'll find there |
|---|---|
| [Calculations](Calculations) | Every formula the app uses — calorie goal, TDEE, macros, exercise calories, BMI, micronutrient references, water goal — with sources and links to the code. |
| [FAQ](FAQ) | Answers to common questions about data storage, privacy, syncing, food databases, and how tracking works. |
| [Contribution Guide](Contribution-Guide) | How to contribute code, translations, or bug reports — development setup, PR conventions, and the localization workflow. |

## What is OpenNutriTracker?

OpenNutriTracker is designed to make nutrition tracking simple without compromising your privacy. Whether you want to improve your health, lose or gain weight, or maintain a balanced diet, it gives you a minimalistic interface to log and analyze your daily nutrition — with **no ads, no subscriptions, no paid tier**, and all personal data stored **encrypted on your device**.

### Feature overview

**Tracking**
- **Food diary** — a calendar-driven diary split into breakfast, lunch, dinner, and snacks, with per-meal calorie targets (standard, OMAD, five-small-meals, Mediterranean, two-meal, or a custom split), drag-to-rearrange between meals, and sorting by time or macro contribution.
- **Food database search** — log against Open Food Facts plus a multi-source reference backend covering USDA FoodData Central and the German Bundeslebensmittelschlüssel (BLS). Sources are individually selectable in Settings → Food databases.
- **Barcode scanner** — scan packaged items for instant lookup, paste a barcode manually, or attach a barcode to your own custom meals so future scans recognize them.
- **Custom meals & recipes** — build one-off custom meals or save reusable recipes with photo, brand, and barcode; the recipe builder has its own ingredient picker with scanning.
- **Quick add** — when you already know the numbers, log a title plus kcal (and optional macros) directly, skipping the search flow.
- **Activities** — log workouts from a categorized activity catalogue (calories computed from MET values — see [Calculations](Calculations#exercise-calories-met)) or define custom activities with direct kcal entry.
- **Water tracker** — quick-add increments, an editable daily goal, and undo for the last entry.
- **Fasting timer** — an optional intermittent-fasting timer with a home-screen chip and completion notification.

**Insight**
- **Calorie & macro goals** — computed from your profile using published scientific equations, fully documented on the [Calculations](Calculations) page, and customizable (manual offset, macro split, per-meal shares).
- **Micronutrient panel** — day and week views for fiber, sodium, saturated fat, sugar, calcium, iron, potassium, vitamin D, vitamin B12, and magnesium, with optional reference bars from the IOM Dietary Reference Intake tables.
- **Weight history & trends** — weight log with a trend chart, a dashed line at your target weight, and an optional calorie-goal taper as you approach it.

**Comfort & data**
- **kcal or kJ** — switch the energy unit globally.
- **Material You & themes** — system accent color on Android 12+, sixteen built-in presets, adaptive app icons.
- **Export & import** — export your full diary, activities, and custom catalogue as a zip of JSON + CSV files, re-import it later, or share a single meal or activity to another phone as a QR code. The format is [documented](https://github.com/simonoppowa/OpenNutriTracker/blob/main/docs/export-format.md) so external tools can read it.
- **9 languages** — English, German, Czech, Italian, Polish, Slovak, Turkish, Ukrainian, and Chinese (Simplified).

### Privacy in one paragraph

All personal data is stored **locally on your device**, AES-encrypted. There is no account, no cloud sync, and no data sharing with third parties. The only network traffic is food-database lookups and — **only if you opt in** during onboarding — anonymous crash reports, which you can switch off at any time. See the [FAQ](FAQ#data--privacy) for details and the [privacy policy](https://www.iubenda.com/privacy-policy/53501884) for the formal version.

## Getting Help & Contact

- **Questions** — check the [FAQ](FAQ) first.
- **Bugs & feature requests** — [open an issue](https://github.com/simonoppowa/OpenNutriTracker/issues) on GitHub.
- **Contributing** — code, translations, and documentation improvements are all welcome; start with the [Contribution Guide](Contribution-Guide).

---

> **⚠️ Disclaimer:** OpenNutriTracker is **not a medical application**. All data provided is not validated and should be used with caution — mistakes can happen. Please maintain a healthy lifestyle and consult a professional if you have any problems. Use during illness, pregnancy, or lactation is not recommended.

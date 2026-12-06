# Calorie Calculator

A single-page, zero-dependency calorie calculator. Enter age, height, weight, activity level and goal to get a daily calorie target, BMR, TDEE, BMI and macro split — then log what you eat today.

Live: <https://cyrusskc2026-boop.github.io/calorie-calculator/>

## Languages

The UI ships in 4 languages. Switch with the control in the top-right corner; the choice is remembered in `localStorage`.

| Language | Code |
| --- | --- |
| English (default) | `en` |
| Traditional Chinese | `zh-Hant` |
| Simplified Chinese | `zh-Hans` |
| Japanese | `ja` |

Every label, activity option, BMI category, food name and placeholder follows the selected language, and search matches food names in all four languages.

## Features

- **BMR** — Mifflin-St Jeor equation, calculated separately for men and women
- **TDEE** — BMR × activity factor (1.2 sedentary to 1.9 very high)
- **Calorie target** — fat loss −18%, maintenance, muscle gain +12%
- **BMI** — Asian cut-offs (<18.5 underweight, 18.5–22.9 normal, 23–24.9 overweight, ≥25 obese) with a colour scale
- **Macros** — protein at 1.8 g per kg of body weight, fat at 27% of calories, the rest to carbohydrate
- **Food log** — 20 common Hong Kong foods and drinks; add or remove servings, totals update instantly against the target, searchable and clearable
- **Health guide**
  - Four derived metric chips: protein, fibre, water, daily steps
  - Three tabs (Training / Nutrition / Lifestyle) whose content adapts to the lose / maintain / gain goal
  - The Training tab includes a sample week split (strength / cardio / active / rest), with session counts and step targets set by goal
  - All icons are inline SVG — no image files are loaded
- Responsive layout for mobile and desktop; everything recalculates live, with no submit button

## Usage

Open `index.html` in a browser. No install, no server needed.

Optional local static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Project structure

```
calorie-calculator/
├── index.html    # all HTML / CSS / JS inlined in this one file
├── README.md
└── .gitignore
```

## Formulae

```
BMR (male)   = 10 × weight(kg) + 6.25 × height(cm) − 5 × age + 5
BMR (female) = 10 × weight(kg) + 6.25 × height(cm) − 5 × age − 161
TDEE         = BMR × activity factor
Target       = TDEE × (1 + goal adjustment)
```

## Disclaimer

These figures are statistical estimates. They ignore body-fat percentage, medical conditions, medication and individual metabolic differences, and the food values are typical serving references. Consult a doctor or a registered dietitian for advice that fits you.

## License

MIT
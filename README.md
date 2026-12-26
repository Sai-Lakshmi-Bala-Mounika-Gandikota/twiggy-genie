# Twiggy Genie

A constraint-aware food recommendation prototype built on 120 restaurants, 3,000 dishes, and 40 test intents.

## Repository Contents
- `restaurants.json` — Restaurant catalog (city, cuisine, open status, ratings, coordinates)
- `dishes.json` — Dish catalog linked via `restaurant_id` (diet type, Jain flag, spice level, allergens, price, prep time)
- `intents.json` — Evaluation prompts with user profiles and expected constraints
- `twiggy_genie.py` — Baseline matcher with diet/allergen/budget/prep filtering, confirmation guardrails, and safe fallbacks

## Key Behavior
- Enforces `confirm_before_order: true` before placing any order.
- Filters by city, open restaurants, diet (`veg`, `jain`), blocked allergens, budget (`max_total`), and prep time.
- Handles zero-match edge cases (such as Intent 34 in Hyderabad) transparently with a `fallback_reason` while preserving safety constraints.

## How to Run (Google Colab)
```bash
git clone [https://github.com/Sai-Lakshmi-Bala-Mounika-Gandikota/twiggy-genie.git](https://github.com/Sai-Lakshmi-Bala-Mounika-Gandikota/twiggy-genie.git)
%cd twiggy-genie
python twiggy_genie.py

# Pitch the 1 kg High-Protein Pizza

Entry for `u-rainaaprilia-pitch-the-1-kg-high-protein-pizza-ad5f47f0`
(make.fun, $2 winner-take-all).

## What it does

`main.ts` writes one short pitch (580 characters) to `/output/entry.txt`:
a 1 kg high-protein pizza built on Greek-yogurt dough, chicken breast,
low-fat mozzarella, turkey pepperoni and tomato sauce — 1,000g total,
about 180g of protein (18g per 100g), baked 20 minutes in a home oven
at 220°C.

## Protein math

| Ingredient | Weight | Protein |
|---|---|---|
| Greek yogurt | 250g | ~25g |
| Flour | 200g | ~20g |
| Chicken breast | 250g | ~78g |
| Low-fat mozzarella | 150g | ~36g |
| Turkey pepperoni | 100g | ~20g |
| Tomato sauce | 50g | ~1g |
| **Total** | **1,000g** | **~180g** |

## Run

```sh
node main.ts
```

Writes `/output/entry.txt` (UTF-8, 580 chars — inside the 1–600 gate).

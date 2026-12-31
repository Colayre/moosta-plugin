---
name: plan-dinners
description: Plans a family's dinners in Moosta around the days they are busy, using their own recipes first, then puts the ingredients on the shopping list. Use when the person wants dinners or meals planned for several days in their household.
---

# Plan the week's dinners

1. Call `get_household` for today's date there and who is eating.
2. Call `get_meal_plan` and `get_agenda` for the days asked about. When they don't say, use the next seven days.
3. Leave a day that already has dinner planned as it is, unless the person asks to change it. To swap one, use `change_meal`.
4. Call `find_recipes`. Prefer the family's own recipes. On a day with something on late, choose a quick meal or one that cooks by itself.
5. Show the plan, one line for each day, and say why a busy day got what it got. Ask before saving.
6. After a yes, call `plan_meals` once with every meal. Give `recipe` where there is one, because a meal with only a name has no ingredients to shop for.
7. If they want the shopping done too, call `shop_for_meals` for the same days.

Then say what was saved, from the answers: how many dinners, how many new things are on the list, and any meal with no recipe, whose ingredients were not added.

`get_meal_plan` names a meal that clashes with someone's diet. Read it again after saving. If there is a clash, say who it affects and offer another meal. Never tell someone a meal is safe for an allergy.

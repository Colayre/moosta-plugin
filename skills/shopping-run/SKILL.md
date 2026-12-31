---
name: shopping-run
description: Keeps a family's shopping list in Moosta up to date before and during a shop, adding what ran out and ticking off what was bought. Use when the person says what they need, what they already got, or asks what is left to buy for their household.
---

# Shopping run

One message can hold both kinds of thing. Sort it first:

- Ran out, or needed: call `add_list_items` once with all of them. Put how much in `amount`. Name a store only if the person did.
- Bought, or already in the house: call `check_off_items` once with all of them. Use the ids from `get_lists` when two items have similar names.

`remove_list_items` takes an item off for good, so keep it for things added by mistake, and ask first.

Then call `get_lists` for that list and answer with:

- What was added and what was ticked, in a sentence. Name anything that was already there, or that wasn't on the list to tick.
- What is still to get, grouped by store when the list has stores.

While someone is in the shop, keep each answer short. They are reading it with one hand.

Everyone in the household sees the same list, so an item may have been ticked by someone else. Trust the list over what was said earlier in the chat.

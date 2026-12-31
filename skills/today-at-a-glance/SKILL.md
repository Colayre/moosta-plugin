---
name: today-at-a-glance
description: Says what a family has on today or tomorrow from their Moosta household, and what still needs someone. Use when the person asks what is on, what is left to do or what the day looks like for their family or household.
---

# Today at a glance

1. Call `get_summary`. If it says the person is in more than one household, ask which one.
2. For a day it doesn't cover, call `get_agenda` for that day instead. For one person's day, keep to their events and chores.
3. Answer in this order, and leave out any part that is empty:
   - How many things are on, and the one that most needs someone, in a sentence.
   - The day in time order: the time, then the event. Put dinner last.
   - Chores still open, with whose they are. Say which are overdue.
4. Offer one next step at most, and only when something needs it: a chore waiting for approval, a night with no dinner, or a ride nobody is driving.

Looking changes nothing, so don't add, tick or move anything until the person asks.

Asking a group for a ride shows the event's name, time and place and the riders' first names to everyone in that group. Say so and get a yes before calling `post_ride`.

If Moosta answers with an error, tell the person its message in your own words and stop. Don't fill the gap with a guess.

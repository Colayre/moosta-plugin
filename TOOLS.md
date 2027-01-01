# Moosta's tools

What an AI app can do through Moosta's MCP server: 43 tools, of which 12 only read, 19 write and 12 are sensitive writes.

## Connect

- **Address:** `https://api.moosta.ai/mcp`, over streamable HTTP.
- **Sign-in:** OAuth 2.1 with PKCE, described at `https://api.moosta.ai/.well-known/oauth-protected-resource/mcp`. Ask for the scope `moosta:write`, and send `resource=https://api.moosta.ai/mcp`, or the token is refused.
- **Who can use it:** someone signed in to a Moosta household on the Family or Everything plan.
- **Read only:** in Moosta, under Settings, then Connections, a person can set an app to "Only see". Every tool that writes is then refused. They can also disconnect it.

## How tools are sorted

- **Read:** looks something up and changes nothing.
- **Write:** adds or changes something in the person's own household.
- **Sensitive write:** removes something for good, spends points, tells another family something, or sends a message to Moosta's makers. Ask the person every time.

No tool takes a payment. None can see where anyone is, read notes or email, change settings, or add and remove people.

## The household

| Tool | Kind | What it does | Inputs (required in bold) |
| --- | --- | --- | --- |
| `get_household` | Read | Who is in the family, today's date there, who is away, which meals they plan, and the groups they share with other families. A relationship nobody filled in is "not set": ask rather than guess. Call it first. | household |
| `get_summary` | Read | One short look at the household: what needs attention (overdue chores, chores waiting for approval, rides still needing a driver, dinners not planned in the next three days, meals that clash with someone's diet), today and tomorrow, events in the five days after, and how many things are open on each list. Good for a daily check-in or "what's going on?". A part with nothing in it is left out. Events from outside calendars and shared groups are not included. For more on one part use get_agenda, list_chores, get_rides, get_meal_plan or get_lists. | household |

## Chores

| Tool | Kind | What it does | Inputs (required in bold) |
| --- | --- | --- | --- |
| `list_chores` | Read | Chores and to-dos that are open or waiting for a parent's approval, with who each is for, when it is due and its points. With finishedSince, also the ones finished since that day. | person, dueBy, finishedSince, household |
| `add_chore` | Write | Adds a chore or to-do, once or repeating, for one person or for anyone. Adding the same open chore again for the same day and person doesn't make a second one, and notApplied names what you asked for that it doesn't have; use change_chore for that. | **title**, person, due, points, needsApproval, repeats, repeatOn, household |
| `complete_chore` | Write | Marks a chore done and says what points were earned, or that it now waits for approval. With undo, puts the one finished last back to do. Someone with their own Moosta sign-in has to finish their own chore. | **chore**, doneBy, undo, household |
| `change_chore` | Write | Edits a chore or to-do that is still to do. Only what is passed changes; everything else stays as it was. To tick it off, use complete_chore. | **chore**, newTitle, newPerson, newDue, points, needsApproval, repeats, repeatOn, household |
| `remove_chore` | Sensitive write | Removes a chore that is still to do, for good. A repeating chore stops repeating. If someone did it, use complete_chore instead. Say which chore will go, and get a yes, before calling this. | **chore**, household |
| `approve_chore` | Write | Approves a finished chore so its points are awarded. For a household admin, and only when they asked for it. | **chore**, household |

## Events

| Tool | Kind | What it does | Inputs (required in bold) |
| --- | --- | --- | --- |
| `get_agenda` | Read | The household's events, chores due and planned meals, day by day. An event over several days is listed on each day it covers, marked continuing after its first. A repeating chore is listed when it is next due; its later dates are marked expected, because Moosta makes each one when the last is done. Repeating events are filled in about five weeks ahead. Events from outside calendars the family subscribes to, and events in shared groups, are not included, so say so if someone asks whether a time is free. | from, days, household |
| `find_events` | Read | Searches events by words in their name or place, upcoming ones unless from says an earlier day. Repeating events are only filled in about five weeks ahead, and the answer says so when the search goes past that. For everything on certain days, use get_agenda. | **search**, from, to, household |
| `add_event` | Write | Puts an event on the household's calendar. Adding the same event again for the same day and time doesn't make a second one, and notApplied names what you asked for that it doesn't have; use change_event for that. | **title**, **date**, start, end, endDate, location, people, repeats, household |
| `change_event` | Write | Moves or edits an event. Only what is passed changes; everything else stays as it was. | **event**, on, newTitle, newDate, newStart, newEnd, newEndDate, allDay, newLocation, people, applyTo, household |
| `cancel_event` | Sensitive write | Removes an event for good. Say which event and day will go, and get a yes, before calling this. | **event**, on, applyTo, household |

## Lists

| Tool | Kind | What it does | Inputs (required in bold) |
| --- | --- | --- | --- |
| `get_lists` | Read | The household's shopping and other lists, with what is still to get or do on each: its amount, store, section, note, the planned meals it is for, and who added it and when, where Moosta knows. Ticked items are only counted, unless withTicked asks for them. | list, withTicked, household |
| `add_list_items` | Write | Adds one or many items to a list in one call. An item already on the list is left as it is and named in alreadyThere; when you asked for another amount or store, notApplied says which, and change_list_item can set it. An amount Moosta can't count, such as "5 cups or 2 lbs", is kept in the item's note. | **items**, list, household |
| `check_off_items` | Write | Ticks items off a list, or unticks them with undo, which puts them back on the list. Items that were already that way are named in unchanged. | **items**, list, undo, household |
| `remove_list_items` | Sensitive write | Takes items off a list for good. For something they bought, use check_off_items. Say what will go, and get a yes, before calling this. | **items**, list, household |
| `change_list_item` | Write | Edits one item on a list: its name, amount, store or note. Only what is passed changes. To tick it off, use check_off_items. | **item**, list, newText, newAmount, newStore, newNote, household |
| `add_list` | Write | Makes a new, empty list, such as a packing list. A list with the same name is left as it is, and notApplied says so if it is the other kind. | **name**, shopping, household |
| `rename_list` | Write | Gives a list a new name. What is on it stays. | **list**, **newName**, household |
| `remove_list` | Sensitive write | Removes a whole list and everything on it, for good. The household's main list can't be removed. Say which list and how many items will go, and get a yes, before calling this. | **list**, household |

## Meals and recipes

| Tool | Kind | What it does | Inputs (required in bold) |
| --- | --- | --- | --- |
| `get_meal_plan` | Read | What is planned to eat, day by day, with who cooks and any dietary clash. | from, days, household |
| `plan_meals` | Write | Plans one meal or several. A Moosta recipe the family hasn't used yet is saved to their recipes first. A meal already planned with the same name on that day isn't added twice, and notApplied names what you asked for that it doesn't have; a day that already has another meal keeps both, so use change_meal to swap one for another. | **meals**, household |
| `change_meal` | Write | Edits a meal on the plan: its day, name, recipe, cook, servings or notes. Only what is passed changes. The shopping list isn't updated; run shop_for_meals again for that. | **date**, title, meal, newDate, newMeal, newTitle, newRecipe, newCook, newServings, newNotes, household |
| `remove_meal` | Sensitive write | Takes one meal off the plan. Its recipe stays, and so do ingredients already on the shopping list. Say which meal will go, and get a yes, before calling this. | **date**, title, meal, household |
| `find_recipes` | Read | Searches the family's own recipes and Moosta's, by words in the name, ingredients or kind. Returns short entries; get_recipe has the steps. | search, maxMinutes, limit, skip, household |
| `get_recipe` | Read | One recipe in full: ingredients, steps, time and servings. | **recipe**, household |
| `save_recipe` | Write | Saves a new recipe to the family's own. A recipe with the same name is left as it is, and notApplied names what you asked for that it doesn't have; use change_recipe for that. Moosta's own recipes don't need saving; plan_meals does it. | **title**, **ingredients**, steps, servings, prepMinutes, cookMinutes, notes, sourceUrl, household |
| `change_recipe` | Write | Edits one of the family's own recipes. Only what is passed changes, but ingredients and steps each replace the whole of what was there, so read get_recipe first. Moosta's own recipes can't be edited. | **recipe**, newTitle, ingredients, steps, servings, prepMinutes, cookMinutes, notes, household |
| `remove_recipe` | Sensitive write | Removes one of the family's own recipes for good. Meals already planned with it stay on the plan, without its ingredients. Say which recipe will go, and get a yes, before calling this. | **recipe**, household |
| `shop_for_meals` | Write | Puts the ingredients of planned meals on the shopping list, adding amounts together. Things bought whole are rounded up, so half an onion is listed as 1. Running it again for the same days updates those items instead of adding them twice, and the answer says which amounts changed and which items went; items for meals get new ids each time. Optional ingredients are added too and named in optionalItems. Meals with no recipe are named in the answer, because nothing could be added for them. | from, days, list, household |

## Points and rewards

| Tool | Kind | What it does | Inputs (required in bold) |
| --- | --- | --- | --- |
| `get_rewards` | Read | Everyone's points, and the rewards points can be spent on with who can afford each. | household |
| `give_points` | Write | Adds points to someone, or takes them away with a negative number. For a household admin. Points for a finished chore come from complete_chore and approve_chore, so don't add them here too. | **person**, **points**, **reason**, **requestId**, household |
| `redeem_reward` | Sensitive write | Spends someone's points on a reward. Someone with their own Moosta sign-in can only spend their own, unless a household admin does it. | **person**, **reward**, **requestId**, household |
| `get_points_history` | Read | One person's points, newest first: what each was for and when. Someone who isn't a household admin can only see their own. | person, limit, household |
| `add_reward` | Write | Adds something the family can spend points on. For a household admin. A reward with the same name is left as it is, and notApplied names what you asked for that it doesn't have; use change_reward for that. | **name**, **cost**, description, household |
| `change_reward` | Write | Edits a reward. For a household admin. Only what is passed changes, and points already spent on it stay as they were. | **reward**, newName, newCost, newDescription, household |
| `remove_reward` | Sensitive write | Removes a reward for good. For a household admin. Points already spent on it are not given back. Say which reward will go, and get a yes, before calling this. | **reward**, household |

## Rides with other families

| Tool | Kind | What it does | Inputs (required in bold) |
| --- | --- | --- | --- |
| `get_rides` | Read | Rides other families in the household's groups have asked for, and the rides this household asked for with who is driving. | household |
| `post_ride` | Sensitive write | Asks the families in a group for a ride to or from an event on the household's calendar. Everyone in the group sees the event's name, time, place and the riders' first names. Say so, and get a yes, before calling this. | **event**, **group**, **needed**, on, otherWayDriver, household |
| `answer_ride` | Sensitive write | Says this household will drive another family's ride, or gives back one it took. The other family is told. Get a yes before calling this. | **ride**, **way**, on, driver, giveBack, household |
| `withdraw_ride` | Sensitive write | Stops asking a group for a ride. A family that already took it no longer drives. The event stays on the calendar. Say so, and get a yes, before calling this. | **event**, group, on, household |

## Feedback

| Tool | Kind | What it does | Inputs (required in bold) |
| --- | --- | --- | --- |
| `send_feedback` | Sensitive write | Sends a note to the people who make Moosta, about something broken, confusing or missing in Moosta or in these tools. They see it with the person's email, household and this app's name. Show the person the words and get a yes first, and leave out family names and private details. Everything together can be up to 2,000 characters. | **message**, kind, tool, expected, steps, errorCode, severity, requestId, household |

## Answers, errors and limits

- **Answers** are text and structured content that follows each tool's output schema. Everything in an answer has an id, which the other tools accept. For a write, `changed` says whether anything was saved.
- **Repeating a call is safe.** Adding the same thing again doesn't make a second one, and `give_points` and `redeem_reward` take a `requestId` so a retry counts once.
- **Errors** are JSON with a `code`, a `message` for the person, `changed` (`nothing`, `some` or `unknown`) and `next`: `fix_and_retry`, `read_then_decide`, `wait_and_retry` or `ask_the_person`.
- **Rate limit:** 60 requests a minute for each person, shared by all their AI apps. After a 429, wait as long as `Retry-After` says.

[Help](https://moosta.ai/help/use-moosta-from-an-ai-app/) · [Privacy](https://moosta.ai/privacy) · [Terms](https://moosta.ai/terms) · support@moosta.ai

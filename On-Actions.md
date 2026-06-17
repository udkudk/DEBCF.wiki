# Table of Contents

<!-- toc -->

<!-- tocstop -->

<!--Horizontal Line-->
---
<!--Horizontal Line-->
---

This Wiki page was last updated for $$\textcolor{aqua}{Stellaris}$$ version `v4.4.*`

<!--Horizontal Line-->
---
<!--Horizontal Line-->
---

# Wiki Section

See https://stellaris.paradoxwikis.com/On_actions

# From Stellaris Game Files

## `common/on_actions/99_README_ON_ACTIONS.txt`

On Actions are lists of events that get triggered automatically whenever a certain action occurs.

For example, we have On Actions for when you survey a planet (`on_survey`), when a starship gets destroyed (`on_starbase_destroyed`), or you win a space battle (`on_space_battle_won`). We also have "pulse" On Actions which occur at regular periods of time (`on_colony_X_year_pulse, on_monthly_pulse_country`, etc).

Every time an On Action gets fired, it will:
- Go through every single event in its events = {}, exclude the ones that trigger false, and fire all the other events
- Go through every single event in its random_events = {	#	Based on weights and in-event 'weight_multiplier = {}'' code blocks, only runs 1 event.} block, exclude the ones that trigger false, roll weights and fire one random valid event


### GOOD PRACTICES FOR EVENTS FIRED BY ON ACTIONS

For planet, system, starbase, leader and pop events, it's recommended to use `pre_triggers` (fast triggers that are checked before normal ones) to improve performance. See `events/000_added_pre_triggers_to_planet_events.txt` for information and examples.

Unlike `random_list = {}, random_events = {}` don't support weight modifiers, don't support weight modifiers, but you can add a `weight_multiplier = {}` block to the event itself:

```python
weight_multiplier = {
	factor = 1				# Default multiplier value
	modifier = {
		factor = X			# Multiply by X if the triggers below are true
		trigger_name = value 
	}
}
```

Custom on actions can be defined in script and triggered by the `fire_on_action = { on_action = your_on_action_here }` effect. 


### EXAMPLE:
```python
on_action_name = {
	events = {
		# Events within this block may fire every time the on_action occurs
	}
	random_events = {	#	Based on weights and in-event 'weight_multiplier = {}'' code blocks, only runs 1 event.
		# One valid event is chosen every time the on_action occurs
		200 = 0					# Chance of no events firing
		10 = event_name.01
		10 = event_name.02
	}
}
```

## `File Path 2`

## `File Path 3...`

# From Discord (Stellaris Modding Den)
See Discord > [Stellaris Modding Den](https://discord.gg/cUjJAQzutt)

## TOPIC 1:
Source: [This Post](DISCORD-POST-LINK)

## TOPIC 2:
Source: [This Post](DISCORD-POST-LINK)

## TOPIC 3:
Source: [This Post](DISCORD-POST-LINK)

# From by Github Contributors to the Project

## Contributor Name or Topic

TODO
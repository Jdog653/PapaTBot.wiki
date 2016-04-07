# Overview
The `!timer` command a Mod-Only tool used to set, start, stop, and show status of the timers built into JdogBot

# Usage
The `!timer` command has 6 basic sub-commands
- Setting a timer
- Starting a timer
- Clearing a timer
- Stopping a timer
- Checking the list of all timers
- Checking the status of an individual timer

### Setting a timer (Mod Only)
The first thing to do when wanting to use timers is to set one. This is achieved by using `!timer set <hh:mm:ss>`

Once the timer has been set, the bot will let you know which timer has been set and remind the user how to start it

**Note:** The time format **must** be in the format hh:mm:ss

**Note:** The `!timer set` command will automatically choose an available timer, no need to specify a specific timer

### Starting a timer (Mod Only)
Once a timer has been set, nothing will happen until the timer is started. To achieve this, use the `!timer start <timer#>` command

if the timer specified by <timer#> has not been set, the bot will alert you

### Clearing a timer (Mod Only)
If you previously set a timer, but want to change the set time, you must clear the timer first. To achieve this, use the `!timer clear <timer#>` command

If the timer specified by <timer#> has not been set, the bot will alert you

### Stopping a timer (Mod Only)
If a timer is running and you want to stop it, use the `!timer stop <timer#>` command

### Checking the list of timers
If you want a list of all timers currently in the bot, use `!timer list` or `!timer`

### Checking the status of an individual timer
To check the status of a single timer, use the `!timer status <timer#>` command

# Examples
`!timer set 00:00:30` -> Sets timer 1 for 30 seconds

`!timer start 1` -> Starts timer 1 which was set to 30 seconds

`!timer clear 1` -> Clears timer 1

`!timer stop 1` -> Stops timer 1

`!timer list` -> Displays a list of timers

`!timer status 1` -> Shows the status of timer 1

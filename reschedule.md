**reschedule** allows players (or teams) to ask their opponent a reschedule.

| Command | Example |
| ------- | ------- |
| `::reschedule <match_id> <time: dd/MM HH:mm>` | `::reschedule 12C 01/02 03:00` |

`<match_id>` must be a match id present in the schedules spreadsheet.

`<time: dd/MM HH:mm>` must be a time written exactly like the example (zero-padding, slash, space...).

If a [staff_channel](https://github.com/SpartanPlume/Tosurnament/wiki/set_staff_channel) has been set, then the referee filled in the slot will automatically be mentionned if the reschedule is accepted. Furthermore, if the referee can't do the new time, they can add a reaction to the bot message to be removed from the match.

**IMPORTANT:** You must be a player and be in the match you want to reschedule to use this command.
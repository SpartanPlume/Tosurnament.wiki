**set_post_result_message** sets the `post_result` message (see [post_result](https://github.com/SpartanPlume/Tosurnament/wiki/post_result)) to allow custom message.

| Command                               | Example                                       |
| ------------------------------------- | --------------------------------------------- |
| `::set_post_result_message <message>` | `::set_post_result_message %team1 vs %team 2` |

`<message>` can be any kinds of text but there are multiples flags to allow custom text by matches:
- `%match_id`: ID of the match
- `%mp_link`: MP link
- `%team1`: Name of team1
- `%team2`: Name of team2
- `%score_team1`: Score of team1
- `%score_team2`: Score of team2
- `%bans_team1`: Bans of team1
- `%bans_team2`: Bans of team2
- `%winner_roll`: Name of the team who won the roll
- `%loser_roll`: Name of the team who lost the roll
- `%bans_winner_roll`: Bans of the team who won the roll
- `%bans_loser_roll`: Bans of the team who lost the roll

If you use `::set_post_result_message` without parameter, `post_result` will use the default message.

**IMPORTANT:** You must have admin access on the bot to use this command.
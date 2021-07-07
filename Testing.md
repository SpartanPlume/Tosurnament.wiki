Before testing what you set up, you might want to check your settings with the following commands (only use the ones you need to check):
- `;show_tournament_settings`
- `;show_bracket_settings`
- `;show_schedules_spreadsheet_settings`
- `;show_players_spreadsheet_settings`
- `;show_qualifiers_spreadsheet_settings`
- `;show_qualifiers_results_spreadsheet_settings`
- `;show_guild_settings`

# Players spreadsheet

First we will check if the players spreadsheet is set correctly. For that, there is a command to show the players information of one team or a player information if it is not a team tournament:

__*Command:*__ `;show_players_spreadsheet_team <index>` where `<index>` is any index

__*Example:*__ `;show_players_spreadsheet_team 0` or `;show_players_spreadsheet_team -1` (-1 means last index)

The best is to check with `0` (first index), `-1` (last index) and one in-between first and last index.

# Schedules spreadsheet

Now we will check that the schedules spreadsheet is set correctly. To do that, we will use 2 commands:

## Show next matches

This command shows the next matches that will happen. You can give in parameter the number of matches to show (default is 5) and whether it shows the matches with a referee or not (default is show only matches without referee).

__*Command:*__ `;show_next_matches [<n_match_to_show>] [<where_has_no_referee>]` where `<n_match_to_show>` is any number and `<where_has_no_referee>` is `True` or `False`.

__*Example:*__ `;show_next_matches` or `;show_players_spreadsheet_team 10 False`

## Get matches

This command sends a dm to the user running it with all the matches where the user is present either as a staff or a player. First, you need to take some matches as a staff manually or via the bot with the `;take_match` commands. The best is to try with every kind of staff position.

__*Command:*__ `;get_matches`


# Qualifiers spreadsheet

None for now

# Qualifiers results spreadsheet

None for now
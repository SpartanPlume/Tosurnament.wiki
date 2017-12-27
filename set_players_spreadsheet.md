**set_players_spreadsheet** allows you to set a spreadsheet containing players and teams to allow the use of the `register` command.

| Command | Example |
| ------- | ------- |
| `::set_players_spreadsheet <spreadsheet_id> <range_team_name> <range_team> <incr_column> <incr_row> <n_team>` | `::set_players_spreadsheet 1234567890ABCDEF A2 B2:E2 0 N 8` |

`<range_team_name>` and `<range_team>` must be ranges. A range is an array of cells.   
For example: `A2`, `B5:B`, `A1:E4`, `Sheet2!C3:D3`

If your tournament does not have team, then replace `<range_team_name>` by `none`.   
Example: `::set_players_spreadsheet 1234567890ABCDEF none B2 0 N 8`

`<incr_column>` and  `<incr_row>` must be formulas.   
Example: `::set_players_spreadsheet 1234567890ABCDEF A2 B2:E2 N/8*6 N%8 16`   
For this example, the teams will be:
- 1st team: A2 as team name and B2:E2 as players
- 2nd team: A3 as team name and B3:E3 as players
- etc...
- 9th team: G2 as team name and H2:K2 as players
- 10th team: G3 as team name and H3:K3 as players
- etc...

![](https://puu.sh/yOJv9/273ae38a0f.png)

**IMPORTANT:** You must have admin rights on the bot to use this command.
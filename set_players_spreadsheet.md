**set_players_spreadsheet** sets a spreadsheet containing players and teams to allow the use of the `register` command.

| Command | Example |
| ------- | ------- |
| `::set_players_spreadsheet <spreadsheet_id> <range_team_name> <range_team> <incr_column> <incr_row> <n_team>` | `::set_players_spreadsheet 1234567890ABCDEF A2 B2:E2 0 N 8` |

`<range_team_name>` must be a range. A range is an array of cells.   
For example: `A2`, `B5:B`, `A1:E4`, `Sheet2!C3:D3`   
**IMPORTANT:** If your sheet name (`Sheet2` in the example) has spaces in it, you **must** write the range with quotation marks (`"`). Example: `"My Sheet!A1:D6"`

If your tournament does not have team, then replace `<range_team_name>` by `none`.   
Example: `::set_players_spreadsheet 1234567890ABCDEF none B2 0 N 8`

`<range_team>` must be a range or an array of ranges.   
Example: `::set_players_spreadsheet 1234567890ABCDEF A2 "[B2, C2, D2, E2]" 0 N 8`   
**IMPORTANT:** If you use an array of ranges, you **must** write the quotation marks (`"`).

`<incr_column>` and `<incr_row>` must be formulas. **Divisions only gives integer if you use `//`**.  
Example: `::set_players_spreadsheet 1234567890ABCDEF A2 B2:E2 N//8*6 N%8 16`   
For this example, the teams will be:
- 1st team: A2 as team name; B2:E2 as players (incr_column = 0//8*6 = 0; incr_row = 0%8 = 0)
- 2nd team: A3 as team name; B3:E3 as players (incr_column = 1//8*6 = 0; incr_row = 1%8 = 1)
- etc...
- 9th team: G2 as team name; H2:K2 as players (incr_column = 8//8*6 = 6; incr_row = 8%8 = 0)
- 10th team: G3 as team name; H3:K3 as players (incr_column = 9//8*6 = 6; incr_row = 9%8 = 1)
- etc...

![](https://puu.sh/yOJv9/273ae38a0f.png)

**IMPORTANT:** You must have admin rights on the bot to use this command.
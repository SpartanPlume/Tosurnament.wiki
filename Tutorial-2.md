Hi, this is a tutorial on how to invite and setup the Tosurnament bot. Here we go!

# Step 1: Invite the bot on your server

1. You just need to click [here](https://discordapp.com/api/oauth2/authorize?client_id=378433574602539019&permissions=402655296&scope=bot).
2. Select the server on which you want the bot to be.
3. Click `Authorize`.

# Step 2: Create the tournament

On your server, use this command: `;create_tournament <acronym> <name> [<bracket_name>]`.  
*NOTE:* `[<bracket_name>]` is optional, use it if you have multiple brackets.

**Examples:**
- `;create_tournament RT "Random Tournament"`  
- `;create_tournament RT "Random Tournament" "Tier 1"`

**IMPORTANT:** the `"` are mandatory for tournament name containing spaces.

Your tournament is now created!


Now you should use set an admin role on the bot to allow other people to modify the bot settings: `;set_admin_role <role>`.

**Examples:**
- `;set_admin_role Admin` (just the name of the role)
- `;set_admin_role @Admin`

# Step 3: Tournament global settings

It is now time to set up some global settings, used whether you have one or multiple brackets.

---

First, we will set the different roles.

The player role, it will allow those with the role to use specific commands, like `reschedule`.  
To set it, use: `;set_player_role <role>` where `<role>` is a role (or role name) on your server.

**Example:** `;set_player_role Player` (or `;set_player_role @Player` works too)

The referee role, it will allow referees to take/drop matches present on the schedules spreadsheet.  
To set it, use: `;set_referee_role <role>`.  

The streamer role, it will allow streamers to take/drop matches present on the schedules spreadsheet.  
To set it, use: `;set_streamer_role <role>`.  

The commentator role, it will allow commentators to take/drop matches present on the schedules spreadsheet.  
To set it, use: `;set_commentator_role <role>`.  

If you are hosting a team tournament, you might be interested in the team captain role. It will be used for reschedule (only the team captain can make/accept/deny reschedules).  
To set it, use: `;set_team_captain_role <role>`.

---

Now we will set the channels:

The staff channel, it will be used for reschedule alerts and referee match notification alerts.   
To set it, use: `;set_staff_channel <channel>`.

**Example:** `;set_staff_channel #staff_channel`

The match notification channel, it will be used for player match notification alerts.   
To set it, use: `;set_match_notification_channel <channel>`.

---

And to finish, the miscellaneous settings:

The reschedule deadline in hours, it will be used during reschedule, checking that both the previous and new time of the match are in more than X hours, X being the number of hours set. By default, it is set to 24.  
To set it, use: `;set_reschedule_deadline_hours <hours>`

**Example:** `;set_reschedule_deadline_hours 12`

If you are hosting a team tournament, there is a ping team setting. It will ping a team when set to True, or the team captain when set to False (if the Team Captain role is not set, it will take the 1st player of the team). By default, it is set to True.  
To set it, use: `;set_ping_team <boolean>`.

**Example:** `;set_ping_team false`

You can also set a custom post result message. If you are interested, you can check this [Post Result Message Guide]().

# Step 4: Bracket specific settings

For multiple brackets tournament:

You will need to create them first.  
To create a new bracket, use: `;create_bracket <name>`.

**Example:** `;create_bracket Tier 2`

Now, remember that you will need to set the settings for each bracket individually (a dashboard facilitating this process will come later on). To change the current bracket on which you will change the settings, you need to use: `;get_bracket <index>`. The `<index>` of each bracket is given to you when using `;get_bracket` without any parameter.

**Example:** `;get_bracket 2`

You can also change the name of a bracket by using: `;set_bracket_name <name>`.

**Example:** `;set_bracket_name Tier 3`

---

Before setting the spreadsheets, you need to authorize the bot to read and write in your spreadsheet. You have 2 choices:
- Create an Edit shareable link: click on SHARE -> Get a shareable link -> Anyone with the link **can edit**
- Share the spreadsheet to the TosurnamentBot account: click on SHARE -> In the box below People, write `tosurnament-bot@tosurnament-bot.iam.gserviceaccount.com` (don't worry if you receive a mail saying it didn't find the recipient)

---

First, the schedules spreadsheet settings:

To set the schedules spreadsheet, use: `;set_schedules_spreadsheet <spreadsheet_id> <sheet_name>`. `<spreadsheet_id>` is the url or the id of the spreadsheet and `<sheet_name>` is the name of the sheet containing the schedules.

**Example:** `;set_schedules_spreadsheet https://docs.google.com/spreadsheets/d/1A0zgYzD8gGHkyISuaqTDxIhoiJ_3lDyTkF_M0IJ4K14 Tier 1`

If you need to change the sheet used, you can change it with: `;set_schedules_spreadsheet_sheet_name <sheet_name>`.

**Example:** `;set_schedules_spreadsheet_sheet_name Tier 2`

The match id range **(mandatory)**  will be used for reschedule and taking/dropping matches. Even if there are different brackets, **every match id must be unique**.  
To set it, use: `;set_schedules_spreadsheet_range_match_id <range>`. `<range>` means a google spreadsheet range. For more info, please check [here](https://developers.google.com/sheets/api/guides/concepts#a1_notation).

**Example:** `;set_schedules_spreadsheet_range_match_id A2:A`

The team1 range **(mandatory)** should be a column containing the first team/player of the schedule.  
To set it, use: `;set_schedules_spreadsheet_range_team1 <range>`.

The team2 range **(mandatory)** should be a column containing the second team/player of the schedule.  
To set it, use: `;set_schedules_spreadsheet_range_team2 <range>`.

The score team1 range will be filled with the score of team1 when using the `post_result` command.  
To set it, use: `;set_schedules_spreadsheet_range_score_team1 <range>`.

The score team2 range will be filled with the score of team2 when using the `post_result` command.  
To set it, use: `;set_schedules_spreadsheet_range_score_team2 <range>`.

The date range **(mandatory)** will be used to get/change the match date.  
To set it, use: `;set_schedules_spreadsheet_range_date <range>`.

The time range **(mandatory, unless you use date range as date+time range)** will be used to get/change the match time.  
To set it, use: `;set_schedules_spreadsheet_range_time <range>`.

The referee range **(mandatory)** will be used to take/drop matches and be notified by alerts.  
To set it, use: `;set_schedules_spreadsheet_range_referee <range>`.

The streamer range will be used to take/drop matches.  
To set it, use: `;set_schedules_spreadsheet_range_streamer <range>`.

The commentator range will be used to take/drop matches.  
To set it, use: `;set_schedules_spreadsheet_range_commentator <range>`.

The mp links range will be filled with the mp links of the match when using the `post_result` command.  
To set it, use: `;set_schedules_spreadsheet_range_mp_links <range>`.

The date format **(mandatory)** will be used to read/write the right format in the match schedule.  
To set it, use `;set_schedules_spreadsheet_date_format <date_format>`. This command uses specific flags that you can find [here](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes). By default, it is set to `%d %B`.

**Example:** `;set_schedules_spreadsheet_date_format %d/%m/%Y`

The staff_is_range setting (todo).
To set it, use: `;set_schedules_spreadsheet_staff_is_range <boolean>`.

---

Second, the players spreadsheet settings:

To set the players spreadsheet, use: `;set_players_spreadsheet <spreadsheet_id> <sheet_name>`. `<spreadsheet_id>` is the url or the id of the spreadsheet and `<sheet_name>` is the name of the sheet containing the players list.

**Example:** `;set_players_spreadsheet https://docs.google.com/spreadsheets/d/1A0zgYzD8gGHkyISuaqTDxIhoiJ_3lDyTkF_M0IJ4K14 Players`

If you need to change the sheet used, you can change it with: `;set_players_spreadsheet_sheet_name <sheet_name>`.

**Example:** `;set_players_spreadsheet_sheet_name Player list`

The range team name **(mandatory in team brackets)** will be used for every player command.  
To set it, use: `;set_players_spreadsheet_range_team_name <range>`.

The range team **(mandatory)** need to contain all players. It will be used for every player command.  
To set it, use: `;set_players_spreadsheet_range_team <range>`.

If you will not use the `link`/`auth` commands, you will need to set the discord range, as it will be used to ping the players.  
To set it, use: `;set_players_spreadsheet_range_discord <range>`

---

And to finish, the miscellaneous settings:

The bracket role, it can be used by some commands. Useful in multiple brackets tournament.  
To set it, use: `;set_bracket_role <role>`

The challonge, it will be filled automatically if using the `post_result` command.  
To set it, use: `;set_challonge <tourmanent_id>`. `<tourmanent_id>` can be either the tournament url or id.

**Example:** `;set_challonge https://challonge.com/testandroid/`

The post result channel, it will be the channel used when using the `post_result` command.
To set it, use: `;set_post_result_channel <channel>`.
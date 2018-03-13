Hi, this is a tutorial on how to invite and setup the Tosurnament bot. Here we go !

# Step 1: Invite the bot on your server

1. You just need to click [here](https://discordapp.com/oauth2/authorize?&client_id=378433574602539019&scope=bot&permissions=0).
2. Select the server on which the bot should be.
3. Click `Authorize`

Done!

# Step 2: Link your account

If you already linked your osu account to your discord account with the `::link` and `::auth` command, skip this step.

1. Activate `Allow direct messages from server members`. If it is not activated, go to `Settings` -> `Privacy & Safety` -> Activate `Allow direct messages from server members`
2. On your server (where the bot is), you need to write the link command. For example: `::link Spartan Plume` if your osu! username is `Spartan Plume`.
3. Now you should have received a message from the bot. You have to copy paste the code as your location in your osu! userpage.
4. In the direct message with the bot, or in the server, write `::auth`.

If there is an error, retry from 1. If the problem persists, contact me on discord: `Spartan Plume#5172`.

Your account is now linked!

# Step 3: Create the tournament

First, you need to know:
- What is the acronym of your tournament ?
- What is the name of your tournament ?
- Does your tournament has brackets or no ?
- If yes, what are the names of your brackets ?

If your tournament **does not** have bracket, on your server, write the create_tournament like this `::create_tournament RT "Random Tournament"`. Replace `RT` by your acronym and `Random Tournament` by your tournament's name.   
**IMPORTANT**: No bracket means 1 bracket.

If your tournament **does** have brackets, on your server, write the create_tournament like this `::create_tournament RT "Random Tournament" 2k-5k`. Replace `RT` by your acronym, `Random Tournament` by your tournament's name and `2k-5k` by the **name of one of your brackets**.

Your tournament is now created!

You now have to set up the player and referee role. Use those commands:
- `::set_referee_role <role>` where `<role>` is a role on your server. Example: `::set_referee_role @Referee` (or `::set_referee_role Referee` works too)
- `::set_player_role <role>` where `<role>` is a role on your server. Example: `::set_player_role @Player`

## Set up the tournament

**Do you want some people to be able to set up the bot ?**

- IF YES:
   - `::set_admin_role <role>` where `<role>` is the admin role. For example: `::set_admin_role @Admin`

**Do you want the bot to notify the staff when a reschedule has been made ?**

- IF YES:
   - Create a channel where the bot will post those messages.
   - Write `::set_staff_channel <staff_channel>` where `<staff_channel>` is your staff channel. For example: `::set_staff_channel #staff_channel`

**Do you want streamers to be able to take matches to stream ?**

- IF YES:
   - `::set_streamer_role <role>` where `<role>` is a role on your server. Example: `::set_streamer_role @Streamer`

**Do you want commentators to be able to take matches to commentate ?**

- IF YES:
   - `::set_commentator_role <role>` where `<role>` is a role on your server. Example: `::set_commentator_role @Commentator`

**Do you want to differentiate Team Captain from Players ?**

- IF YES:
   - `::set_team_captain_role <role>` where `<role>` is a role on your server. Example: `::set_team_captain_role @Team Captain`

**Do you want to ping only Team Captain for reschedule or the whole team ?**

- IF ONLY TEAM CAPTAIN:
   - `::set_ping_team False`

**Do you want a custom message for the [post_result](https://github.com/SpartanPlume/Tosurnament/wiki/post_result) command ?**

- IF YES:
   - See how to use [this command](https://github.com/SpartanPlume/Tosurnament/wiki/set_post_result_message).

**Do you want to handle the renaming task by yourself (or do you not want the bot to modify the names on the spreadsheet) ?

- IF YES:
   - `::disable_name_change`

# Step 4: Brackets

## Set up a bracket

If you want to change the name of the bracket, use `::set_bracket_name <name>` where `<name>` can be any string.

### Set up the players spreadsheet

To set up the players spreadsheet (list of players), you need to use the [set_players_spreadsheet](https://github.com/SpartanPlume/Tosurnament/wiki/set_players_spreadsheet) command.   
In this tutorial, for the sake of simplicity, we will use a template spreadsheet, but you can use your spreadsheet if you want (in this case, skip 1 and for 4, see how to use the command).

1. Click [here](https://docs.google.com/spreadsheets/d/1mJEMk3E598NtESCNdmmIIvoqL5M_CZKUP-XqHifkTJI/edit?usp=sharing) and click on File -> Make a Copy...
2. You now need to authorize the bot to read and write in your spreadsheet. You have 2 choices:
   - Create an Edit shareable link: click on SHARE -> Get a shareable link -> Anyone with the link **can edit**
   - Share the spreadsheet to the TosurnamentBot account: click on SHARE -> In the box below People, write `tosurnament.bot@gmail.com`
3. Get your spreadsheet id. Look at the url of your spreadsheet, it is written after `/d/` and before `/edit`. For example, in this url `https://docs.google.com/spreadsheets/d/1mJEMk3E598NtESCNdmmIIvoqL5M_CZKUP-XqHifkTJI/edit#gid=0`, the spreadsheet id is `1mJEMk3E598NtESCNdmmIIvoqL5M_CZKUP-XqHifkTJI`
4. In your discord server:
   - If you want to use the `Team List` sheet, write `::set_players_spreadsheet <spreadsheet_id> "Team List!B3" "Team List!C3:F3" 0 N 16` where `<spreadsheet_id>` is the id from 3. `16` is the number of teams, you can have less, or more.
   - If you want to use the `Player List` sheet, write `::set_players_spreadsheet <spreadsheet_id> None "Team List!B3" 0 N 16` where `<spreadsheet_id>` is the id from 3. `16` is the number of players, you can have less, or more.

Done!

You can add more columns in the sheet, but you must not change the emplacement of the initial columns.

### Set up the schedules spreadsheet

To set up the schedules spreadsheet (list of schedules), you need to use the [set_schedules_spreadsheet](https://github.com/SpartanPlume/Tosurnament/wiki/set_schedules_spreadsheet) command.   
In this tutorial, for the sake of simplicity, we will use a template spreadsheet, but you can use your spreadsheet if you want (in this case, skip 1 and for 4, see how to use the command).

1. Click [here](https://docs.google.com/spreadsheets/d/1A0zgYzD8gGHkyISuaqTDxIhoiJ_3lDyTkF_M0IJ4K14/edit?usp=sharing) and click on File -> Make a Copy...
2. You now need to authorize the bot to read and write in your spreadsheet. You have 2 choices:
   - Create an Edit shareable link: click on SHARE -> Get a shareable link -> Anyone with the link **can edit**
   - Share the spreadsheet to the TosurnamentBot account: click on SHARE -> In the box below People, write `tosurnament.bot@gmail.com`
3. Get your spreadsheet id. Look at the url of your spreadsheet, it is written after `/d/` and before `/edit`. For example, in this url `https://docs.google.com/spreadsheets/d/1mJEMk3E598NtESCNdmmIIvoqL5M_CZKUP-XqHifkTJI/edit#gid=0`, the spreadsheet id is `1mJEMk3E598NtESCNdmmIIvoqL5M_CZKUP-XqHifkTJI`
4. In your discord server, write `::set_schedules_spreadsheet <spreadsheet_id> B:J B:B (1, 0) (3, 0) (6, 0) (7, 0) [(8, 0), (9, 0)] (4, 0, "%d %B") (5, 0, "%H:%M")` where `<spreadsheet_id>` is the id from 3.

Done!

You can add more columns in the sheet, but you must not change the emplacement of the initial columns.

## Optional settings

**Do you want a challonge bracket to be automatically updated with the scores ?**

- If YES:
   - Go to your challonge -> Settings -> Advanced Options -> Permissions -> Share admin access to this tournament -> Write `TosurnamentBot`.
   - `::set_challonge <url>` where `<url>` is the url of your challonge.

**Do you want a specific role (bracket role) for players using the `::register` command ?**

- IF YES:
   - `::set_bracket_role <role>` where `<role>` is a role on your server. Example: `::set_bracket_role @2k-5k`

## Create a new bracket

To create a new bracket, use `::create_bracket <name>` where `<name>` is the name of a new bracket. You can now set it up the same way than before.

**IMPORTANT**: If you want to modify a previously created bracket, use `::get_bracket <name>` where `<name>` is the name of the bracket you want to do modifications on. If you don't remember the name of your brackets, use `::get_bracket` without parameters.

# Step 5: Reschedules

**Do you want to prevent reschedules after 24 hours before the match (or another duration) ?**

- IF YES:
   - `::set_reschedule_hours_deadline <hour>` where `<hour>` is a number of hours.
- IF NO:
   - `::set_reschedule_hours_deadline 0`

**Do you want to allow reschedules only after a specific day ?**

- IF YES:
   - `::set_reschedule_range_begin <day_name> <time: HH:mm>` where `<day_name>` is the name of one of the day of the week (example: `Tuesday`) and `<time: HH:mm>` is a time like `12:15`.

**Do you want to allow reschedules only before a specific day ?**

- IF YES:
   - `::set_reschedule_range_end <day_name> <time: HH:mm>` where `<day_name>` is the name of one of the day of the week (example: `Tuesday`) and `<time: HH:mm>` is a time like `12:15`.

# Step 6: Have the commands somewhere in your server

So that people on your server can easily find the bot's commands, you need to copy the text below somewhere in your server.

```
Before using the **Tosurnament Bot**, please write `::link <username>` (where `<username>` is your osu! username) anywhere in the server.

Here are the commands of the **Tosurnament Bot**:

__For Players:__

- `::register` gives you your roles.

- `::reschedule <match_id> <date: dd/MM HH:mm>` allows you to reschedule a match.

- `::get_matches` will dm you a list of your matches.

- `::name_change` will change your nickname to your osu! username.


__For Staffs:__

- `::take_match <match_id(s)>` allows you to take one or multiples matches according to your roles.

- `::take_match_as_referee <match_id(s)>` allows you to take one or multiples matches as a referee.

- `::take_match_as_streamer <match_id(s)>` allows you to take one or multiples matches as a streamer.

- `::take_match_as_commentator <match_id(s)>` allows you to take one or multiples matches as a commentator.

- `::drop_match <match_id(s)>` allows you to drop one or multiples matches according to your roles. There is also `drop_match_as_*` like `take_match_as_*`.

- `::get_matches` will dm you a list of all your taken matches.

- `::name_change` will change your nickname to your osu! username.


__For Referees:__

- `::post_result <match_id> <n_warmup> <best_of> <roll_team1> <roll_team2> <mp_link(s)> <ban1_team1>; <ban2_team1>; ...; <ban1_team2>; <ban2_team2>; ...` will post the result of a match. Example: `::post_result 12C 2 9 42 69 "[https://osu.ppy.sh/community/matches/123, https://osu.ppy.sh/community/matches/380180]" No Title; Stargazer`

- `::post_result_with_scores <match_id> <score_team1> <score_team2> <n_warmup> <best_of> <roll_team1> <roll_team2> <mp_link(s)> <ban1_team1>; <ban2_team1>; ...; <ban1_team2>; <ban2_team2>; ...` will post the result of a match with set scores. Useful if the mp link(s) does not have the good result of the match.
```
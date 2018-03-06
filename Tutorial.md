# Tutorial

Hi, this is a tutorial on how to invite and setup the Tosurnament bot. Here we go !

## Step 1: Invite the bot on your server

1. You just need to click [here](https://discordapp.com/oauth2/authorize?&client_id=378433574602539019&scope=bot&permissions=0).
2. Select the server on which the bot should be.
3. Click `Authorize`

Done!

## Step 2: Link your account

If you already linked your osu account to your discord account with the `::link` and `::auth` command, skip this step.

1. Activate `Allow direct messages from server members`. If it is not activated, go to `Settings` -> `Privacy & Safety` -> Activate `Allow direct messages from server members`
2. On your server (where the bot is), you need to write the link command. For example: `::link Spartan Plume` if your osu! username is `Spartan Plume`.
3. Now you should have received a message from the bot. You have to copy paste the code as your location in your osu! userpage.
4. In the direct message with the bot, or in the server, write `::auth`.

If there is an error, retry from 1. If the problem persists, contact me on discord: `Spartan Plume#5172`.

Your account is now linked!

## Step 3: Create the tournament

First, you need to know:
- What is the acronym of your tournament ?
- What is the name of your tournament ?
- Does your tournament has brackets or no ?
- If yes, what are the names of your brackets ?

If your tournament **does not** have bracket, on your server, write the create_tournament like this `::create_tournament RT "Random Tournament"`. Replace `RT` by your acronym and `Random Tournament` by your tournament's name
**IMPORTANT**: No bracket means 1 bracket.

If your tournament **does** have brackets, on your server, write the create_tournament like this `::create_tournament RT "Random Tournament" 2k-5k`. Replace `RT` by your acronym, `Random Tournament` by your tournament's name and `2k-5k` by the **name of one of your brackets**.

Your tournament is now created!

You now have to set up the player and referee role. Use those commands:
- `::set_referee_role <role>` where `<role>` is a role on your server. Example: `::set_referee_role @Referee` (or `::set_referee_role Referee` works too)
- `::set_player_role <role>` where `<role>` is a role on your server. Example: `::set_player_role @Player`

### Set up the tournament

Do you want some people to be able to set up the bot ?

**IF YES**:
1. You can either create a role to add to those people, or use an existing one.
2. Write `::set_admin_role <role>` where `<role>` is the admin role. For example: `::set_admin_role @Admin`

Do you want the bot to notify the staff when a reschedule has been made ?

**IF YES**:
1. Create a channel where the bot will post those messages.
2. Write `::set_staff_channel <staff_channel>` where `<staff_channel>` is your staff channel. For example: `::set_staff_channel #staff_channel`

Do you want streamers to be able to take matches to stream ?

**IF YES**:
- `::set_streamer_role <role>` where `<role>` is a role on your server. Example: `::set_streamer_role @Streamer`

Do you want commentators to be able to take matches to commentate ?

**IF YES**:
- `::set_commentator_role <role>` where `<role>` is a role on your server. Example: `::set_commentator_role @Commentator`

Do you want to differentiate Team Captain from Players ?

**IF YES**:
- `::set_team_captain_role <role>` where `<role>` is a role on your server. Example: `::set_team_captain_role @Team Captain`

Do you want to ping only Team Captain for reschedule or the whole team ?

**IF ONLY TEAM CAPTAIN**:
- `::set_ping_team False`

## Step 4: Brackets

### Set up a bracket


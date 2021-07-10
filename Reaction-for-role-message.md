If you prefer to not have too many bots in your server, you can use Tosurnament to create some messages that will give a specific role when reacting with a specific emoji on them.

## create_reaction_for_role_message

This command is the first one to use, to start the setup of a message.

__*Command:*__ `;create_reaction_for_role_message <channel> <message>` where `<channel>` is the channel in which the message will be sent **after** the setup is finished, and `<message>` will be the message sent. Please note that you should create the message the way you want it to be displayed, including emojis.

__*Example:*__
```
;create_reaction_for_role_message #roles To get a specific role, please react with following emoji on this message:
- :thumbs_up:: pick'em
- :eyes:: spectator
```

## add_emoji_role_pair

Now that the message initial setup is done, you can add an emoji role pair to it. An emoji role pair is simply which role the user will have when reacting with a specific emoji.

__*Command:*__ `;add_emoji_role_pair <emoji> <role>` where `<emoji>` is any emoji from your guild and `role` is any role from your guild (you do not need to mention the role, see example)

__*Example:*__ `;add_emoji_role_pair :thumbs_up: pickem` (here `pickem` is the role `@pickem`)

## post_reaction_for_role_message

After adding all the pairs you need, you can post the message in the channel specified during the initial setup.

__*Command:*__ `;post_reaction_for_role_message`

## cancel_reaction_for_role_message_creation

In case you need to cancel the setup of a message, you can use this command.

__*Command:*__ `;cancel_reaction_for_role_message_creation`
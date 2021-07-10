You can setup a verification role to block people from accessing your guild if they did not link their osu! account to the bot.

The bot **does not** setup everything. You have to block write/read access of your channel by yourself.

## set_verified_role

First, you need to set the verified role.

__*Command:*__ `;set_verified_role <role>` where `<role>` is any role of your guild. (you do not need to mention the role, see example)

__*Example:*__ `;set_verified_role Verified` (`Verified` corresponds the `@Verified` role)

## setup_verification_channel

Now you need to setup a verification channel, the bot will send a message in this channel explaining to people how to link their osu! account to the bot. The bot uses osu! Oauth to link the users.

Also, people already verified with the bot will automatically get the verified role when entering the guild, they do not need to do anything.

__*Command:*__ `;setup_verification_channel <channel>` where `<channel>` is a channel in your guild.

__*Example:*__ `;setup_verification_channel #verification`
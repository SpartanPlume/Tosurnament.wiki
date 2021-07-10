# Admins

```
`;anr <match_id> [<allowed_hours>]`: Allow the reschedule of a match for `<allowed_hours>` (default is 24 hours).
`;et`: Finish the tournament. To use when the tournament is finished.
```

# Staffs

```
`;tm <match_id(s)>`: Take matches as all of your staff roles.
`;tmar <match_id(s)>`: Take matches as a referee.
`;tmas <match_id(s)>`: Take matches as a streamer.
`;tmac <match_id(s)>`: Take matches as a commentator.
`;dm <match_id(s)>`: Drop matches as all of your staff roles.
`;dmar <match_id(s)>`: Drop matches as a referee.
`;dmas <match_id(s)>`: Drop matches as a streamer.
`;dmac <match_id(s)>`: Drop matches as a commentator.
`;gm`: Get a dm with a list of all your taken matches.
`;show_next_matches [<n_match_to_show>] [<where_has_no_referee>]`: Shows a list of next matches. `<n_match_to_show>` is the number of next matches to show (default is 5). If `<where_has_no_referee>` is `True`, it will only show next matches without a referee; if `False`, it will show all next matches (default is True).
```

# Players

```
`;register <timezone>`: Register to the tournament.
`;register_to_lobby <lobby_id>`: Register to a qualifier lobby.
`;reschedule <match_id> <datetime: MM/dd HH:mm>`: Reschedule a match.
`;gm`: Get a dm with a list of all your matches.
`;get_player_role`: Get the player/team roles. Can be used if the player left the discord guild.
```
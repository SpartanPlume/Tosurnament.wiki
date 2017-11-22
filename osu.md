# What is osu! ?

osu! is a rhythm game. For more information, see [here](https://new.ppy.sh).

# Commands

In all commands:

\<user\> can be an ID, an url, or a text.   
\<beatmap\> can be an ID or an url.   
\<url\> must be an url **of an image**.   
\<description\> is a text.   

|Commands|Description|Example|
|:------:|:----------|:------|
|`::osu::user <user>`|Shows the profile of \<user\>|`::osu::user Spartan Plume`|
|`::osu::beatmap <beatmap>`|Shows details of the \<beatmap\>|`::osu::beatmap https://osu.ppy.sh/b/1193128?m=0`|
|`::osu::score <beatmap> <user>`|Shows the score of \<user\> on the \<beatmap\>|`::osu::score 1193128 Spartan Plume`|
|`::osu::scores <beatmap>`|Shows the top 5 scores of the \<beatmap\>|`::osu::scores https://osu.ppy.sh/b/1193128`|
|`::osu::user_best <user>`|Shows the top 5 pp scores of \<user\>|`::osu::user_best 2553166`|
|`::osu::screenshot <beatmap> <url> <description>`|Shows a screenshot (\<url\>) and a link to the \<beatmap\>, \<description\> is an optional text to describe the screenshot|`::osu::screenshot 1193128 https://puu.sh/x2nAe/0fe7cbb412.jpg J'ai pris le premier lien que j'avais sous la main x)`|
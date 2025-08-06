You can enable the Shared Ages feature by enabling the `sharedAgeProgression` gamerule. By default, this allows everyone on the server to progress through ages simultaneously. For example, if Player A unlocks the Iron Tool Age before Player B, Player B will also unlock the Iron Tool Age.

You can also enable the `teamBasedAgeSharing` config option to only allow sharing ages between [teams](https://minecraft.wiki/w/Commands/team). For more information, see the [Configuration Page](https://github.com/marianyp/genesis-framework/wiki/Configuration).

## Cache

When Age Sharing is enabled, the age progression is cached globally. This cache is used to catch up offline players once they come back online. If, for whatever reason, you want to clear this cache, you can use the `/age clear` command. However, this is not recommended and offers no significant performance/storage improvements, except in some instances on large servers.

For more information, see the [Commands Page](https://github.com/marianyp/genesis-framework/wiki/Commands#age).
---
title: Players | The Mirin Template
---
[Back to main page](..)
# Player Specific Mods
`set`, `ease`, and `add` all can take in an optional argument called `plr`.
It can be passed in by setting a global, or by adding a key to the table. If `plr` is a number, then the mods will only apply to the specified player. If `plr` is a table, then the mods will only apply to the specified players. If not provided, `plr` will default to `{1, 2}`, which means that mods affect both players by default.

Examples:
```lua
-- ease only player 1 to 100% invert
ease {0, 1, outExpo, 100, 'invert', plr = 1}

-- ease only player 2 to -100% invert
ease {0, 1, outExpo, -100, 'invert', plr = 2}

-- run a batch of eases using plr as a global, and reset plr when done.
plr = 1
ease {1, 2, outExpo, 100, 'reverse0'}
ease {2, 2, outExpo, 100, 'reverse1'}
ease {3, 2, outExpo, 100, 'reverse2'}
ease {4, 2, outExpo, 100, 'reverse3'}
plr = nil


-- use a table plr to specify multiple players at once
ease {10, 2, outExpo, 100, 'drunk', plr = {1, 3, 5}}
```

# Extra Players
While we can only ever play with up to two, NotITG internally has eight players that we can access and use for more complicated player-specific effects. To add one of these players, simply add another `PP[pn]` ActorProxy, incrementing the number up to 8.

```xml
<Layer Type = "ActorFrame"><children>	
    <!-- You start with these -->
	<Layer Type = "ActorProxy" Name = "PP[1]" />
	<Layer Type = "ActorProxy" Name = "PP[2]" />
	
    <!-- Add another one. You can't go beyond PP[8] -->
    <Layer Type = "ActorProxy" Name = "PP[3]" />
</children></Layer>
```

With this code, player 3 is now visible in your file. But there's a bit more setup we need to do in our mods.lua as the extra players are deactivated by default, plus adding the player also adds an extra set of judgments.

```lua
-- Activate the player
P3:SetAwake(true)

-- Hide the extra judgement and combo
P3:GetChild('Judgment'):hidden(1)
P3:GetChild('Combo'):hidden(1)

-- Mirror inputs from player 1 to this player
-- Watch out, this is zero-indexed!
P3:SetInputPlayer(0)
```

If you're introducing your extra player later in your modchart, it is recommended to hide it with `PP[3]:hidden(1)` and use [`func`](func.md) to unhide it when it is actually used. This can save on a lot of resources!
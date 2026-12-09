---
title: Set | The Mirin Template
---
[Back to main page](..)
# Set
```lua
set {beat, percent, mod}
```
Use the `set` function to set a mod to a specific value at a specific beat in the song.

Arguments:

| -------------- | ---------- |
| `beat: number` | The song beat when the mod applies. |
| `percent: number` | The target amount to set the mod to. |
| `mod: string` | The mod to apply. |

Examples:
```lua
set {0, 1.5, 'xmod'}
set {10, 100, 'invert'}
```

The `set` function can also take more than one percent/mod at a time.
```lua
set {
	1, -- the song beat
	100, 'invert',
	100, 'drunk',
	100, 'bumpy',
}
```
The `set` function can also be [player specific](players.md).

# Acc
```lua
add {beat, percent, mod}
```
The `add` function works like `set`, except it is relative. The `acc` function will add to the old value of the mod instead of overriding the old value of the mod with a new value. So, for example, if a mod is currently at `200`, and an `acc` runs with the value of `100`, the result would be `300`.

Arguments:

| -------------- | ---------- |
| `beat: number` | The song beat when the mod applies. |
| `percent: number` | The target amount to set the mod to. |
| `mod: string` | The mod to apply. |

Example:
```lua
set {10, 100, 'drunk'}
acc {14, -200, 'drunk'}

-- Playfields will have -100 drunk at this point
```

`acc` can also be [player specific](players.md).

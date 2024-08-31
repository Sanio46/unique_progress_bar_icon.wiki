List of functions provided by the `UniqueProgressBarIcon` global.
***
## Notes:
- For PlayerType, use the PlayerType enum for vanilla characters, "Isaac.GetPlayerTypeByName(`string` name, `boolean` isTainted)" otherwise.
- For BabySubType, while the BabySubType enum does exist, it only accounts for a handful of babies. Majority of other babies do not have an icon or an enum. If for some reason you want to include a modded baby, there is no "Isaac.GetBabySubTypeByName()" and you will need to find out your baby's SubType yourself.

## UniqueProgressBarIcon.AddIconYOffset(`PlayerType` playerType, `float` offset)

If a co-op icon is a different size from normal and should be positioned higher/lower to look better on the map, you can assign a height offset to any particular PlayerType.

- `playerType`: The PlayerType of the character.
- `offset`: The amount in pixels the icon's height should be adjusted.

## UniqueProgressBarIcon.SetIcon(`PlayerType` playerType, `string` anm2, `string` animation)
## UniqueProgressBarIcon.SetIcon(`PlayerType` playerType, `Sprite` sprite)

A character doesn't have an assigned co-op icon or you want to give it a different one? You can change what it uses by default here.

- `playerType`: The PlayerType of the character.
- `anm2`: A path to the anm2 file, starting from the gfx folder. Must end in ".anm2".
- `animation`: The animation to play on the anm2 file.
- `sprite`: An overload to the function that allows putting in a `Sprite` object directly.

## UniqueProgressBarIcon.SetBabyIcon(`BabySubType` babySubType, `string` anm2, `integer` frame)

For co-op babies (because everyone uses those), you can set a custom icon. The anm2 you use must have one default animation and one layer, as you can only set the frame.

- `babySubType`: The BabySubType of the character.
- `anm2`: A path to the anm2 file, starting from the gfx folder. Must end in ".anm2".
- `frame`: The frame to use on the anm2 file.

## UniqueProgressBarIcon.ResetIcon(`PlayerType` playerType)

Removes the icon set by `SetIcon`.

- `playerType`: The PlayerType of the character.

## UniqueProgressBarIcon.ResetBabyIcon(`BabySubType`, babySubType)

Removes the icon set by `SetBabyIcon`.

- `babySubType`: The BabySubType of the character.

## UniqueProgressBarIcon.StopPlayerTypeRender(`PlayerType` playerType, `boolean` bool)

Sets whether or not the PlayerType's icon should be rendered. They will still exist during the render and leave behind their shadow, however.

- `playerType`: The PlayerType of the character.
- `bool`: True to stop the render. False to continue rendering.

## UniqueProgressBarIcon.BlacklistPlayerType(`PlayerType` playerType, `boolean` bool)

Sets whether or not the PlayerType's icon should be included at all on the list of icons to use. This means they won't have their own spot/shadow, as if they didn't exist, ignoring any settings set in ImGui. If they're the sole player, no icons will be visible.

- `playerType`: The PlayerType of the character.
- `bool`: True to set the blacklist. False to lift the blacklist.

## UniqueProgressBarIcon.RegisterTwin(`PlayerType` twinPlayerType, `PlayerType` mainPlayerType)

Register a twin player that's meant be paired with another player. The twin player will be treated slightly differently. For example, `twinPlayerType` should be Esau, and `mainPlayerType` should be Jacob.

- `twinPlayerType` and `mainPlayerType`: The PlayerType of the character.

## UniqueProgressBarIcon.CreateIcon(`PlayerType` playerType): `IsaacIcon`
## UniqueProgressBarIcon.CreateIcon(`EntityPlayer` player): `IsaacIcon`

Returns an icon for the provided player. 

- `playerType`: The PlayerType of the character. IsaacIcon.ControllerIndex will be 0.
- `player`: An overload to the function that allows you to put an `EntityPlayer` object instead. IsaacIcon.ControllerIndex will use the player.ControllerIndex.
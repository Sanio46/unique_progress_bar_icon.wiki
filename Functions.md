List of functions provided by the `UniqueProgressBarIcon` global.
***
### UniqueProgressBarIcon.AddIconYOffset(`PlayerType` playerType, `float` offset)

If a co-op icon is a different size from normal and should be positioned higher/lower to look better on the map, you can assign a height offset to any particular PlayerType.

- `playerType`: The PlayerType of the character. Use the PlayerType enum for vanilla characters, Isaac.GetPlayerTypeByName(`string` name, `boolean` isTainted) otherwise.
- `offset`: The amount in pixels the icon's height should be adjusted.

### UniqueProgressBarIcon.SetIcon(`PlayerType` playerType, `string` anm2, `string` animation)
### UniqueProgressBarIcon.SetIcon(`PlayerType` playerType, `Sprite` sprite)

A character doesn't have an assigned co-op icon or you want to give it a different one? You can change what it uses by default here.

- `playerType`: The PlayerType of the character. Use the PlayerType enum for vanilla characters, Isaac.GetPlayerTypeByName(`string` name, `boolean` isTainted) otherwise.
- `anm2`: A path to the anm2 file, starting from the gfx folder. Must end in ".anm2".
- `animation`: The animation to play on the anm2 file.
- `sprite`: An overload to the function that allows putting in a `Sprite` object directly.

### UniqueProgressBarIcon.ResetIcon(`PlayerType` playerType)

Removes the icon set by `SetIcon`.

- `playerType`: The PlayerType of the character. Use the PlayerType enum for vanilla characters, Isaac.GetPlayerTypeByName(`string` name, `boolean` isTainted) otherwise.

### UniqueProgressBarIcon.StopPlayerTypeRender(`PlayerType` playerType, `boolean` bool)

Sets whether or not the icon should be rendered. Their shadow will continue to render, however.

- `playerType`: The PlayerType of the character. Use the PlayerType enum for vanilla characters, Isaac.GetPlayerTypeByName(`string` name, `boolean` isTainted) otherwise.
- `bool`: True to stop the render. False to continue rendering.

### UniqueProgressBarIcon.RegisterTwin(`PlayerType` twinPlayerType, `PlayerType` mainPlayerType)

Register a twin player that's meant be paired with another player. The twin player will be treated slightly differently. For example, `twinPlayerType` should be Esau, and `mainPlayerType` should be Jacob.

- `twinPlayerType` and `mainPlayerType`: The PlayerType of the character. Use the PlayerType enum for vanilla characters, Isaac.GetPlayerTypeByName(`string` name, `boolean` isTainted) otherwise.

### UniqueProgressBarIcon.CreateIcon(`PlayerType` playerType): `IsaacIcon`
### UniqueProgressBarIcon.CreateIcon(`EntityPlayer` player): `IsaacIcon`

Returns an icon for the provided player. 

- `playerType`: The PlayerType of the character. Use the PlayerType enum for vanilla characters, Isaac.GetPlayerTypeByName(`string` name, `boolean` isTainted) otherwise. IsaacIcon.ControllerIndex will be 0.
- `player`: An overload to the function that allows you to put an `EntityPlayer` object instead. IsaacIcon.ControllerIndex will use the player.ControllerIndex.
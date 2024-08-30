Some information you should be aware of before reading the other pages, or doesn't fit into the other pages.

## IsaacIcon
There's a variety of data that comes under every icon created for the progress bar map. Below is a list of all the variables contained in its table:

- PlayerType `PlayerType`: The PlayerType of the character
- Icon `Sprite`: Sprite object of the icon that's rendered
- Offset `Vector`: Custom offset from `UniqueProgressBarIcon.AddIconYOffset`
- RenderLayer `integer`: The layer that was determined to hold the frame for the icon. This is `0` in most cases.
- PrimaryTwin `PlayerType | nil`: The assigned twin from `UniqueProgressBarIcon.RegisterTwin` (e.g. Esau will have Jacob here, not vice versa). Will be nil if they don't have a twin.
- TwinData `IsaacIcon | nil`: If there are more than 4 players active, will condense all twin players by storing their data here (e.g. Jacob will have Esau's data here). Will be `nil` if there are less than 4 players or they don't have a twin.
- StopRender `boolean`: Boolean set from `UniqueProgressBarIcon.StopPlayerTypeRender`
- ControllerIndex `integer` ControllerIndex of the player. Primarily used to determine twins outside of just PlayerTypes.
- ShadowPosition `Vector | nil`. The position of the icon's shadow on the progress bar map. Initially `nil` on creation, but is populated immediately afterwards.
- IconPosition `Vector | nil`. The position of the icon on the progress bar map. Initially `nil` on creation, but is populated immediately afterwards.

## SaveManager
This mod uses [IsaacSaveManager](https://github.com/catinsurance/IsaacSaveManager). You can access the mod's save data with `UniqueProgressBarIcon.SaveManager`. Details on how to use it can be found on the repository's wiki.

Currently, the mod only uses it to store settings data for ImGui, found in `UniqueProgressBarIcon.SaveManager.GetSettingsSave()`.
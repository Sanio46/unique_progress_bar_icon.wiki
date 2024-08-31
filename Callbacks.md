Callbacks for interacting with the mod's code in the middle of its execution using the `UniqueProgressBarIcon` global.
***
## Adding callbacks

Adding callbacks is identical to how you would add a callback within your own mod (`modRef:AddCallback(CallbackID, func`). The only difference is using the unique callback IDs provided by the mod.

## Callback IDs

### UniqueProgressBarIcon.Callbacks.POST_CREATE_ICON - function(table, `modRef`, `IsaacIcon` isaacIcon, `Sprite` shadowSprite )

Called after an icon has been created when starting the stage transition. This is before anything additional is done for 

- `modRef`: `The ModReference this callback was added to, which is standard for all callbacks.
- `isaacIcon`: A table containing all the IsaacIcon variables, excluding `IconPosition` and `ShadowPosition`.
- `shadowSprite`: Sprite of the shadow that's rendered under every icon.

### UniqueProgressBarIcon.Callbacks.PRE_ICONS_INIT - function(table, `modRef`)

Called before icons are created for the nightmare render scene.

- `modRef`: `The ModReference this callback was added to, which is standard for all callbacks.

### UniqueProgressBarIcon.Callbacks.POST_ICONS_INIT - function(table, `modRef`, `IsaacIcon[]` icons, `Sprite` shadowSprite)

Called immediately after all icons have been created and before the rendering process.

- `modRef`: `The ModReference this callback was added to, which is standard for all callbacks.
- `icons`: A table containing `IsaacIcon` objects. Each object does not contain `IconPosition` and `ShadowPosition`.
- `shadowSprite`: Sprite of the shadow that's rendered under every icon.

### UniqueProgressBarIcon.Callbacks.POST_ICONS_RENDER - function(table, `modRef`, `IsaacIcon[]` icons, `Sprite` shadowSprite, `Vector` renderPos)

- `modRef`: `The ModReference this callback was added to, which is standard for all callbacks.
- `icons`: A table containing `IsaacIcon` objects. Each object contains `IconPosition` and `ShadowPosition`.
- `shadowSprite`: Sprite of the shadow that's rendered under every icon.
- `renderPos`: The center position that all icons use for rendering. If there are multiple players, they are offset from this position. Otherwise, they're equal to this position.


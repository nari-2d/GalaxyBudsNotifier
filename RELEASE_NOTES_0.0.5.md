# Galaxy Buds Notifier 0.0.5

## New features

- Added bundled transparent PNG artwork for Galaxy Buds models. The popup uses the selected or detected model image by default; an uploaded image can override it.
- Added model-based popup naming while preserving a user-defined display name.
- Added popup width, height, and screen-position settings, plus a panel-only display option.
- Added panel placement, icon, and custom-text settings.
- Added Blur my Shell popup integration.
- Added noise-control options for noise cancelling, transparency, and normal mode through BudsLink.
- Added background BudsLink service activation when the extension starts.

## Fixes

- Fixed popup image rendering and separated the image from the text layout.
- Fixed the popup title and model display when the selected model changes.
- Fixed BudsLink D-Bus calls by using the callback-based session connection API.
- Made BudsLink startup and mode errors visible in the noise-control menu, with wrapped text.
- Fixed popup placement near screen edges and added support for custom width and height.

## Requirements and notes

- GNOME Shell 45 or above.
- BudsLink is required for noise controls. Connection notifications and battery display work without it.
- Noise-control modes available depend on the connected Galaxy Buds model and firmware.

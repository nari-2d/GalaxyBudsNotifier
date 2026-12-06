# Galaxy Buds Notifier

Galaxy Buds Notifier is a **GNOME Shell extension** for Samsung Galaxy Buds. It puts a headphones button in the top panel, shows connection status and available battery information, and displays a dark popup when your earbuds connect or disconnect.
<img width="1248" height="964" alt="Captura de tela de 2026-12-05 22-03-52" src="https://github.com/user-attachments/assets/ecd4b47d-53aa-4b8f-ba4f-9eda98b4347d" />

## Downloads

- [Latest GitHub release](https://github.com/nari-2d/GalaxyBudsNotifier/releases/latest)

Future versions will be available on the [Releases page](https://github.com/nari-2d/GalaxyBudsNotifier/releases). Each release should include an installable `.shell-extension.zip`, a source `.tar.xz`, and release notes.

The popup can show a custom name, model, color, image, and size. It includes built-in images for the Galaxy Buds models and selects one from the chosen model (or the detected Bluetooth device name); an image you upload overrides the built-in one. Choose one of six popup positions, or switch to **Panel indicator only** to keep the status in the top bar without showing a popup. The panel indicator can be placed on the left, center, or right, with a selectable icon and custom text. Extension settings use a dark appearance.

The popup uses Blur my Shell's `bms-popup-blur-target` integration class. To see the blur, turn on **Blur with Blur My Shell** in these preferences and also enable **Popup blur** in Blur My Shell's own preferences. The extension does not require Blur my Shell to be installed. [Blur my Shell integration guide](https://github.com/aunetx/blur-my-shell/blob/master/docs/extension-integration.md)

The panel menu also includes **Noise control** choices for noise cancelling, transparency, and normal mode. This feature uses the [BudsLink](https://maniacx.github.io/BudsLink/) app as its Bluetooth control backend. Install BudsLink from Flathub or your software manager. When this extension starts at login, it activates BudsLink's background D-Bus service and keeps it running; if D-Bus activation fails, it tries to start the Flatpak service directly. BudsLink's background service runs without opening its regular app window or showing a separate tray icon. Disabling the extension releases the service. Supported modes depend on earbud model and firmware; see BudsLink's [Samsung compatibility list](https://maniacx.github.io/BudsLink/galaxy). Connection and battery information continue to work without BudsLink.

## Important: check your desktop

This extension works with **GNOME Shell 45 or above**. It does not work on Linux Mint's standard Cinnamon desktop. Extension Manager can manage GNOME Shell extensions, but it cannot add them to Cinnamon. On Mint, this requires logging in to a GNOME Shell session.

To see which desktop you are using, open **Settings → About** and look for **Desktop Environment** or **Window Manager**. If it says Cinnamon, this extension will not load in your current session.

## Install the extension

1. Open the main `GalaxyBudsNotifier` project folder in your file manager. It is the folder that contains this README and a folder named `extension`.
2. Right-click an empty area inside that folder and choose **Open in Terminal**. Create the install file by running:

   ```
   ./pack-extension.sh
   ```

3. Install the bundle by running this command in the same terminal:

   ```
   gnome-extensions install --force galaxybuds@nari-2d.github.io.shell-extension.zip
   ```

4. Log out of your desktop and log back in so GNOME loads the new extension.
5. In **Extension Manager → Installed**, turn off and remove the older **Galaxy Buds Notifier** entry if it is still installed, then turn on the new one.
6. Select its gear/settings button to choose the model, color, display name, popup position, width and height, Blur My Shell support, panel position and text, icon, display mode, or image.

To use **Noise control**, install **BudsLink** from Flathub using GNOME Software or your distribution's app store. Connect supported Galaxy Buds, then open the extension's panel menu and choose a mode under **Noise control**.

If the `gnome-extensions` command is not found, install the **GNOME Shell** package for your distribution. Extension Manager is used to turn the extension on and change its settings; the terminal command above installs the `.zip` bundle.

## Pair and use your earbuds

1. Pair your earbuds in **Settings → Bluetooth**.
2. Leave Bluetooth turned on.
3. Click the headphones icon in the GNOME top panel to see the current status.

The extension checks Bluetooth every five seconds. It only recognizes devices whose Bluetooth name contains “Galaxy Buds”. Battery information is shown when the earbuds and Linux Bluetooth system provide it; some devices do not expose a battery percentage.

## Troubleshooting

**The headphones icon does not appear.** Confirm that you are using GNOME Shell 45–48, then check that the extension is turned on in Extension Manager. On Wayland, log out and log back in after installing if the extension does not appear immediately.

**The earbuds are not listed.** Pair and connect them in Bluetooth settings. Check that the device name includes “Galaxy Buds”.

**No battery percentage appears.** Battery reporting depends on the earbud model, Bluetooth adapter, and Linux Bluetooth driver. The extension cannot show a value that Linux does not provide.

**I use Linux Mint Cinnamon.** Cinnamon does not load GNOME Shell extensions. You would need to use a GNOME Shell desktop session for this extension; Extension Manager alone cannot change the desktop environment.

## Development

The extension sources are in `extension/`. GNOME Shell 45 and newer use JavaScript modules for extensions. The settings schema is in `extension/schemas/` and is included in the generated extension bundle.

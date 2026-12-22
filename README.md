# FluentBird Flat

A Windows-first Thunderbird theme based on [FluentBird 2.0](https://github.com/Deathbyteacup/fluentbird/tree/2.0.0). It uses solid backgrounds and monochrome icons for the Spaces toolbar and tabs. The active space has a blue icon and a tinted background. Both light and dark modes use the Thunderbird system theme.

## Install on Thunderbird 162

1. Download this repository as a ZIP from **Code → Download ZIP** and extract it.
2. In Thunderbird, open **Help → Troubleshooting Information** and select **Open Folder** next to **Profile Folder**. Create a `chrome` folder there if needed.
3. Copy `userChrome.css`, `userContent.css`, `Icons`, and `Titlebar_Icons` into `chrome`. Copy `custom.css` only if you do not already have one.
4. In **Settings → General → Config Editor**, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`. On Windows, set `widget.windows.mica` to `false` and `widget.windows.mica.popups` to `0` for opaque window and menu backgrounds.
5. In **Add-ons and Themes → Themes**, enable **System theme**, then restart Thunderbird.

To return to the standard appearance, turn off `toolkit.legacyUserProfileCustomizations.stylesheets` and restart. If you used a custom theme before, restore your previous `chrome` files and preferences.

## Customize

The light and dark design tokens in `userChrome.css` control the sidebar and tab surfaces. The sidebar and tab icon sections map controls to SVG assets from `Icons`. Thunderbird updates can change the selectors used by custom themes. This fork was tested on Thunderbird 162.0 for Windows 11.

## Credits

FluentBird was created by [Danny King](https://github.com/Deathbyteacup/fluentbird). It uses Microsoft's [Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons). See the [MIT license](LICENSE) and the upstream projects for their original notices.

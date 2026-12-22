# FluentBird Flat

A Windows-first Thunderbird theme based on [FluentBird 2.0](https://github.com/Deathbyteacup/fluentbird/tree/2.0.0). It uses solid backgrounds and monochrome outline icons for the Spaces toolbar, tabs, folder tree and common mail actions. The active space has a blue icon and a tinted background. Both light and dark modes use the Thunderbird system theme.

## Install on Thunderbird 162

1. Download this repository as a ZIP from **Code → Download ZIP** and extract it.
2. In Thunderbird, open **Help → Troubleshooting Information** and select **Open Folder** next to **Profile Folder**. Create a `chrome` folder there if needed.
3. Copy `userChrome.css`, `userContent.css`, `Icons`, and `Titlebar_Icons` into `chrome`. Copy `custom.css` only if you do not already have one.
4. In **Settings → General → Config Editor**, set `toolkit.legacyUserProfileCustomizations.stylesheets` to `true`. On Windows, set `widget.windows.mica` to `false` and `widget.windows.mica.popups` to `0` for opaque window and menu backgrounds.
5. In **Add-ons and Themes → Themes**, enable **System theme**, then restart Thunderbird.

To return to the standard appearance, turn off `toolkit.legacyUserProfileCustomizations.stylesheets` and restart. If you used a custom theme before, restore your previous `chrome` files and preferences.

## Customize

The light and dark design tokens in `userChrome.css` control the sidebar and tab surfaces. The sidebar and tab icon sections map controls to SVG assets from `Icons`. The interface uses Segoe UI Variable for Latin text and uses Microsoft YaHei UI with a Noto Sans SC fallback for Chinese text, and the folder tree and message list use a four-level text scale tied to Thunderbird's font size. Unread subjects use a heavier weight, while dates stay quiet. The reading header puts the subject, sender and time, recipients, and actions on separate rows. The body adds a small inset and a 1.5 line height to plain-text mail. Flowed text and simple HTML paragraphs use a 68ch width limit on wide panes. Table-based and image-rich HTML mail keeps its layout. Thunderbird updates can change the selectors used by custom themes. This fork was tested on Thunderbird 162.0 for Windows 11.

### Choose roomier message cards

In Cards View, open the message list display options and choose three rows for more vertical room. Message cards display a local sender avatar alongside the sender, subject, and date. Latin names use the first letter, and other senders use a contact icon.

### Keep Mail and Calendar in the Spaces sidebar

Add this block to your profile's `custom.css` and restart. The Address Book, Tasks, and Chat buttons still appear when focused from the keyboard or when their space is active. The Contacts quick filter remains visible while engaged.

```css
#spacesToolbar :is(#addressBookButton, #tasksButton, #chatButton):not(:focus, .current) {
	position: absolute !important;
	inline-size: 1px !important;
	block-size: 1px !important;
	padding: 0 !important;
	overflow: hidden !important;
	clip-path: inset(50%) !important;
	pointer-events: none !important;
}

#qfb-inaddrbook:not([aria-pressed="true"]) {
	display: none !important;
}
```

## Credits

FluentBird was created by [Danny King](https://github.com/Deathbyteacup/fluentbird). It uses Microsoft's [Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons). See the [MIT license](LICENSE) and the upstream projects for their original notices.

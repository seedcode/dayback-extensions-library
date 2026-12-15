# 🎨 Artwork and styling

[Icon Creator developer guide](README.md)

## On this page

- [Style icons with CSS](#style-icons-with-css)
- [Use artwork from a URL](#use-artwork-from-a-url)

## Style icons with CSS

Set the icon’s usual look in **Appearance** and **Icon Size & Position**. Use **Custom CSS** for a specific context, such as mobile or the Unscheduled sidebar, or to adjust the outline that appears when someone hovers over the event.

**In this topic**

- [Find the right selector](#find-the-right-selector)
- [Change one icon’s color and size](#change-one-icons-color-and-size)
- [Give Unscheduled icons their own colors](#give-unscheduled-icons-their-own-colors)
- [Style the ring on a hovered event](#style-the-ring-on-a-hovered-event)

### Find the right selector

On desktop, open DayBack’s top-right (…) menu and choose **Configure Icons**. In the **Icon List**, open the (…) menu on the icon and choose **Advanced → Custom CSS**. Select a **Starter template** and choose **Add to CSS**. The starter is appended to the editor, where you can change values or remove declarations you don’t need. Choose **Save & Return to Icon List** to apply the styles. The **Custom CSS** badge reopens the editor directly. To remove the styles, clear the editor and save.

| Selector | What it styles |
| --- | --- |
| `.this-icon` | The artwork shown by this icon, including copies of the same event. |
| `.this-event` | An event where this icon appears. |
| `.this-badge-layer` | The layer holding the event’s detached corner badges. |

Add `.mobile` before a selector for mobile only or `.alt-view-container` for the Unscheduled sidebar. The **Unscheduled sidebar colors** starter also shows how to set a separate Dark Mode palette. Use `.this-icon[data-assignment-id="…"]` to limit an override to one mapped value using its rendered assignment ID. The editor supports `@media` and `@supports` blocks.

If you already have icon-specific CSS in DayBack’s global **Custom CSS**, copy its declarations into the matching starter and verify the result before removing the original block. If the original selector intentionally styles the same artwork across several configured icons, add the CSS to each icon or keep that shared block in DayBack’s global stylesheet.

### Change one icon’s color and size

In **Advanced → Custom CSS**, choose **Icon size, position, and colors** and add the starter. For a larger icon only on phones, choose **Icon size and position on mobile**. Try one change at a time. The size and offset lines below enlarge the artwork by two pixels and move it one pixel right and one pixel up.

```css
.this-icon {
  --dbkext-eir-icon-color: #1d4ed8;
  --dbkext-eir-icon-size-adjustment: 2px;
  --dbkext-eir-icon-offset-x: 1px;
  --dbkext-eir-icon-offset-y: -1px;
}
```
| CSS property | What it controls |
| --- | --- |
| `--dbkext-eir-icon-color` | Icon colors for recolorable artwork. Emoji and full-color images keep their original colors. |
| `--dbkext-eir-icon-size-adjustment` | Pixel adjustment to the artwork’s base size. |
| `--dbkext-eir-icon-offset-x` | Horizontal offset. Positive values move right. |
| `--dbkext-eir-icon-offset-y` | Vertical offset. Positive values move down. |
| `--dbkext-eir-background-color` | Fill behind the artwork where the placement supports a background. |
| `--dbkext-eir-border-color` | Border color where the placement supports a border. |

Keep only the CSS lines for the settings you want to change. To use the wizard’s saved value for a setting, remove that line. A size or offset of `0px` overrides any saved adjustment with zero. A background or border color of `transparent` makes that surface transparent.

The CSS size adjustment changes the artwork itself. To change how much space DayBack reserves for a corner badge or a top-right icon, use **Overall Size** under **Icon Size & Position** in the wizard.

If you use an [**On Icon Click** action to change the icon’s color](recipes.md#give-immediate-click-feedback), remove the matching `--dbkext-eir-icon-color` declaration. As long as that CSS declaration applies, its color takes precedence over the JavaScript change.

### Give Unscheduled icons their own colors

Open the icon’s [**Custom CSS** tab](#find-the-right-selector) and add **Unscheduled sidebar colors**. The second block lets you tune contrast for DayBack’s Dark Mode. When an event has more icons than fit in its sidebar row, a button such as **+3** shows how many are hidden. The same colors apply when you expand the row.

```css
.alt-view-container .this-icon {
  --dbkext-eir-icon-color: #172554;
  --dbkext-eir-background-color: #dbeafe;
  --dbkext-eir-border-color: #2563eb;
}

.theme-dark .alt-view-container .this-icon,
.alt-view-container .theme-dark .this-icon,
.alt-view-container .unscheduled-event.theme-dark .this-icon {
  --dbkext-eir-icon-color: #dbeafe;
  --dbkext-eir-background-color: #1e3a5f;
  --dbkext-eir-border-color: #93c5fd;
}
```
Icon color applies to recolorable artwork, including inline icons. The background and border apply to the trailing squares and round badges. Trailing icons use the icon’s saved size and artwork offsets. The grid reserves room for the artwork and wraps as needed. Use the unscheduled sidebar snippet for color changes.

### Style the ring on a hovered event

When a hovered event is brought to the front, DayBack can outline the event and its exposed corner badges. In the icon’s [**Custom CSS** tab](#find-the-right-selector), add **Hover outline color, width, and offset** to style both rings.

```css
.this-event,
.this-badge-layer {
  --dbkext-eir-hover-ring-color: #2563eb;
  --dbkext-eir-hover-ring-width: 2px;
  --dbkext-eir-hover-ring-offset: 2px;
}
```
To turn the outline on or off for all events brought to the front, use **Outline events brought to the front** in Advanced Settings. When active, the ring uses the `.dbkext-event-icon-rules-hover-ring` class on the event and its badge anchor. If two matching icons specify a ring for the same event, selector specificity decides which style wins. If specificity is equal, the icon higher in the Icon List takes priority. Use [the page-wide hover controls](recipes.md#control-hover-stacking-and-sidebar-visibility) to change the stacking behavior itself.

## Use artwork from a URL

In **Choose the icon → Upload Icons**, open **Add from URL**. Paste a direct HTTPS link to a PNG, JPG, or ICO image and click **Preview**. To bring in a list, choose **Paste URLs**, put one link per line, and choose **Add URLs**. DayBack previews each link independently. Use **+ Add URL** to add another row. You can work with up to 30 links at a time and choose how to save each one. Open **Edit Details** for **Fit**, **Fill**, and **Border rounding**. Fit shows the whole image and Fill crops the edges to fill the square. The same card lets you add an optional short code and protect the saved artwork for icon actions.

- **Link in Saved Icons** saves the URL and framing so you can reuse the artwork. Each viewer’s browser loads the image from its original host. Use a trusted host and a stable link that your viewers can access. The host may receive network information such as the viewer’s IP address. An expired link or a host that blocks embedding can stop the artwork from displaying.
- **Import a copy** opens the same crop editor used for uploaded files. The copy starts with the framing and rounding you chose on the URL card. Drag the image to pan or use **Zoom** to refine the crop, then choose **Save to Saved Icons**. The saved image counts toward your group’s storage limit. The image host must allow DayBack to read the image. If the image previews but the import fails, download the image with permission and upload the file in **Upload Icons**.

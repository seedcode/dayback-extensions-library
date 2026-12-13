# 🎨 Artwork and styling

[Icon Creator developer guide](README.md)

## On this page

- [Style icons with CSS](#style-icons-with-css)
- [Use artwork from a URL](#use-artwork-from-a-url)

## Style icons with CSS

Set the icon’s usual look in **Appearance** and **Icon Size & Position**. CSS lets you layer on styles for a specific context, such as mobile or the Unscheduled sidebar, or apply one override to every use of the same artwork. The wizard’s **Custom CSS** tab generates the selector and starter code for that override.

An assignment is one use of an icon in a rule, such as the checkmark shown for the Ready status. The saved icon is the reusable artwork you chose for that assignment. Several rules can use the same saved icon.

**In this topic**

- [Find the right selector](#find-the-right-selector)
- [Change one icon’s color and size](#change-one-icons-color-and-size)
- [Give Unscheduled icons their own colors](#give-unscheduled-icons-their-own-colors)
- [Style the ring on a hovered event](#style-the-ring-on-a-hovered-event)

### Find the right selector

On desktop, open DayBack’s top-right (…) menu and choose **Configure Icons**. In the **Icon List**, open your rule and go to **Icon Selection → Custom CSS**. If the rule uses different artwork per value, open the picker for the value you want, or for **All other values**, and use **Custom CSS** there. The tab is available once that assignment has artwork.

| Selector choice | When to use it |
| --- | --- |
| **Only this use of the icon** | Style the icon for this rule or this mapped value. The style stays with that assignment even if you choose a different icon for it later. |
| **Every use of this saved icon** | Style the same saved icon across rules. For example, one CSS rule can style the same checkmark for Ready appointments and completed tasks. The style follows the checkmark wherever it’s still used. |

Choose **All devices** to include desktop and mobile, or **Mobile only** to limit the override to mobile. Then choose what you want to style. **Icon Appearance** styles the icon on the calendar, **Calendar Hover Highlight** styles the event’s hover outline, and **Unscheduled Events** styles icons in the right hand sidebar. These choices determine the conditions under which the copied CSS applies.

For icon styles, the copied class starts with `dbkext-event-icon-rules-use-` for one assignment or `dbkext-event-icon-rules-artwork-` for all uses of the saved icon. Copy the full selector for your icon. The examples below use `assignment-example` as a placeholder.

### Change one icon’s color and size

In **Configure Icons**, open your rule and go to **Icon Selection → Custom CSS → Icon Appearance**. Choose **Only this use of the icon**, then select **Copy starter CSS**. The wizard generates a selector that targets the icon for this rule or mapped value. Use that selector in place of the example one below. See [Find the right selector](#find-the-right-selector) for the other targeting options.

The **Icon Appearance** example below uses **All devices** to show both selector roots. For a larger icon on phones, choose **Mobile only** before you select **Copy starter CSS**. That gives you just the `.mobile` selector. Try one change at a time. The size and offset lines below enlarge the artwork by two pixels and move it one pixel right and one pixel up.
```css
#calendar .dbkext-event-icon-rules-use-assignment-example,
.mobile .dbkext-event-icon-rules-use-assignment-example {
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

Open your rule’s [**Custom CSS** tab](#find-the-right-selector) in **Configure Icons**. In **Unscheduled Events**, use **Copy CSS** to get a sidebar-specific selector. The second block lets you tune contrast for DayBack’s Dark Mode. When an event has more icons than fit in its sidebar row, a button such as **+3** shows how many are hidden. The same colors apply to those extra icons when you click the button to show them.
```css
.alt-view-container .unscheduled-event .dbkext-event-icon-rules-use-assignment-example {
  --dbkext-eir-icon-color: #172554;
  --dbkext-eir-background-color: #dbeafe;
  --dbkext-eir-border-color: #2563eb;
}

.alt-view-container .unscheduled-event:is(.theme-dark, .theme-dark *)
  .dbkext-event-icon-rules-use-assignment-example {
  --dbkext-eir-icon-color: #dbeafe;
  --dbkext-eir-background-color: #1e3a5f;
  --dbkext-eir-border-color: #93c5fd;
}
```
Icon color applies to recolorable artwork, including inline icons. The background and border apply to the trailing squares and round badges. The unscheduled sidebar trailing grid uses a fixed 20 px icon layout. Use the unscheduled sidebar snippet for color changes.

### Style the ring on a hovered event

When someone hovers over an event or its exposed corner badge, DayBack can outline both and temporarily bring them above overlapping events. In your rule’s [**Custom CSS** tab](#find-the-right-selector), open **Calendar Hover Highlight** to copy a selector for both rings. If your Custom CSS targets only certain events, their corner badges follow the ring color, width, and offset set on those events.
```css
#calendar :is(.fc-event, .dbkext-event-icon-rules-badge-anchor):has([data-assignment-id="assignment-example"]),
.mobile :is(.fc-event, .dbkext-event-icon-rules-badge-anchor):has([data-assignment-id="assignment-example"]) {
  --dbkext-eir-hover-ring-color: #2563eb;
  --dbkext-eir-hover-ring-width: 2px;
  --dbkext-eir-hover-ring-offset: 2px;
}
```
Set the width to `0px` to suppress the ring for this selector while preserving foreground promotion. When active, the ring uses the `.dbkext-event-icon-rules-hover-ring` class on the event and its badge anchor. If two matching icons specify a ring for the same event, normal CSS specificity and source order decide which style wins. Use [the page-wide hover controls](recipes.md#control-hover-stacking-and-sidebar-visibility) to change the stacking behavior itself.

## Use artwork from a URL

In **Choose the icon → Upload Icons**, open **Add from URL**. Paste a direct HTTPS link to a PNG, JPG, or ICO image and click **Preview**. To bring in a list, choose **Paste URLs**, put one link per line, and choose **Add URLs**. DayBack previews each link independently. Use **+ Add URL** to add another row. You can work with up to 30 links at a time and choose how to save each one. Open **Edit Details** for **Fit**, **Fill**, and **Border rounding**. Fit shows the whole image and Fill crops the edges to fill the square. The same card lets you add an optional short code and protect the saved artwork for icon actions.

- **Link in Saved Icons** saves the URL and framing so you can reuse the artwork. Each viewer’s browser loads the image from its original host. Use a trusted host and a stable link that your viewers can access. The host may receive network information such as the viewer’s IP address. An expired link or a host that blocks embedding can stop the artwork from displaying.
- **Import a copy** opens the same crop editor used for uploaded files. The copy starts with the framing and rounding you chose on the URL card. Drag the image to pan or use **Zoom** to refine the crop, then choose **Save to Saved Icons**. The saved image counts toward your group’s storage limit. The image host must allow DayBack to read the image. If the image previews but the import fails, download the image with permission and upload the file in **Upload Icons**.

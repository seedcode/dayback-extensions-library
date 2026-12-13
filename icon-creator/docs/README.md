# Icon Creator developer guide

Use **Configure Icons** to choose when an icon appears, which artwork it uses, and how it looks. You can set its placement, size, and colors for light and dark themes right in the wizard. For example, you can put a green checkmark next to every appointment with the Ready status.

Reach for this guide when you want that checkmark to look different in a particular view or respond to someone using it. A little CSS can give it a different color in the Unscheduled sidebar, enlarge it on mobile, or change the ring that appears when you hover over its event. A little JavaScript can show the appointment title on hover or open a menu on click. Start with a rule you already use and try the example closest to what you want to add.

- [Style icons with CSS](#style-icons-with-css)
- [Add a tooltip or quick action](#add-a-tooltip-or-quick-action)
- [Change an icon during an interaction](#change-an-icon-during-an-interaction)
- [Use the Icon Actions API from another action](#use-the-icon-actions-api-from-another-action)
- [Build a click menu](#build-a-click-menu)
- [Look up API arguments and return values](#api-reference)

## Style icons with CSS

Set the icon’s usual look in **Appearance** and **Icon Size & Position**. CSS lets you layer on styles for a specific context, such as mobile or the Unscheduled sidebar, or apply one override to every use of the same artwork. The wizard’s **Custom CSS** tab generates the selector and starter code for that override.

An assignment is one use of an icon in a rule, such as the checkmark shown for the Ready status. The saved icon is the reusable artwork you chose for that assignment. Several rules can use the same saved icon.

### Find the right selector

On desktop, open DayBack’s top-right (…) menu and choose **Configure Icons**. In the **Icon List**, open your rule and go to **Icon Selection → Custom CSS**. If the rule uses different artwork per value, open the picker for the value you want, or for **All other values**, and use **Custom CSS** there. The tab is available once that assignment has artwork.

| Selector choice | When to use it |
| --- | --- |
| **Only this use of the icon** | Style the icon for this rule or this mapped value. The style stays with that assignment even if you choose a different icon for it later. |
| **Every use of this saved icon** | Style the same saved icon across rules. For example, one CSS rule can style the same checkmark for Ready appointments and completed tasks. The style follows the checkmark wherever it’s still used. |

Choose **All devices** to include desktop and mobile, or **Mobile only** to limit the override to mobile. Then choose what you want to style. **Icon Appearance** styles the icon on the calendar, **Calendar Hover Highlight** styles the event’s hover outline, and **Unscheduled Events** styles icons in the right hand sidebar. These choices determine the conditions under which the copied CSS applies.

For icon styles, the copied class starts with `dbkext-event-icon-rules-use-` for one assignment or `dbkext-event-icon-rules-artwork-` for all uses of the saved icon. Copy the full selector for your icon. The examples below use `assignment-example` as a placeholder.

### Change one icon’s color and size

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

If you use an [**On Icon Click** action to change the icon’s color](#give-immediate-click-feedback), remove the matching `--dbkext-eir-icon-color` declaration. As long as that CSS declaration applies, its color takes precedence over the JavaScript change.

### Style the ring on a hovered event

When someone hovers over an event or its exposed corner badge, DayBack can outline both and temporarily bring them above overlapping events. Open **Calendar Hover Highlight** to copy a selector for both rings. If your Custom CSS targets only certain events, their corner badges follow the ring color, width, and offset set on those events.
```css
#calendar :is(.fc-event, .dbkext-event-icon-rules-badge-anchor):has([data-assignment-id="assignment-example"]),
.mobile :is(.fc-event, .dbkext-event-icon-rules-badge-anchor):has([data-assignment-id="assignment-example"]) {
  --dbkext-eir-hover-ring-color: #2563eb;
  --dbkext-eir-hover-ring-width: 2px;
  --dbkext-eir-hover-ring-offset: 2px;
}
```
Set the width to `0px` to suppress the ring for this selector while preserving foreground promotion. When active, the ring uses the `.dbkext-event-icon-rules-hover-ring` class on the event and its badge anchor. If two matching icons specify a ring for the same event, normal CSS specificity and source order decide which style wins. Use [the page-wide hover controls](#control-hover-stacking-and-sidebar-visibility) to change the stacking behavior itself.

### Give Unscheduled icons their own colors

In **Unscheduled Events**, use **Copy CSS** to get a sidebar-specific selector. The second block lets you tune contrast for DayBack’s Dark Mode. When an event has more icons than fit in its sidebar row, a button such as **+3** shows how many are hidden. The same colors apply to those extra icons when you click the button to show them.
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

## Add a tooltip or quick action

Your saved rule decides when the icon appears. To give it something to do when someone hovers or clicks, add a handler in the wizard’s **Advanced** editor. A handler is a small piece of JavaScript that runs on that interaction. Try it on a calendar event that already shows the icon.

In **Configure Icons → Icon List**, open the (…) menu on your rule’s card and choose **Advanced**. Pick **On Icon Hover** or **On Icon Click** and paste the example’s function body into **JavaScript**. Choose **View examples** to see more snippets. Turn off the trigger’s **Enable action** switch to pause it and keep its code. Once you're done adding a custom handler, choose **Apply & Return to Icon List**, close settings, and try the interaction on the calendar.

### Show a message on hover

Use the **On Icon Hover** editor. `targetElement: element` anchors the tooltip to the exact icon under the pointer, including a corner badge.
```js
const tip = dbk.tooltip('This appointment is ready for confirmation.', {
    event,
    targetElement: element,
    hideOnClick: false,
});
onCleanup(() => { tip?.hide(true); });
```
DayBack handles ordinary tooltip dismissal. The `onCleanup` callback runs when DayBack removes the icon or its handler. Here, `tip?.hide(true)` closes the tooltip if DayBack created one. You can also use cleanup to cancel a request for appointment details when someone switches calendar views.

### Show event details in a styled tooltip

When you include an event field, put it in a DOM node with `textContent` first. That lets the title display as text even if it contains HTML characters. Set `className` to give this tooltip its own CSS selector.
```js
const title = document.createElement('strong');
title.textContent = String(event.title || 'Untitled event');

const tip = dbk.tooltip(title.outerHTML + '<div>Ready for confirmation</div>', {
    event,
    targetElement: element,
    className: 'appointment-confirmation-tip',
    hideOnClick: false,
});
onCleanup(() => { tip?.hide(true); });
```
```
.tooltip-custom.appointment-confirmation-tip .tooltip-inner strong {
  display: block;
  margin-bottom: 0.25rem;
}
```
**On Icon Hover** shows the details when someone moves a mouse pointer over the icon. To open the details by tapping or clicking, put the same code in **On Icon Click**. The next example shows how to choose between the two handlers based on the device.

### Show details on desktop hover and mobile tap

Copy the styled tooltip JavaScript above into both action tabs. Add the matching line below at the top of each editor. DayBack’s `isMobileDevice` setting tells each action whether to continue to the tooltip code. In **On Icon Hover**, skip the tooltip on mobile so it opens on desktop hover.
```js
if (seedcodeCalendar.get('config').isMobileDevice) return;
```
In **On Icon Click**, skip the tooltip on desktop so it opens when someone taps the icon on a phone or tablet.
```js
if (!seedcodeCalendar.get('config').isMobileDevice) return;
```
To open the event itself, tap or click elsewhere on the event pill.

### Give immediate click feedback

Open **On Icon Click** and try this with a recolorable icon. Clicking the icon on one appointment turns it blue until the next redraw. If that appointment appears in two resource lanes, its icon turns blue in both lanes. Other appointments keep their colors, even if they use the same rule and artwork.
```js
icon.setColors({ iconColor: '#2563eb' });
```
`iconColor` sets the color of the artwork. `backgroundColor` sets the fill behind it, and `borderColor` sets the outline where the placement supports those options. To choose different artwork, use [`setArtwork()`](#swap-in-saved-artwork) with a saved icon ID or short code.

For a color that comes back after a browser refresh, [base it on a saved rule](#keep-the-result-after-a-redraw-or-refresh).

## Change an icon during an interaction

Use the `icon` handle for immediate feedback, such as previewing another color or briefly hiding the icon someone clicked. The change applies to that event’s icon and its visible copies. When DayBack redraws the icons, it evaluates the saved rules again. Switching views, resizing the window enough to trigger an icon redraw, or refreshing the browser can therefore bring a hidden icon back or restore its original artwork and colors. This can happen before a timer in your handler finishes.

### Swap in saved artwork

In **Icon Selection → Browse Icons**, choose the alternate artwork. Open **Edit Details** on the **Selected Icon** card, enter a **Short code** such as `complete`, and select **Save to Saved Icons**. The artwork stays in the group’s library even if you discard the rule edit.

Short codes are unique across the group. Saved Icons keeps the capitalization you enter. Lookup ignores case and surrounding spaces, so `complete` and ` Complete ` refer to the same code. To add a code to artwork you’ve already saved, choose **Edit** on its card in **Saved Icons**. Select **Protect for icon actions** to prevent deletion or a short-code change until you clear the protection and save.

Use the short code in **On Icon Click** to swap the artwork.
```js
icon.setArtwork({ shortCode: 'complete' });
```
You can also use `icon.setArtwork({ iconId: 'your-saved-icon-id' })` with the exact artwork ID. For an icon already on the calendar, inspect its `data-icon-id` or read `icon.iconId` in its handler. Supply exactly one selector for artwork that already exists in Saved Icons.

If the code or its artwork is missing, `setArtwork()` leaves the current artwork in place and throws `UNKNOWN_ICON`. An uncaught error suspends the click handler. Check the code in **Saved Icons**, then reapply the action in **Advanced**. The [click menu example](#build-a-click-menu) shows how to catch a lookup error and continue.

### Check event data and choose colors for both themes

This click action supplies feedback only when the event has a title and its status list contains `Ready`. Substitute a status from your own calendar. A quiet `return` is enough when the event doesn’t meet your action’s conditions.
```js
const title = typeof event.title === 'string' ? event.title.trim() : '';
const isReady = Array.isArray(event.status) && event.status.includes('Ready');
if (!title || !isReady) return;

icon.setColors({
    iconColor: { kind: 'adaptive', lightMode: '#166534', darkMode: '#86efac' },
});
```
You can set a background and border on a corner badge, a top-right icon, or an icon on a Horizon duration bar. If any visible copy of that event’s icon sits before the event title or after the time in Horizon, a call that includes `backgroundColor` or `borderColor` raises an error before changing any color. Use `iconColor` alone for those placements.
```js
icon.setColors({
    iconColor: { kind: 'adaptive', lightMode: '#1d4ed8', darkMode: '#93c5fd' },
    backgroundColor: { kind: 'adaptive', lightMode: '#eff6ff', darkMode: '#172554' },
    borderColor: null,
});
```
### What you can pass to setColors()

Pass one object to `icon.setColors()`. Each key chooses the part of the icon to change, and its value says what color to use. Include at least one of the keys below. Any part you leave out keeps its current color.

| Key | What it changes |
| --- | --- |
| `iconColor` | The artwork color for a recolorable icon. |
| `backgroundColor` | The fill behind the artwork on placements with a background. |
| `borderColor` | The outline on placements with a border. |

Each key accepts the same set of values. You can mix formats in one call, for example a hex artwork color, an `rgba()` background, and `null` for the border.

| Value | Example and format |
| --- | --- |
| Hex string | `'#2563eb'`. Use 3 or 6 hex digits for a solid color, or 4 or 8 with the alpha digits at the end. |
| RGB string | `'rgb(37, 99, 235)'`. Use comma-separated red, green, and blue values from 0 to 255. |
| RGBA string | `'rgba(37, 99, 235, 0.5)'`. Use the same RGB values plus opacity from 0 to 1. |
| `null` | Clears the color override for that part. With no matching CSS override, the artwork uses its default color and the background or border becomes transparent. |
| Adaptive object | `{ kind: 'adaptive', lightMode: '#166534', darkMode: 'rgb(134, 239, 172)' }`. Supply all three keys. Both theme values must be hex, RGB, or RGBA strings. |

For a solid color like blue, use its hex, RGB, or RGBA value. CSS color names such as `'blue'` and CSS expressions such as `'var(--accent)'` are invalid in `setColors()`.

### Show a spinner while a click action is busy

When a click starts work that takes a moment, show a spinner in the icon’s place so the person knows their click registered. Try this in **On Icon Click**. It simulates a one-second wait, then checks the appointment’s status and shows a message. In your own action, use the same pattern while waiting for your request or save to finish.

`icon.setSpinning(true)` shows the built-in spinner in the icon’s existing space. Call `icon.setSpinning(false)` to show the artwork again.
```js
icon.setSpinning(true);
return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
        removeCleanup();
        try {
            if (icon.isCurrent()) {
                icon.setSpinning(false);
                const isReady = Array.isArray(event.status) && event.status.includes('Ready');
                dbk.showMessage(isReady ? 'Ready for confirmation.' : 'This appointment is still waiting for confirmation.', 0, 3000);
            }
            resolve();
        } catch (error) {
            reject(error);
        }
    }, 1000);

    const removeCleanup = onCleanup(() => {
        clearTimeout(timer);
        if (icon.isCurrent()) icon.setSpinning(false);
        resolve();
    });
});
```
The returned Promise keeps another click on the same event’s icon from starting the work again. If the icon or its handler is removed first, `onCleanup` stops the timer and resolves the Promise. When using a real request, you can cancel it there if it supports cancellation.

Try switching calendar views during the wait. A redraw restores the saved artwork even if work is still pending. `icon.isCurrent()` checks that the old handle can still update the icon before the callback changes it or shows its message. If a result needs to appear after redraw, [base it on a saved rule](#keep-the-result-after-a-redraw-or-refresh).

### Style the spinner or spin your own artwork

To change the built-in spinner’s color, set `iconColor` before you start it. This works even when the rule normally shows full-color artwork.
```js
icon.setColors({ iconColor: '#2563eb' });
icon.setSpinning(true);
```
To use your own spinner, save recolorable artwork with the short code `checking-spinner`. Paste this example into **On Icon Click**. It swaps in the saved artwork, colors it blue, and spins it for one second. It restores the rule’s appearance when the timer finishes or the handler is cleaned up. The returned Promise keeps repeat clicks from starting a second timer.
```js
icon.setArtwork({ shortCode: 'checking-spinner' });
icon.setColors({ iconColor: '#1d4ed8' });
icon.setSpinning(true, { mode: 'artwork' });

return new Promise((resolve, reject) => {
    function finish() {
        try {
            if (icon.isCurrent()) icon.reset();
            resolve();
        } catch (error) {
            reject(error);
        }
    }

    const timer = setTimeout(() => {
        removeCleanup();
        finish();
    }, 1000);

    const removeCleanup = onCleanup(() => {
        clearTimeout(timer);
        finish();
    });
});
```
To color the surface as well, replace the `setColors()` call with the one below. Use it when every rendered copy supports a background and border, such as a corner badge, top-right icon, or Horizon duration-bar icon.
```js
icon.setColors({
    iconColor: '#1d4ed8',
    backgroundColor: 'rgba(239, 246, 255, 0.9)',
    borderColor: '#93c5fd',
});
```
The same colors work with the built-in spinner. If your workflow should keep the chosen artwork and colors after the work finishes, call `icon.setSpinning(false)` in place of `icon.reset()`.

### Keep the result after a redraw or refresh

When the icon should reflect a lasting change, use a saved rule in **Configure Icons** whose condition checks the event’s final state. For example, show a reminder when the appointment’s status is **Ready**. When the appointment is saved as **Confirmed**, the reminder stops matching. If you want a checkmark in its place, add a rule that matches **Confirmed** and uses that artwork and color. When someone refreshes, DayBack reads the saved status and makes the same decision again. A click that only calls `hide()`, `setArtwork()`, or `setColors()` gives immediate feedback for the current display.

If your workflow already saves the final status, you can let the rules pick the new icon as soon as the calendar redraws. If the save leaves the old icon on screen, you can explicitly request a repaint once DayBack’s loaded events contain the updated value. In your existing DayBack action, run this after the update has completed.
```js
const api = seedcodeCalendar.get('dbkext-event-icon-rules')?.iconActions;
api?.rerender();
```
`api.rerender()` reevaluates the saved rules for loaded events and repaints the calendar and Unscheduled sidebar. DayBack also exposes a scheduled-calendar repaint through `fullCalendar('rerenderEvents')`. If the change was saved in another system and DayBack still holds the old value, refresh the event data from its source first. A repaint uses the values DayBack already has.

## Enable or pause an icon action

Each trigger has an **Enable action** switch. Turning it off keeps the code saved. Use the Icon List’s switch to turn the whole rule off. Event Icon Rules runs in the DayBack app only.

## Choose artwork or skip an icon before it renders

Use **Advanced → Before Icon Render** when a saved rule already matches the event and you need a final display decision. The code runs once per matching icon assignment per event on every icon redraw. Copies of the same event use the same result. Read the loaded event through `event` or its `editEvent` alias. This trigger runs synchronously, before any icon element is available. Use `icon.setArtwork()` and `icon.setColors()` to change the proposed display. Background and border colors appear wherever the placement supports them.

### Choose artwork and color based on status

Save alternate artwork with the short code `ready-appointment`. Set **Prevent default action** to **No**. Events without the Ready status keep their usual appearance.

```js
if (Array.isArray(event.status) && event.status.includes('Ready')) {
    icon.setArtwork({ shortCode: 'ready-appointment' });
    icon.setColors({ iconColor: '#15803d' });
}
```

### Show an internal icon to selected staff

In **Before Icon Render**, set **Prevent default action** to **Yes**. Use `action.callbacks.confirm()` to draw the icon or `action.callbacks.cancel()` to skip it. The first decision wins. If the code fails or finishes without a decision, the icon stays hidden and an administrator gets a notice. When **Prevent default action** is set to **No**, the rule draws automatically and the callbacks have no effect. If the code fails in that mode, the saved appearance is used.

```js
const email = String(seedcodeCalendar.get('config')?.account || '').trim().toLowerCase();
const allowed = ['dispatcher@example.com', 'supervisor@example.com'];

if (allowed.includes(email)) {
    action.callbacks.confirm();
} else {
    action.callbacks.cancel();
}
```

For a Salesforce role check, load the signed-in user’s role ID once in a live DayBack app action. In that action’s completion callback, store the verified ID and request an icon repaint. Here `verifiedRoleId` is the lookup result. Cache `null` if the lookup fails.

```js
seedcodeCalendar.init('appointment-viewer-role', verifiedRoleId || null, true);
const iconActions = seedcodeCalendar.get('dbkext-event-icon-rules')?.iconActions;
try {
    iconActions?.rerender();
} catch (error) {
    if (error.code !== 'UNAVAILABLE') throw error;
    // If the calendar is still starting, its first render reads the cached role.
}
```

Read the cached ID from **Before Icon Render** with **Prevent default action** set to **Yes**. Until the lookup succeeds, the icon stays hidden. Replace `YOUR_SALESFORCE_ROLE_ID` with the ID for your team.

```js
const roleId = seedcodeCalendar.get('appointment-viewer-role');
if (roleId === 'YOUR_SALESFORCE_ROLE_ID') {
    action.callbacks.confirm();
} else {
    action.callbacks.cancel();
}
```

These examples customize icon visibility. Use your source’s access settings to control who can see the event data.

## Use the Icon Actions API from another action

For a tooltip or quick action tied to one rule, start with its **Advanced** editor. Use the Icon Actions API from an existing DayBack app action when a workflow needs to look up rules, temporarily take over a handler, turn sidebar icons on or off for the current page, or change whether hovered events come to the front. Run these snippets after Event Icon Rules has initialized, for example from **After Events Rendered**. The examples in this section share the `api` variable from the first snippet.

### Find a rule and register a click handler

Copy the **Icon Action ID** from the rule’s **Advanced → Rule Details** tab. Use that ID in your app action. The display name can be shared by multiple rules. If you edit the Icon Action ID later, update any code or selectors that use it. The same screen’s **Technical Details** section contains the **Permanent Rule ID**, which you can pass as `ruleId` instead.
```js
const api = seedcodeCalendar.get('dbkext-event-icon-rules')?.iconActions;
if (!api) return;

const rule = api.getRule({ iconActionId: 'appointment-confirmation' });
if (!rule) return;

const registration = api.register({
    iconActionId: rule.iconActionId,
    handlerType: 'click',
    registrationKey: 'confirmation-click',
    action: ({ icon }) => {
        icon.setArtwork({ shortCode: 'complete' });
    },
});
```
The function you register receives an object with `event`, `editEvent`, `icon`, `element`, and `onCleanup`. In this example, the function runs the next time someone clicks this rule’s icon. The rule must be visible here and switched **On** in the Icon List. If an app action has paused the rule’s click and hover handlers with `rule.disable()`, they stay paused on this page until `rule.enable()` is called or DayBack is reloaded.

DayBack chooses one handler for each interaction. For a click, it uses the most recently added external click handler for that rule. When no external click handlers are registered, DayBack uses the rule’s enabled click code from the wizard. Hover works the same way.

An app action such as **After Events Rendered** can run every time the calendar redraws. Give its registration a consistent `registrationKey`, like `confirmation-click` above, so each run reuses the same registration for that rule and interaction. A new function under that key replaces the old one without changing which registration takes priority. With no key, every redraw would add another registration, and removing the newest one could bring back a leftover copy of the same handler.

### Remove a temporary override or recover a handler

A temporary workflow can register another handler for the same rule and trigger. Keep the returned registration so you can remove that specific override when the workflow ends.
```
const temporary = api.register({
    iconActionId: rule.iconActionId,
    handlerType: 'click',
    action: ({ icon }) => { icon.hide(); },
});

// Run this when the workflow ends.
temporary.unregister();
```
Unregistering the selected handler makes the previous external handler eligible again. When the last external handler is removed, the enabled wizard handler becomes the baseline again. Use `rule.clearHandlers()` to clear all external registrations for a rule, or pass `{ handlerType: 'click' }` or `{ handlerType: 'hover' }` to clear one trigger. Use `rule.disable()` to clear both external stacks and pause both wizard handlers for the session, while keeping the icons and saved code. `rule.enable()` allows actions again. Cleared external registrations need to be registered again.

If a handler throws or its returned Promise rejects, DayBack reports the error and suspends that rule’s trigger. Earlier handlers stay inactive for that trigger. After fixing the issue, use `rule.retry({ handlerType: 'click' })` or `rule.retry({ handlerType: 'hover' })` to allow the next interaction. Reloading clears session overrides and suspensions. Your app actions can then register their handlers again.

### Control hover stacking and sidebar visibility

Open **Icon List** and select the **Advanced Settings** gear beside the saved icon count. These four settings are on by default.

| Setting | What it does |
| --- | --- |
| **Outline events on hover** | Draws a ring around a hovered event and its corner badges. |
| **Bring hovered events to the front** | Shows the hovered event above overlapping events. |
| **Include events without corner badges** | Includes events with no corner badges when bringing hovered events to the front. |
| **Show icons in Unscheduled Events** | Shows matching icons beside events in the Unscheduled sidebar. |

Choose **Apply & Return to Icon List** to save the settings for the group and apply them in your calendar. Other open calendars pick up the settings when reloaded. **Cancel** discards edits made on this screen.

An icon action can temporarily override the outline, stacking, or sidebar visibility. Outline and stacking work independently.
```js
const previousHover = api.getHoverAppearance();
api.setHoverAppearance({ focusRing: false });    // Hide every ring while keeping current stacking.
api.setHoverAppearance({ bringToFront: false }); // Use normal stacking.
api.setHoverAppearance(previousHover);           // Restore the settings you started with.
```
Each setter call applies across the calendar immediately, including to the event already under the pointer. Omitted settings keep their current value. Custom click and hover handlers continue to work.
```js
const previousSidebar = api.getUnscheduledIconsEnabled();
api.setUnscheduledIconsEnabled(false);
// Restore sidebar icons when the workflow ends.
api.setUnscheduledIconsEnabled(previousSidebar);
```
API overrides last for the current page. Reloading restores the settings saved for the group.

## Build a click menu

An event icon can open a contextual menu and show whether it’s open or closed. In this example, a right chevron invites people to click. When the menu opens, the icon switches to an up chevron. When the menu closes, the right chevron returns.

Using the **Configure Icon** wizard, set the rule’s artwork to a right chevron so the icon starts in the closed state. Then save an up chevron from **Browse Icons** with an arbitrary short code, such as `details-open`. The short code is the name the handler uses to find the up chevron in **Saved Icons**. You can choose your own name if you also update the code below. Select **Protect for icon actions** to keep that name and artwork available to the handler, then choose **Save to Saved Icons**. If you opened the right-chevron rule’s picker for this step, discard the rule edit after saving the artwork. The up chevron stays in Saved Icons and the rule keeps its right chevron.

Your menu’s custom button then changes the icon color and closes the menu. **Close**, Escape, or a second click on the event’s icon also closes the menu. The example changes only the displayed icon.

Run the registration once per page after Event Icon Rules has initialized. If your app action runs on every **After Events Rendered** callback, guard this setup so it runs once or reuse the same handler function and its `openMenus` map. The registration key keeps the same slot, but passing a new function disposes the previous handler and closes any menu it opened.
```js
const api = seedcodeCalendar.get('dbkext-event-icon-rules')?.iconActions;
const rule = api?.getRule({ iconActionId: 'appointment-confirmation' });
if (!rule) return;

const openMenus = new Map();
api.register({
    iconActionId: rule.iconActionId,
    handlerType: 'click',
    registrationKey: 'confirmation-menu',
    action: ({ event, icon, element, onCleanup }) => {
        const closeOpenMenu = openMenus.get(icon.logicalId);
        if (closeOpenMenu) {
            closeOpenMenu();
            return;
        }

        const startingArtwork = icon.iconId;
        const menuId = 'icon-menu-' + utilities.generateUID();
        let menu;
        let artworkChanged = false;
        let removeCleanup = () => {};

        function close() {
            tip?.setKeepAlive(false);
            tip?.hide(true);
        }

        function previewGreen() {
            icon.setColors({ iconColor: '#22aa55' });
            close();
        }

        function onMenuKeydown(keyEvent) {
            if (keyEvent.key === 'Escape') close();
        }

        const tip = dbk.tooltip(
            '<div id="' + menuId + '">' +
                '<button type="button" data-choice="preview">Preview green</button>' +
                '<button type="button" data-choice="close">Close</button>' +
            '</div>',
            {
                event,
                targetElement: element,
                hide: true,
                hideOnClick: false,
                postRenderFunction: () => {
                    menu = document.getElementById(menuId);
                    if (!menu) return;

                    const previewButton = menu.querySelector('[data-choice="preview"]');
                    previewButton.addEventListener('click', previewGreen);
                    menu.querySelector('[data-choice="close"]').addEventListener('click', close);
                    menu.addEventListener('keydown', onMenuKeydown);
                    previewButton.focus();
                },
                postDestroyFunction: () => {
                    openMenus.delete(icon.logicalId);
                    if (menu) {
                        menu.querySelector('[data-choice="preview"]').removeEventListener('click', previewGreen);
                        menu.querySelector('[data-choice="close"]').removeEventListener('click', close);
                        menu.removeEventListener('keydown', onMenuKeydown);
                    }
                    removeCleanup();
                    if (artworkChanged && icon.isCurrent()) {
                        icon.setArtwork({ iconId: startingArtwork });
                    }
                },
            }
        );

        if (!tip) return;
        removeCleanup = onCleanup(close);
        openMenus.set(icon.logicalId, close);
        try {
            try {
                artworkChanged = icon.setArtwork({ shortCode: 'details-open' }).applied;
            } catch (error) {
                if (error.code !== 'UNKNOWN_ICON' && error.code !== 'AMBIGUOUS_ICON') throw error;
            }
            tip.setKeepAlive(true);
            tip.show();
        } catch (error) {
            close();
            throw error;
        }
    },
});
```
The tooltip is created hidden so the handler can register a cleanup handler before showing it. The `postRenderFunction` wires up the buttons after their HTML exists. Setting `setKeepAlive(true)` gives someone time to move the pointer from the icon into the menu. The `close()` function releases keep-alive and uses `hide(true)` so dismissal works while the pointer is still inside the tooltip. Cleanup closes the tooltip if the icon or handler goes away. A redraw can restore the saved rule’s artwork before the menu closes, so the example checks `icon.isCurrent()` before restoring the starting chevron.

The `setArtwork()` function looks only in **Saved Icons** and leaves the current artwork in place if it can’t resolve the replacement. We also monitor for error codes:

* `UNKNOWN_ICON` means the short code or its saved artwork is missing.
* `AMBIGUOUS_ICON` means more than one saved icon matches.

This example catches both codes so the menu still opens with the right-facing chevron. An uncaught error is reported by DayBack and suspends the rule’s click action until you repair and retry it. Check the code in **Saved Icons**, then retry the click action or reapply it in **Advanced**.

## API reference

Use this section when you need to check what a call accepts or what you can read inside a handler. The Icon Actions API is version `1`. Its controls apply to the current page, and the example handlers treat loaded event data as read-only.

### Page and rule controls

A rule selector is either `{ iconActionId: 'appointment-confirmation' }` or `{ ruleId: 'your-permanent-rule-id' }`. Pass one nonempty ID and match its spelling exactly. A handler type is either `'click'` or `'hover'`.

| API member | Arguments and result |
| --- | --- |
| `api.version` | Read-only number, currently `1`. |
| `api.listRules()` | Returns an array of rule controls in Icon List order, including rules switched off. |
| `api.getRule(selector)` | Returns one rule control, or `null` if the ID has no match. |
| `api.register(options)` | Takes one rule selector plus `handlerType`, an `action(context)` function, and an optional nonempty `registrationKey` string. Returns a registration. |
| `api.rerender()` | Rebuilds icons for loaded events and clears handler suspensions. Returns nothing. This runs cleanup and makes old handles stale. External registrations and pending click locks survive. No provider fetch or event save is requested. |
| `api.getHoverAppearance()` | Returns a snapshot with boolean `focusRing` and `bringToFront` properties. |
| `api.setHoverAppearance(options)` | Takes one or both of `focusRing` and `bringToFront` as booleans. Returns the updated snapshot. |
| `api.getUnscheduledIconsEnabled()` | Returns the current sidebar visibility as a boolean. |
| `api.setUnscheduledIconsEnabled(enabled)` | Takes a boolean and returns the resulting boolean. |

Each rule exposes read-only `name`, `ruleId`, `iconActionId`, `enabled`, `visibleRuleEnabled`, `placements`, and `handlers`. Use `visibleRuleEnabled` to check the saved On/Off switch and `enabled` to check whether session actions are allowed. Each read of `handlers` gives a snapshot with a `click` and a `hover` entry. Each entry has `source` (`'external'`, `'inline'`, or `'none'`), `registrationId` (string or `null`), `externalCount` (number), and `suspended` (boolean). Check those flags alongside `source` when diagnosing a handler that appears eligible.

The rule methods return that rule control. They are `enable()`, `disable()`, `clearHandlers()`, `clearHandlers({ handlerType })`, and `retry({ handlerType })`. Retry clears suspension for one trigger. The next interaction runs the handler when the rule is enabled and there’s no unresolved Promise for that target.

A registration exposes read-only `id`, `rule`, `handlerType`, and `registrationKey` (string or `null`). Its `unregister()` method returns `true` if it removed the registration and `false` if it was already gone.

### Handler inputs and cleanup

The wizard supplies the click and hover inputs directly. An external click or hover handler receives them as properties of its context object. [Before Icon Render](#choose-artwork-or-skip-an-icon-before-it-renders) uses its own display controls and is configured in the wizard.

| Input | What you receive |
| --- | --- |
| `event` | The loaded DayBack event the rule evaluated. Read fields such as `event.title` and `event.status` from it. |
| `editEvent` | An alias for the same loaded event. Treat both names as read-only. |
| `icon` | A handle for the icon emitted by this rule on this event. |
| `element` | The actual icon HTML element that received the interaction. Use it to anchor tooltips, including corner badges that can sit outside the event pill. |
| `onCleanup(callback)` | Registers a synchronous cleanup function. Returns a no-argument function that removes the registration without running the callback. |

Return nothing for synchronous work, or return a Promise that resolves without a value. While a click Promise is pending, repeat clicks on that logical icon are ignored across copies and redraws. Hover blocks repeat entries on the same element while its Promise is pending. Give long-running work a timeout and use cleanup to cancel requests or timers you own.

Cleanup runs when a target is removed, an explicit rebuild replaces it, its handler is disposed, or its rule is disabled or deleted. Pointer leave and normal Promise settlement leave cleanup registered. A failure from a disposed invocation can be reported without suspending its replacement.

### Icon handle

| Read-only member | What it tells you |
| --- | --- |
| `ruleId`, `iconActionId`, `iconId` | Permanent rule identity, readable action identity, and current artwork ID. |
| `eventKey`, `logicalId` | Session identities for the event occurrence and the emitted icon. Use them to correlate visible copies during the current session. |
| `placements` | The saved `regular` and `horizon` choices, also available as `rule.placements`. |
| `placement` | The activated element’s `displayType` and resolved `position`. |
| `geometry` | Snapshot of the saved assignment’s `profiles`, keyed by `regular-inline`, `regular-badge`, `regular-top-right-row`, `horizon-after-time`, and `horizon-nub`. Each has numeric pixel adjustments `iconSize`, `offsetX`, `offsetY`, and `containerSize`. |
| `match` | `{ kind, values, fallback }`. `kind` is `'conditional'` or `'mapping'`. `values` lists strings associated with the selected mapping icon and is empty for a conditional rule or fallback. `fallback` identifies an **All other values** result. |
| `appearance` | Snapshot of `{ icon, background, border, visible, spinning, spinMode }`. `spinMode` is `'built-in'`, `'artwork'`, or `null` when stopped. |

Regular placement is `{ kind: 'inline' }` (before the title), `{ kind: 'chip' }` (top-right row), or `{ kind: 'badge', position }` with `position` set to `'top-left'`, `'top-right'`, `'bottom-left'`, or `'bottom-right'`. Horizon placement is `'after-time'`, `'nub'` (duration bar), or `'hidden'`. A regular target has `displayType: 'regular'` and its regular placement object as `position`. A Horizon target has `displayType: 'horizon'` and `'after-time'` or `'nub'` as its position. Hidden Horizon icons have no target. Use the saved rule or the supported CSS properties to change layout.

| Method | Arguments and behavior |
| --- | --- |
| `icon.isCurrent()` | Returns whether the handle can still change the rendered icon. |
| `icon.setArtwork(selector)` | Takes exactly one of `{ shortCode }` or `{ iconId }`, with a string identifying saved artwork. |
| `icon.setColors(colors)` | Takes at least one of `iconColor`, `backgroundColor`, and `borderColor`. Omitted colors keep their values. Updates one icon for one event, including its visible copies. |
| `icon.setSpinning(spinning, options?)` | Takes `true` to start spinning or `false` to stop. The optional `{ mode: 'built-in' }` is the default. Pass `{ mode: 'artwork' }` to rotate the current artwork. Both apply to the same event’s copies until redraw or reset. |
| `icon.hide()` | Hides the rendered copies. |
| `icon.show()` | Shows those copies again. The icon must already have been rendered by a matching rule and fit the placement’s capacity. |
| `icon.reset()` | Restores the rule-derived artwork, colors, and visibility and clears the spinner for these copies. |

The appearance methods return `{ applied: true }` or `{ applied: false, reason: 'stale-icon' }`. See [the color options](#what-you-can-pass-to-setcolors) for the values `setColors()` accepts. CSS custom properties support CSS values such as `currentColor` and `transparent`.

### Errors and rendered selectors

Invalid API requests can throw an `IconRuleActionError` with a `code` you can check from JavaScript. A stale handle reports its return value instead.

| Code | Meaning |
| --- | --- |
| `INVALID_ARGUMENT` | An option or selector has an invalid shape or value. |
| `UNKNOWN_RULE` | The requested rule is missing or has been removed. |
| `INVALID_TRIGGER` | Use `'click'` or `'hover'`. |
| `UNKNOWN_ICON` | The saved artwork could not be resolved. |
| `AMBIGUOUS_ICON` | More than one saved icon matched the artwork selector. |
| `UNAVAILABLE` | Rule configuration or repaint is unavailable. |
| `UNSUPPORTED_CHANNEL` | A visible placement cannot apply the requested background or border. |
| `INVALID_COLOR` | A supplied color is outside the supported formats or ranges. |

For long-lived CSS, start with the wizard’s generated assignment or artwork classes. For example, to style a calendar rule by its readable Icon Action ID, use `#calendar .dbkext-event-icon-rules-icon[data-icon-action-id="appointment-confirmation"]`. That selector follows the ID, so update it if you change the ID in Advanced. If you build a selector from a JavaScript value, escape it with `CSS.escape()`. Use `element` inside a handler when you already have the target.

| Rendered attribute | What it identifies |
| --- | --- |
| `data-assignment-id` | The artwork assignment, including the selected mapping row where applicable. |
| `data-icon-id` | The current saved artwork. |
| `data-rule-id`, `data-icon-action-id` | The rule’s permanent ID and readable action ID. |
| `data-icon-display` | `regular` or `horizon`. |
| `data-icon-position` | `inline-before-title`, `top-right-row`, `badge-top-left`, `badge-top-right`, `badge-bottom-left`, `badge-bottom-right`, `horizon-after-time`, or `horizon-nub`. |
| `data-icon-event-id`, `data-icon-logical-id`, `data-icon-instance-id` | Session or render identities for inspecting an occurrence, its icon copies, and an individual element. Use the generated classes for durable styling. |

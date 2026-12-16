# 🛠️ Icon action recipes

[Icon Creator developer guide](README.md)

## On this page

- [Add a tooltip or quick action](#add-a-tooltip-or-quick-action)
- [Build a click menu](#build-a-click-menu)
- [Enable or pause an icon action](#enable-or-pause-an-icon-action)
- [Change an icon during an interaction](#change-an-icon-during-an-interaction)
- [Choose artwork or skip an icon before it renders](#choose-artwork-or-skip-an-icon-before-it-renders)
- [Show and style a spinner](#show-and-style-a-spinner)
- [Use the Icon Actions API from another action](#use-the-icon-actions-api-from-another-action)

## Add a tooltip or quick action

The conditions you saved decide when the icon appears. To give it something to do when someone hovers or clicks, add a handler in the wizard’s **Advanced** editor. A handler is a small piece of JavaScript that runs on that interaction. Try it on a calendar event that already shows the icon.

In **Configure Icons → Icon List**, open the (…) menu on your icon’s card and choose **Advanced**. Pick **On Icon Hover** or **On Icon Click** and paste the example’s function body into **JavaScript**. Choose **View examples** to see more snippets. Turn off the trigger’s **Enable action** switch to pause it and keep its code. Once you're done adding a custom handler, choose **Apply & Return to Icon List**, close settings, and try the interaction on the calendar.

**In this topic**

- [Show a message on hover](#show-a-message-on-hover)
- [Show event details in a styled tooltip](#show-event-details-in-a-styled-tooltip)
- [Show details on desktop hover and mobile tap](#show-details-on-desktop-hover-and-mobile-tap)
- [Give immediate click feedback](#give-immediate-click-feedback)

### Show a message on hover

In **Configure Icons → Icon List**, open the (…) menu for an icon already shown on the calendar and choose **Advanced**. Paste the snippet below into **On Icon Hover → JavaScript**, then choose **Apply & Return to Icon List**. Back on the calendar, hover over the icon to see the message.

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

Copy the [styled tooltip JavaScript](#show-event-details-in-a-styled-tooltip) into both action tabs. Add the matching line below at the top of each editor. DayBack’s `isMobileDevice` setting tells each action whether to continue to the tooltip code. In **On Icon Hover**, skip the tooltip on mobile so it opens on desktop hover.
```js
if (seedcodeCalendar.get('config').isMobileDevice) return;
```
In **On Icon Click**, skip the tooltip on desktop so it opens when someone taps the icon on a phone or tablet.
```js
if (!seedcodeCalendar.get('config').isMobileDevice) return;
```
To open the event itself, tap or click elsewhere on the event pill.

### Give immediate click feedback

Open **On Icon Click** and try this with a recolorable icon. Clicking the icon on one appointment turns it blue until the next redraw. If that appointment appears in two resource lanes, its icon turns blue in both lanes. Other appointments keep their colors, even if they show the same icon.
```js
icon.setColors({ iconColor: '#2563eb' });
```
`iconColor` sets the color of the artwork. `backgroundColor` sets the fill behind it, and `borderColor` sets the outline where the placement supports those options. To choose different artwork, use [`setArtwork()`](#swap-in-saved-artwork) with a saved icon ID or short code.

For a color that comes back after a browser refresh, [use a saved condition](#keep-the-result-after-a-redraw-or-refresh).

## Build a click menu

An event icon can open a contextual menu and show whether it’s open or closed. In this example, a right chevron invites people to click. When the menu opens, the icon switches to an up chevron. When the menu closes, the right chevron returns. The example is written for a separate DayBack app action. See [how to find your icon and register a click handler](#find-a-rule-and-register-a-click-handler) if you’re setting one up for the first time.

Using the **Configure Icon** wizard, set the icon’s artwork to a right chevron so the icon starts in the closed state. Then save an up chevron from **Browse Icons** with an arbitrary short code, such as `details-open`. The short code is the name the handler uses to find the up chevron in **Saved Icons**. You can choose your own name if you also update the code below. Select **Protect for icon actions** to keep that name and artwork available to the handler, then choose **Save to Saved Icons**. If you opened the right-chevron icon’s picker for this step, discard the icon edit after saving the artwork. The up chevron stays in Saved Icons and the original icon keeps its right chevron.

Your menu’s custom button then changes the icon color and closes the menu. **Close**, Escape, or a second click on the event’s icon also closes the menu. The example changes only the displayed icon.

Run the registration once per page after Icon Creator has initialized. If your app action runs on every **After Events Rendered** callback, guard this setup so it runs once or reuse the same handler function and its `openMenus` map. The registration key keeps the same slot, but passing a new function disposes the previous handler and closes any menu it opened.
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
The tooltip is created hidden so the handler can register a cleanup handler before showing it. The `postRenderFunction` wires up the buttons after their HTML exists. Setting `setKeepAlive(true)` gives someone time to move the pointer from the icon into the menu. The `close()` function releases keep-alive and uses `hide(true)` so dismissal works while the pointer is still inside the tooltip. Cleanup closes the tooltip if the icon or handler goes away. A redraw can restore the saved artwork before the menu closes, so the example checks `icon.isCurrent()` before restoring the starting chevron.

The `setArtwork()` function looks only in **Saved Icons** and leaves the current artwork in place if it can’t resolve the replacement. We also monitor for error codes:

* `UNKNOWN_ICON` means the short code or its saved artwork is missing.
* `AMBIGUOUS_ICON` means more than one saved icon matches.

This example catches both codes so the menu still opens with the right-facing chevron. An uncaught error is reported by DayBack and suspends the icon’s click action until you repair and retry it. Check the code in **Saved Icons**, then retry the click action or reapply it in **Advanced**.

## Enable or pause an icon action

Each trigger has an **Enable action** switch. Turning it off keeps the code saved. In the Icon List, **Custom code** marks an icon with a saved, enabled handler. **Custom code paused** appears when all its saved handlers are off. Hover over or focus the marker to check each saved handler’s status. Select the badge to open **Advanced icon actions** for that icon. Use the Icon List’s switch to turn the icon off. Icon Creator runs in the DayBack app only.

## Change an icon during an interaction

Use the `icon` handle for immediate feedback, such as previewing another color or briefly hiding the icon someone clicked. The change applies to that event’s icon and its visible copies. When DayBack redraws the icons, it checks the saved icon conditions again. Switching views, resizing the window enough to trigger an icon redraw, or refreshing the browser can therefore bring a hidden icon back or restore its original artwork and colors. This can happen before a timer in your handler finishes.

**In this topic**

- [Check event data and choose colors for both themes](#check-event-data-and-choose-colors-for-both-themes)
- [What you can pass to setColors()](#what-you-can-pass-to-setcolors)
- [Swap in saved artwork](#swap-in-saved-artwork)
- [Show a linked image for this event](#show-a-linked-image-for-this-event)
- [Keep the result after a redraw or refresh](#keep-the-result-after-a-redraw-or-refresh)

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

### Swap in saved artwork

In **Icon Selection → Browse Icons**, choose the alternate artwork. Open **Edit Details** on the **Selected Icon** card, enter a **Short code** such as `complete`, and select **Save to Saved Icons**. The artwork stays in the group’s library even if you discard the icon edit.

Short codes are unique across the group. Saved Icons keeps the capitalization you enter. Lookup ignores case and surrounding spaces, so `complete` and ` Complete ` refer to the same code. To add a code to artwork you’ve already saved, choose **Edit** on its card in **Saved Icons**. Select **Protect for icon actions** to prevent deletion or a short-code change until you clear the protection and save.

Use the short code in **On Icon Click** to swap the artwork.
```js
icon.setArtwork({ shortCode: 'complete' });
```
You can also use `icon.setArtwork({ iconId: 'your-saved-icon-id' })` with the exact artwork ID. For an icon already on the calendar, inspect its `data-icon-id` or read `icon.iconId` in its handler. Supply exactly one selector for artwork that already exists in Saved Icons.

If the code or its artwork is missing, `setArtwork()` leaves the current artwork in place and throws `UNKNOWN_ICON`. An uncaught error suspends the click handler. Check the code in **Saved Icons**, then reapply the action in **Advanced**. The [click menu example](#build-a-click-menu) shows how to catch a lookup error and continue.

### Show a linked image for this event

Use `icon.setArtworkUrl(url, options?)` for artwork chosen from event data or a lookup. Pass a direct HTTPS image URL and optionally set `fit` to `'fit'` or `'fill'` and `mask` to `'none'`, `'rounded'`, or `'circle'`. The defaults are `{ fit: 'fit', mask: 'none' }`. These URLs are used for display at runtime. They do not add entries to Saved Icons or change your saved icon settings.

```js
const avatars = seedcodeCalendar.get('resource-avatar-urls');
const avatarUrl = avatars?.[event.resourceID?.[0]];
if (avatarUrl) {
    icon.setArtworkUrl(avatarUrl, { fit: 'fill', mask: 'circle' });
}
```

Cache the URL lookup in a DayBack app action that can read your data source, then call `iconActions.rerender()` when the lookup finishes. Start with known, trusted image URLs that work in a viewer’s browser. A browser image request cannot attach an authorization header from your Salesforce connection. Keep credentials and secrets out of artwork URLs.

Malformed or unsupported URLs throw `INVALID_ARTWORK_URL`. Once a valid URL is applied, a network or image load failure shows a fallback icon and leaves the handler enabled.

### Keep the result after a redraw or refresh

When the icon should reflect a lasting change, configure an icon in **Configure Icons** that checks the event’s final state. For example, show a reminder when the appointment’s status is **Ready**. When the appointment is saved as **Confirmed**, the reminder stops matching. If you want a checkmark in its place, add an icon that matches **Confirmed** and uses that artwork and color. When someone refreshes, DayBack reads the saved status and makes the same decision again. A click that only calls `hide()`, `setArtwork()`, or `setColors()` gives immediate feedback for the current display.

If your workflow already saves the final status, you can let DayBack pick the matching icon as soon as the calendar redraws. If the save leaves the old icon on screen, you can explicitly request a repaint once DayBack’s loaded events contain the updated value. In your existing DayBack action, run this after the update has completed.
```js
const api = seedcodeCalendar.get('dbkext-event-icon-rules')?.iconActions;
api?.rerender();
```
`api.rerender()` checks the saved icon conditions for loaded events and repaints the calendar and Unscheduled sidebar. DayBack also exposes a scheduled-calendar repaint through `fullCalendar('rerenderEvents')`. If the change was saved in another system and DayBack still holds the old value, refresh the event data from its source first. A repaint uses the values DayBack already has.

## Choose artwork or skip an icon before it renders

Use **Advanced → Before Icon Render** when an icon’s condition already matches the event and you need a final display decision. The code runs once per matching icon assignment per event on every icon redraw. Copies of the same event use the same result. Read the loaded event through `event` or its `editEvent` alias. This trigger runs synchronously, before any icon element is available. Use `icon.setArtwork()` and `icon.setColors()` to change the proposed display. Background and border colors appear wherever the placement supports them.

**In this topic**

- [Choose artwork and color based on status](#choose-artwork-and-color-based-on-status)
- [Show up to three resource avatars from one icon setup](#show-up-to-three-resource-avatars-with-one-rule)
- [Show an internal icon to selected staff](#show-an-internal-icon-to-selected-staff)

### Choose artwork and color based on status

To change how an icon looks for certain events, open the icon’s **Advanced → Before Icon Render** tab in **Configure Icons** and paste the example into **JavaScript**. DayBack runs it after the icon’s condition matches an event and before drawing the icon. This example uses the event’s status to decide when to show a green alternate icon.

Save alternate artwork with the short code `ready-appointment`. Set **Prevent default action** to **No**. Events without the Ready status keep their usual appearance.

```js
if (Array.isArray(event.status) && event.status.includes('Ready')) {
    icon.setArtwork({ shortCode: 'ready-appointment' });
    icon.setColors({ iconColor: '#15803d' });
}
```

<a name="show-up-to-three-resource-avatars-with-one-rule"></a>

### Show up to three resource avatars from one icon setup

Choose a corner badge placement for an icon that appears on events with assigned resources. In **Before Icon Render**, use `icon.setArtworkUrls(artwork)` to supply one or more image options. Icon Creator uses the first three entries in order, subject to the placement’s available slots. Across views, badges still share space with any other matching icons.

```js
const avatars = seedcodeCalendar.get('resource-avatar-urls');
const artwork = (event.resourceID || []).flatMap(resourceId => {
    const url = avatars?.[resourceId];
    if (!url) return [];
    return [{
        url,
        fit: 'fill',
        mask: 'circle',
        metadata: { resourceId, myParameter: 'resource-avatar' },
    }];
});

if (artwork.length) {
    icon.setArtworkUrls(artwork);
}
```

This example leaves the icon’s usual artwork in place when there is no cached avatar. To hide it instead, set **Prevent default action** to **Yes** and call `action.callbacks.confirm()` when you have artwork or `action.callbacks.cancel()` when you do not. Load the resource lookup outside **Before Icon Render** so this handler can use the already available URLs synchronously.

In **On Icon Hover** or **On Icon Click**, read `icon.metadata` to identify the resource associated with that particular badge. For example, if a companion action has cached a lookup of resource IDs to display names, use the ID from the hovered or clicked badge to show its name.

```js
const resourceId = icon.metadata?.resourceId;
if (!resourceId) return;

const names = seedcodeCalendar.get('resource-names-by-id');
const name = document.createElement('strong');
name.textContent = names?.[resourceId] || resourceId;
const tip = dbk.tooltip(name.outerHTML, {
    event,
    targetElement: element,
    hideOnClick: false,
});
onCleanup(() => { tip?.hide(true); });
```

Use any property names in `metadata`. Values can be strings, finite numbers, booleans, null, arrays, or nested objects. Each handler gets a snapshot of that badge’s metadata. Icons without metadata return `undefined`. DayBack keeps the metadata with the current render and leaves it out of Saved Icons and icon settings.

### Show an internal icon to selected staff

In **Before Icon Render**, set **Prevent default action** to **Yes**. Use `action.callbacks.confirm()` to draw the icon or `action.callbacks.cancel()` to skip it. The first decision wins. If the code fails or finishes without a decision, the icon stays hidden and an administrator gets a notice. When **Prevent default action** is set to **No**, the icon appears automatically and the callbacks have no effect. If the code fails in that mode, the saved appearance is used.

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

## Show and style a spinner

Open your icon’s **Advanced → On Icon Click** tab to try these examples.

**In this topic**

- [Show a spinner while a click action is busy](#show-a-spinner-while-a-click-action-is-busy)
- [Style the spinner or spin your own artwork](#style-the-spinner-or-spin-your-own-artwork)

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

Try switching calendar views during the wait. A redraw restores the saved artwork even if work is still pending. `icon.isCurrent()` checks that the old handle can still update the icon before the callback changes it or shows its message. If a result needs to appear after redraw, [use a saved condition](#keep-the-result-after-a-redraw-or-refresh).

### Style the spinner or spin your own artwork

To change the built-in spinner’s color, set `iconColor` before you start it. This works even when the icon normally uses full-color artwork.
```js
icon.setColors({ iconColor: '#2563eb' });
icon.setSpinning(true);
```
To use your own spinner, save recolorable artwork with the short code `checking-spinner`. Paste this example into **On Icon Click**. It swaps in the saved artwork, colors it blue, and spins it for one second. It restores the icon’s appearance when the timer finishes or the handler is cleaned up. The returned Promise keeps repeat clicks from starting a second timer.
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

## Use the Icon Actions API from another action

For a tooltip or quick action tied to one icon, start with its **Advanced** editor. Use the Icon Actions API from an existing DayBack app action when a workflow needs to look up icons, temporarily take over a handler, turn sidebar icons on or off for the current page, or change whether hovered events come to the front. Run these snippets after Icon Creator has initialized, for example from **After Events Rendered**. The examples in this section share the `api` variable from the first snippet.

**In this topic**

- [Find an icon and register a click handler](#find-a-rule-and-register-a-click-handler)
- [Remove a temporary override or recover a handler](#remove-a-temporary-override-or-recover-a-handler)
- [Control hover stacking and sidebar visibility](#control-hover-stacking-and-sidebar-visibility)

<a name="find-a-rule-and-register-a-click-handler"></a>

### Find an icon and register a click handler

Copy the **Icon Action ID** from the icon’s **Advanced → Icon Details** tab. Use that ID in your app action. The display name can be shared by multiple icons. If you edit the Icon Action ID later, update any code or selectors that use it. The same screen’s **Technical Details** section contains the **Permanent Icon ID**, which you can pass as `ruleId` instead.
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
The function you register receives an object with `event`, `editEvent`, `icon`, `element`, and `onCleanup`. In this example, the function runs the next time someone clicks this icon. The icon must be visible here and switched **On** in the Icon List. If an app action has paused the icon’s click and hover handlers with `rule.disable()`, they stay paused on this page until `rule.enable()` is called or DayBack is reloaded.

DayBack chooses one handler for each interaction. For a click, it uses the most recently added external click handler for that icon. When no external click handlers are registered, DayBack uses the icon’s enabled click code from the wizard. Hover works the same way.

An app action such as **After Events Rendered** can run every time the calendar redraws. Give its registration a consistent `registrationKey`, like `confirmation-click` above, so each run reuses the same registration for that icon and interaction. A new function under that key replaces the old one without changing which registration takes priority. With no key, every redraw would add another registration, and removing the newest one could bring back a leftover copy of the same handler.

### Remove a temporary override or recover a handler

A temporary workflow can register another handler for the same icon and trigger. Keep the returned registration so you can remove that specific override when the workflow ends.
```
const temporary = api.register({
    iconActionId: rule.iconActionId,
    handlerType: 'click',
    action: ({ icon }) => { icon.hide(); },
});

// Run this when the workflow ends.
temporary.unregister();
```
Unregistering the selected handler makes the previous external handler eligible again. When the last external handler is removed, the enabled wizard handler becomes the baseline again. Use `rule.clearHandlers()` to clear all external registrations for an icon, or pass `{ handlerType: 'click' }` or `{ handlerType: 'hover' }` to clear one trigger. Use `rule.disable()` to clear both external stacks and pause both wizard handlers for the session, while keeping the icons and saved code. `rule.enable()` allows actions again. Cleared external registrations need to be registered again.

If a handler throws or its returned Promise rejects, DayBack reports the error and suspends that icon’s trigger. Earlier handlers stay inactive for that trigger. After fixing the issue, use `rule.retry({ handlerType: 'click' })` or `rule.retry({ handlerType: 'hover' })` to allow the next interaction. Reloading clears session overrides and suspensions. Your app actions can then register their handlers again.

### Control hover stacking and sidebar visibility

Select the **Advanced Settings** gear in the Icon List footer or on the setup screen. All four switches are on by default. Hover stacking and outlines work even before you add your first icon.

| Setting | What it does |
| --- | --- |
| **Show icons in Unscheduled Events** | Shows matching icons beside events in the Unscheduled sidebar. |
| **Bring hovered events to the front** | Shows hovered events above overlapping events and enables the two settings below. |
| **Include events without corner badges** | Includes all hovered events. Turn it off to bring only events with corner badges to the front. |
| **Outline events brought to the front** | Draws a ring around each event brought to the front and its corner badges. |

Choose **Apply & Return to Icon List** or **Apply & Return to Setup** to save the settings for the group and apply them in your calendar. Other open calendars pick up the settings when reloaded. **Cancel** discards edits made on this screen.

Both dependent switches are disabled while **Bring hovered events to the front** is off. They retain their choices for the next time foregrounding is enabled. An icon action can temporarily override the outline, stacking, or sidebar visibility for the current page.
```js
const previousHover = api.getHoverAppearance();
api.setHoverAppearance({ focusRing: false });    // Hide every ring while keeping current stacking.
api.setHoverAppearance({ bringToFront: false }); // Turn off foregrounding and outlines.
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

# 📚 Icon Actions API reference

[Icon Creator developer guide](README.md)

## API reference

Use this section when you need to check what a call accepts or what you can read inside a handler. The Icon Actions API is version `1`. Its controls apply to the current page, and the example handlers treat loaded event data as read-only.

- [Handler inputs and cleanup](#handler-inputs-and-cleanup)
- [Icon handle](#icon-handle)
- [Page and icon controls](#page-and-rule-controls)
- [Errors and rendered selectors](#errors-and-rendered-selectors)

### Handler inputs and cleanup

The wizard supplies the click and hover inputs directly. An external click or hover handler receives them as properties of its context object. [Before Icon Render](recipes.md#choose-artwork-or-skip-an-icon-before-it-renders) uses its own display controls and is configured in the wizard.

| Input | What you receive |
| --- | --- |
| `event` | The loaded DayBack event evaluated against the icon’s conditions. Read fields such as `event.title` and `event.status` from it. |
| `editEvent` | An alias for the same loaded event. Treat both names as read-only. |
| `icon` | A handle for this event’s rendered icon. |
| `element` | The actual icon HTML element that received the interaction. Use it to anchor tooltips, including corner badges that can sit outside the event pill. |
| `onCleanup(callback)` | Registers a synchronous cleanup function. Returns a no-argument function that removes the registration without running the callback. |

Return nothing for synchronous work, or return a Promise that resolves without a value. While a click Promise is pending, repeat clicks on that logical icon are ignored across copies and redraws. Hover blocks repeat entries on the same element while its Promise is pending. Give long-running work a timeout and use cleanup to cancel requests or timers you own.

Cleanup runs when a target is removed, an explicit rebuild replaces it, its handler is disposed, or its icon is switched off or deleted. Pointer leave and normal Promise settlement leave cleanup registered. A failure from a disposed invocation can be reported without suspending its replacement.

### Icon handle

| Read-only member | What it tells you |
| --- | --- |
| `ruleId`, `iconActionId`, `iconId` | Permanent icon identity, readable action identity, and current artwork ID. |
| `eventKey`, `logicalId` | Session identities for the event occurrence and the emitted icon. Use them to correlate visible copies during the current session. |
| `placements` | The saved `regular` and `horizon` choices, also available as `rule.placements`. |
| `placement` | The activated element’s `displayType` and resolved `position`. |
| `geometry` | Snapshot of the saved assignment’s `profiles`, keyed by `regular-inline`, `regular-badge`, `regular-top-right-row`, `horizon-after-time`, and `horizon-nub`. Each has numeric pixel adjustments `iconSize`, `offsetX`, `offsetY`, and `containerSize`. |
| `match` | `{ kind, values, fallback }`. `kind` is `'conditional'` or `'mapping'`. `values` lists strings associated with the selected mapping icon and is empty for a single condition or fallback. `fallback` identifies an **All other values** result. |
| `metadata` | Snapshot of the optional object passed for this badge in `setArtworkUrls()`. Returns `undefined` when absent. |
| `appearance` | Snapshot of `{ icon, background, border, visible, spinning, spinMode }`. `spinMode` is `'built-in'`, `'artwork'`, or `null` when stopped. |

Regular placement is `{ kind: 'inline' }` (before the title), `{ kind: 'chip' }` (top-right row), or `{ kind: 'badge', position }` with `position` set to `'top-left'`, `'top-right'`, `'bottom-left'`, or `'bottom-right'`. Horizon placement is `'after-time'`, `'nub'` (duration bar), or `'hidden'`. A regular target has `displayType: 'regular'` and its regular placement object as `position`. A Horizon target has `displayType: 'horizon'` and `'after-time'` or `'nub'` as its position. Hidden Horizon icons have no target. Use the saved icon settings or the supported CSS properties to change layout.

| Method | Arguments and behavior |
| --- | --- |
| `icon.isCurrent()` | Returns whether the handle can still change the rendered icon. |
| `icon.setArtwork(selector)` | Takes exactly one of `{ shortCode }` or `{ iconId }`, with a string identifying saved artwork. |
| `icon.setArtworkUrl(url, options?)` | Uses a direct HTTPS image URL for the current display. Optionally takes `{ fit, mask }`. |
| `icon.setColors(colors)` | Takes at least one of `iconColor`, `backgroundColor`, and `borderColor`. Omitted colors keep their values. Updates one icon for one event, including its visible copies. |
| `icon.setSpinning(spinning, options?)` | Takes `true` to start spinning or `false` to stop. The optional `{ mode: 'built-in' }` is the default. Pass `{ mode: 'artwork' }` to rotate the current artwork. Both apply to the same event’s copies until redraw or reset. |
| `icon.hide()` | Hides the rendered copies. |
| `icon.show()` | Shows those copies again. The icon must already have been rendered by a matching condition and fit the placement’s capacity. |
| `icon.reset()` | Restores the saved artwork, colors, and visibility and clears the spinner for these copies. |

The appearance methods return `{ applied: true }` or `{ applied: false, reason: 'stale-icon' }`. See [the color options](recipes.md#what-you-can-pass-to-setcolors) for the values `setColors()` accepts. CSS custom properties support CSS values such as `currentColor` and `transparent`.

In **Before Icon Render**, `icon.setArtworkUrls([{ url, fit, mask, metadata }, ...])` uses up to three linked images for a matching icon. This method is available only during that trigger. The visible icon’s `setArtworkUrl()` changes a single icon.

<a name="page-and-rule-controls"></a>

### Page and icon controls

An icon selector is either `{ iconActionId: 'appointment-confirmation' }` or `{ ruleId: 'your-permanent-rule-id' }`. Pass one nonempty ID and match its spelling exactly. A handler type is either `'click'` or `'hover'`.

| API member | Arguments and result |
| --- | --- |
| `api.version` | Read-only number, currently `1`. |
| `api.listRules()` | Returns an array of icon controls in Icon List order, including icons switched off. |
| `api.getRule(selector)` | Returns one icon control, or `null` if the ID has no match. |
| `api.register(options)` | Takes one icon selector plus `handlerType`, an `action(context)` function, and an optional nonempty `registrationKey` string. Returns a registration. |
| `api.rerender()` | Rebuilds icons for loaded events and clears handler suspensions. Returns nothing. This runs cleanup and makes old handles stale. External registrations and pending click locks survive. No provider fetch or event save is requested. |
| `api.getHoverAppearance()` | Returns the boolean `focusRing` and `bringToFront` preferences. `focusRing` can remain true while foregrounding is off. |
| `api.setHoverAppearance(options)` | Takes one or both boolean preferences and returns the updated snapshot. A ring appears only on events brought to the front when `focusRing` is true. |
| `api.getUnscheduledIconsEnabled()` | Returns the current sidebar visibility as a boolean. |
| `api.setUnscheduledIconsEnabled(enabled)` | Takes a boolean and returns the resulting boolean. |

Each icon control exposes read-only `name`, `ruleId`, `iconActionId`, `enabled`, `visibleRuleEnabled`, `placements`, and `handlers`. Use `visibleRuleEnabled` to check the saved On/Off switch and `enabled` to check whether session actions are allowed. Each read of `handlers` gives a snapshot with a `click` and a `hover` entry. Each entry has `source` (`'external'`, `'inline'`, or `'none'`), `registrationId` (string or `null`), `externalCount` (number), and `suspended` (boolean). Check those flags alongside `source` when diagnosing a handler that appears eligible.

The control methods return that icon control. They are `enable()`, `disable()`, `clearHandlers()`, `clearHandlers({ handlerType })`, and `retry({ handlerType })`. Retry clears suspension for one trigger. The next interaction runs the handler when the icon is enabled and there’s no unresolved Promise for that target.

A registration exposes read-only `id`, `rule`, `handlerType`, and `registrationKey` (string or `null`). Its `unregister()` method returns `true` if it removed the registration and `false` if it was already gone.

### Errors and rendered selectors

Invalid API requests can throw an `IconRuleActionError` with a `code` you can check from JavaScript. A stale handle reports its return value instead.

| Code | Meaning |
| --- | --- |
| `INVALID_ARGUMENT` | An option or selector has an invalid shape or value. |
| `INVALID_ARTWORK_URL` | The supplied artwork URL is malformed or unsupported. |
| `UNKNOWN_RULE` | The requested icon is missing or has been removed. |
| `INVALID_TRIGGER` | Use `'click'` or `'hover'`. |
| `UNKNOWN_ICON` | The saved artwork could not be resolved. |
| `AMBIGUOUS_ICON` | More than one saved icon matched the artwork selector. |
| `UNAVAILABLE` | Icon configuration or repaint is unavailable. |
| `UNSUPPORTED_CHANNEL` | A visible placement cannot apply the requested background or border. |
| `INVALID_COLOR` | A supplied color is outside the supported formats or ranges. |

Use [Advanced → Custom CSS](artwork-and-styling.md#style-icons-with-css) for styling saved with the icon. **Browse Starter CSS** generates selectors for the configured icon or every use of its artwork. In DayBack’s global stylesheet, you can also target the readable Icon Action ID with `#calendar .dbkext-event-icon-rules-icon[data-icon-action-id="appointment-confirmation"]`. This readable ID selector is for the global stylesheet. Update it if you change the ID in Advanced. If you build a selector from a JavaScript value, escape it with `CSS.escape()`. Use `element` inside a handler when you already have the target.

| Rendered attribute | What it identifies |
| --- | --- |
| `data-assignment-id` | The artwork assignment, including the selected mapping row where applicable. |
| `data-icon-id` | The current saved artwork. |
| `data-rule-id`, `data-icon-action-id` | The configured icon’s permanent ID and readable action ID. |
| `data-icon-display` | `regular` or `horizon`. |
| `data-icon-position` | `inline-before-title`, `top-right-row`, `badge-top-left`, `badge-top-right`, `badge-bottom-left`, `badge-bottom-right`, `horizon-after-time`, or `horizon-nub`. |
| `data-icon-event-id`, `data-icon-logical-id`, `data-icon-instance-id` | Session or render identities for inspecting an occurrence, its icon copies, and an individual element. Use the generated classes for durable styling. |

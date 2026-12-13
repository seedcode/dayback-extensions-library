# 🧭 Icon Creator developer guide

Use **Configure Icons** to choose when an icon appears, which artwork it uses, and how it looks. You can set its placement, size, and colors for light and dark themes right in the wizard. For example, you can put a green checkmark next to every appointment with the Ready status.

Reach for this guide when you want that checkmark to look different in a particular view or respond to someone using it. A little CSS can give it a different color in the Unscheduled sidebar, enlarge it on mobile, or change the ring that appears when you hover over its event. A little JavaScript can show the appointment title on hover or open a menu on click. Start with a rule you already use and try the example closest to what you want to add.

## Start here

- [Show a tooltip](recipes.md#show-a-message-on-hover)
- [Change an icon’s color and size](artwork-and-styling.md#change-one-icons-color-and-size)
- [Build a click menu](recipes.md#build-a-click-menu)
- [Choose artwork and color based on status](recipes.md#choose-artwork-and-color-based-on-status)

## All topics

### 🛠️ [Icon action recipes](recipes.md)

- <a name="add-a-tooltip-or-quick-action"></a>[Add a tooltip or quick action](recipes.md#add-a-tooltip-or-quick-action)
  - <a name="show-a-message-on-hover"></a>[Show a message on hover](recipes.md#show-a-message-on-hover)
  - <a name="show-event-details-in-a-styled-tooltip"></a>[Show event details in a styled tooltip](recipes.md#show-event-details-in-a-styled-tooltip)
  - <a name="show-details-on-desktop-hover-and-mobile-tap"></a>[Show details on desktop hover and mobile tap](recipes.md#show-details-on-desktop-hover-and-mobile-tap)
  - <a name="give-immediate-click-feedback"></a>[Give immediate click feedback](recipes.md#give-immediate-click-feedback)
- <a name="build-a-click-menu"></a>[Build a click menu](recipes.md#build-a-click-menu)
- <a name="enable-or-pause-an-icon-action"></a>[Enable or pause an icon action](recipes.md#enable-or-pause-an-icon-action)
- <a name="change-an-icon-during-an-interaction"></a>[Change an icon during an interaction](recipes.md#change-an-icon-during-an-interaction)
  - <a name="check-event-data-and-choose-colors-for-both-themes"></a>[Check event data and choose colors for both themes](recipes.md#check-event-data-and-choose-colors-for-both-themes)
  - <a name="what-you-can-pass-to-setcolors"></a>[What you can pass to setColors()](recipes.md#what-you-can-pass-to-setcolors)
  - <a name="swap-in-saved-artwork"></a>[Swap in saved artwork](recipes.md#swap-in-saved-artwork)
  - <a name="show-a-linked-image-for-this-event"></a>[Show a linked image for this event](recipes.md#show-a-linked-image-for-this-event)
  - <a name="keep-the-result-after-a-redraw-or-refresh"></a>[Keep the result after a redraw or refresh](recipes.md#keep-the-result-after-a-redraw-or-refresh)
- <a name="choose-artwork-or-skip-an-icon-before-it-renders"></a>[Choose artwork or skip an icon before it renders](recipes.md#choose-artwork-or-skip-an-icon-before-it-renders)
  - <a name="choose-artwork-and-color-based-on-status"></a>[Choose artwork and color based on status](recipes.md#choose-artwork-and-color-based-on-status)
  - <a name="show-up-to-three-resource-avatars-with-one-rule"></a>[Show up to three resource avatars with one rule](recipes.md#show-up-to-three-resource-avatars-with-one-rule)
  - <a name="show-an-internal-icon-to-selected-staff"></a>[Show an internal icon to selected staff](recipes.md#show-an-internal-icon-to-selected-staff)
- <a name="show-and-style-a-spinner"></a>[Show and style a spinner](recipes.md#show-and-style-a-spinner)
  - <a name="show-a-spinner-while-a-click-action-is-busy"></a>[Show a spinner while a click action is busy](recipes.md#show-a-spinner-while-a-click-action-is-busy)
  - <a name="style-the-spinner-or-spin-your-own-artwork"></a>[Style the spinner or spin your own artwork](recipes.md#style-the-spinner-or-spin-your-own-artwork)
- <a name="use-the-icon-actions-api-from-another-action"></a>[Use the Icon Actions API from another action](recipes.md#use-the-icon-actions-api-from-another-action)
  - <a name="find-a-rule-and-register-a-click-handler"></a>[Find a rule and register a click handler](recipes.md#find-a-rule-and-register-a-click-handler)
  - <a name="remove-a-temporary-override-or-recover-a-handler"></a>[Remove a temporary override or recover a handler](recipes.md#remove-a-temporary-override-or-recover-a-handler)
  - <a name="control-hover-stacking-and-sidebar-visibility"></a>[Control hover stacking and sidebar visibility](recipes.md#control-hover-stacking-and-sidebar-visibility)

### 🎨 [Artwork and styling](artwork-and-styling.md)

- <a name="style-icons-with-css"></a>[Style icons with CSS](artwork-and-styling.md#style-icons-with-css)
  - <a name="find-the-right-selector"></a>[Find the right selector](artwork-and-styling.md#find-the-right-selector)
  - <a name="change-one-icons-color-and-size"></a>[Change one icon’s color and size](artwork-and-styling.md#change-one-icons-color-and-size)
  - <a name="give-unscheduled-icons-their-own-colors"></a>[Give Unscheduled icons their own colors](artwork-and-styling.md#give-unscheduled-icons-their-own-colors)
  - <a name="style-the-ring-on-a-hovered-event"></a>[Style the ring on a hovered event](artwork-and-styling.md#style-the-ring-on-a-hovered-event)
- <a name="use-artwork-from-a-url"></a>[Use artwork from a URL](artwork-and-styling.md#use-artwork-from-a-url)

### 📚 [Icon Actions API reference](api-reference.md)

- <a name="api-reference"></a>[API reference](api-reference.md#api-reference)
  - <a name="handler-inputs-and-cleanup"></a>[Handler inputs and cleanup](api-reference.md#handler-inputs-and-cleanup)
  - <a name="icon-handle"></a>[Icon handle](api-reference.md#icon-handle)
  - <a name="page-and-rule-controls"></a>[Page and rule controls](api-reference.md#page-and-rule-controls)
  - <a name="errors-and-rendered-selectors"></a>[Errors and rendered selectors](api-reference.md#errors-and-rendered-selectors)

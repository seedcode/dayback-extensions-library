# 🧭 Icon Creator developer guide

Use **Configure Icons** to choose when an icon appears, which artwork it uses, and how it looks. You can set its placement, size, and colors for light and dark themes right in the wizard. For example, you can put a green checkmark next to every appointment with the Ready status.

Reach for this guide when you want that checkmark to look different in a particular view or respond to someone using it. A little CSS can give it a different color in the Unscheduled sidebar, enlarge it on mobile, or change the ring that appears when you hover over its event. A little JavaScript can show the appointment title on hover or open a menu on click. Start with a rule you already use and try the example closest to what you want to add.

## Start here

- [Show a tooltip](recipes.md#add-a-tooltip-or-quick-action)
- [Change an icon’s color and size](artwork-and-styling.md#change-one-icons-color-and-size)
- [Build a click menu](recipes.md#build-a-click-menu)
- [Choose artwork and color based on status](recipes.md#choose-artwork-and-color-based-on-status)

## All topics

### 🛠️ [Icon action recipes](recipes.md)

- <a name="show-a-message-on-hover"></a><a name="show-event-details-in-a-styled-tooltip"></a><a name="show-details-on-desktop-hover-and-mobile-tap"></a><a name="give-immediate-click-feedback"></a><a name="add-a-tooltip-or-quick-action"></a>[Add a tooltip or quick action](recipes.md#add-a-tooltip-or-quick-action)
- <a name="build-a-click-menu"></a>[Build a click menu](recipes.md#build-a-click-menu)
- <a name="enable-or-pause-an-icon-action"></a>[Enable or pause an icon action](recipes.md#enable-or-pause-an-icon-action)
- <a name="check-event-data-and-choose-colors-for-both-themes"></a><a name="what-you-can-pass-to-setcolors"></a><a name="swap-in-saved-artwork"></a><a name="show-a-linked-image-for-this-event"></a><a name="keep-the-result-after-a-redraw-or-refresh"></a><a name="change-an-icon-during-an-interaction"></a>[Change an icon during an interaction](recipes.md#change-an-icon-during-an-interaction)
- <a name="choose-artwork-and-color-based-on-status"></a><a name="show-up-to-three-resource-avatars-with-one-rule"></a><a name="show-an-internal-icon-to-selected-staff"></a><a name="choose-artwork-or-skip-an-icon-before-it-renders"></a>[Choose artwork or skip an icon before it renders](recipes.md#choose-artwork-or-skip-an-icon-before-it-renders)
- <a name="show-a-spinner-while-a-click-action-is-busy"></a><a name="style-the-spinner-or-spin-your-own-artwork"></a><a name="show-and-style-a-spinner"></a>[Show and style a spinner](recipes.md#show-and-style-a-spinner)
- <a name="find-a-rule-and-register-a-click-handler"></a><a name="remove-a-temporary-override-or-recover-a-handler"></a><a name="control-hover-stacking-and-sidebar-visibility"></a><a name="use-the-icon-actions-api-from-another-action"></a>[Use the Icon Actions API from another action](recipes.md#use-the-icon-actions-api-from-another-action)

### 🎨 [Artwork and styling](artwork-and-styling.md)

- <a name="find-the-right-selector"></a><a name="change-one-icons-color-and-size"></a><a name="give-unscheduled-icons-their-own-colors"></a><a name="style-the-ring-on-a-hovered-event"></a><a name="style-icons-with-css"></a>[Style icons with CSS](artwork-and-styling.md#style-icons-with-css)
- <a name="use-artwork-from-a-url"></a>[Use artwork from a URL](artwork-and-styling.md#use-artwork-from-a-url)

### 📚 [Icon Actions API reference](api-reference.md)

- <a name="handler-inputs-and-cleanup"></a><a name="icon-handle"></a><a name="page-and-rule-controls"></a><a name="errors-and-rendered-selectors"></a><a name="api-reference"></a>[API reference](api-reference.md#api-reference)

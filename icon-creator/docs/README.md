# 🧭 Icon Creator developer guide

DayBack’s **Icon Creator** lets you display icons on calendar events to communicate information relevant to your workflow. Using a step-by-step wizard, you can choose from an extensive library of icons or upload your own artwork, customize placement, size, and colors for both light and dark themes, and define the conditions under which each icon appears.

While the general user guide covers configuring icons through the wizard, this companion guide is written for developers who want to take customization a step further. With a little CSS and JavaScript, you can control virtually every aspect of an icon’s appearance, behavior, and interactivity.

Perhaps you want an icon to appear in a different color in the Unscheduled sidebar, increase its size on mobile devices, or change its appearance when someone hovers over a calendar event. You can even make icons interactive by revealing appointment details on hover or opening a custom menu on click.

The examples throughout this guide are designed to help you build on what you already have. Start with an icon you already use, find the example closest to what you want to accomplish, and adapt it to suit your workflow.

<a name="start-here"></a>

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

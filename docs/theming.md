---
title: Theming
description: Built-in themes, every CSS token, the parts and state attributes you can style, and examples.
section: Guides
order: 17
---

# Theming

Trellis styles its chrome with one stylesheet driven by CSS custom properties. Every built-in rule is wrapped in `:where()`, so it has zero specificity. Any selector you write overrides it without `!important`.

## Built-in themes

Pick a theme with the `theme` option or prop:

```tsx
<Workspace theme="dark" />
```

```ts
createWorkspace(el, { types, theme: "dark" });
```

| Theme                  | Description                                                 |
| ---------------------- | ----------------------------------------------------------- |
| `"system"` _(default)_ | `light`, or `dark` when the OS prefers a dark color scheme. |
| `"light"`              | Light gray workspace, white panels.                         |
| `"medium"`             | Mid-gray, in the style of classic creative apps.            |
| `"dark"`               | Near-black workspace with dark panels.                      |
| `"darker"`             | Deeper still, for dimly lit rooms and OLED screens.         |

The theme is exposed as `data-theme` on the workspace root and can change at any time (`ws.update({ theme })` or the React prop).

## Tokens

Override tokens with the `tokens` option or prop:

```tsx
<Workspace theme="dark" tokens={{ "--trellis-accent": "#f60", "--trellis-radius": "4px" }} />
```

You can also set them in plain CSS, scoped however you like:

```css
.trellis {
  --trellis-accent: #f60;
  --trellis-radius: 4px;
}
.trellis[data-theme="light"] {
  --trellis-panel: #fdfcf8;
}
```

Trellis sets `tokens` as inline styles on the root, so they win over stylesheet values. Each new `tokens` object (a changed prop, or `ws.update({ tokens })`) replaces the previous one. Tokens it leaves out are removed and fall back to the stylesheet. An empty-string value also removes that token:

```ts
ws.update({ tokens: { "--trellis-accent": "#f60", "--trellis-radius": "4px" } });
ws.update({ tokens: { "--trellis-accent": "#f60" } }); // --trellis-radius goes back to the theme's value
```

### Metrics

| Token                     | Default         | Controls                                                                                                                          |
| ------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `--trellis-gap`           | `6px`           | Space between panels and around the edge.                                                                                         |
| `--trellis-radius`        | `10px`          | Panel corner radius.                                                                                                              |
| `--trellis-tab-radius`    | `7px`           | Tab corner radius.                                                                                                                |
| `--trellis-tabbar-height` | `34px`          | Tab bar height.                                                                                                                   |
| `--trellis-tab-max-width` | `220px`         | Maximum width of a tab.                                                                                                           |
| `--trellis-tab-inset`     | `4px`           | Space around the tabs in a tab bar. Set it with the `tabs` option.                                                                |
| `--trellis-bar-reserve`   | `120px`         | Room a tab bar keeps for its tabs or title before [inline menu items](./menus.md#items-as-buttons-in-the-bar) move into the menu. |
| `--trellis-font`          | system UI stack | Font of all chrome.                                                                                                               |
| `--trellis-font-size`     | `12.5px`        | Font size of all chrome.                                                                                                          |

> **Note** Trellis reads `--trellis-gap` and `--trellis-tabbar-height` in JavaScript to lay panels out. They're re-read when the theme or tokens change and when the workspace resizes. If you change them from your own stylesheet at runtime, prefer the `tokens` option so the layout updates immediately.

### Colors

| Token                       | Used for                                                                    |
| --------------------------- | --------------------------------------------------------------------------- |
| `--trellis-bg`              | The workspace background, visible in gaps.                                  |
| `--trellis-panel`           | Panel and content background.                                               |
| `--trellis-tabbar`          | Tab bar background.                                                         |
| `--trellis-tab-hover`       | Hovered tab and chrome button background.                                   |
| `--trellis-tab-active`      | Selected tab background.                                                    |
| `--trellis-text`            | Primary text.                                                               |
| `--trellis-text-muted`      | Unselected tabs, shortcuts, secondary text.                                 |
| `--trellis-border`          | Hairlines around panels, tabs and menus.                                    |
| `--trellis-accent`          | Focus indicator, dividers, the tab-drop outline, badges.                    |
| `--trellis-accent-contrast` | Text on the accent (badges).                                                |
| `--trellis-stage`           | Stage background.                                                           |
| `--trellis-slot`            | The slot a drag opens in the layout (`drop-slot`). Tab drops use it at 70%. |
| `--trellis-menu`            | Menu background.                                                            |
| `--trellis-menu-hover`      | Hovered or keyboard-focused menu item.                                      |
| `--trellis-shadow-float`    | Shadow of floating panels.                                                  |
| `--trellis-shadow-lifted`   | Shadow of a panel being dragged.                                            |
| `--trellis-focus-ring`      | Keyboard focus ring (a `box-shadow` value).                                 |
| `--trellis-ease`            | Easing for CSS transitions in the chrome.                                   |

## Parts

Every element Trellis renders has a `data-trellis-part` attribute:

| Part                                              | Element                                                                                                                                                 |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `panel`                                           | A panel (tab bar + surfaces). Has `data-panel="<id>"`.                                                                                                  |
| `tabbar`                                          | The panel's tab bar. Has `data-panel="<id>"`. With `tabbar: "overlay"` it is moved out of the panel to float over the content, and gets `data-overlay`. |
| `tabs`                                            | The tab strip (`role="tablist"`).                                                                                                                       |
| `tab`                                             | One tab. Has `data-view="<id>"`.                                                                                                                        |
| `tab-icon`, `tab-title`, `tab-badge`, `tab-close` | Pieces of a tab. An empty `tab-icon` is hidden with `:empty`, so it takes no space for types without an icon.                                           |
| `accessories` / `accessory`                       | Tab-bar area for the selected view's accessory.                                                                                                         |
| `panel-menu`                                      | The panel's menu button.                                                                                                                                |
| `actions` / `action`                              | The selected view's [inline menu items](./menus.md#items-as-buttons-in-the-bar), left of the menu button. An action has `data-action="<id or label>"`.  |
| `panel-close`                                     | Closes a lone view whose overlaid bar hides its tab (`tabbar: "overlay"`). Hidden otherwise, or when the view isn't closable.                           |
| `surface`                                         | A view's frame. Has `data-view` and `data-type`, plus the type's `className`.                                                                           |
| `content`                                         | The view's content element. Your content mounts into it.                                                                                                |
| `divider`                                         | A resize handle between split children.                                                                                                                 |
| `marquee`, `marquee-target`                       | The rectangle being drawn with the gesture keys and <kbd>Shift</kbd>, and the target releasing it would frame.                                          |
| `resize`                                          | A floating panel's resize handle (`data-dir="n" \| "se" \| …`).                                                                                         |
| `backdrop`, `stage-empty`, `empty`, `chrome`      | Slots. See [Core API](./core-api.md#slots).                                                                                                             |
| `drop-slot`                                       | While dragging, the slot the layout opens where the view will land. `data-visible` while shown; `data-kind="tab"` for tab drops.                        |
| `drop-label`                                      | The drop slot's label ("Add as tab").                                                                                                                   |
| `source-slot`                                     | While dragging, where the view came from.                                                                                                               |
| `group`                                           | A nested group too small to show its panels, drawn as one tile. Has `data-group="<split id>"`. Its lines are `<i>` elements with `data-axis`.           |
| `frame-icon`                                      | The centred icon of a frame-only panel. Sized by `--trellis-frame-icon-size`.                                                                           |
| `view-error`, `view-error-retry`                  | The fallback a view shows when its content fails, and its **Try again** button. See [Handling errors](./errors.md).                                     |
| `view-missing`                                    | The placeholder for a view whose type isn't registered.                                                                                                 |
| `menu`                                            | A popup menu: the panel menu or one of its submenus. See [Menus](#menus).                                                                               |

### Menus

You can style Trellis's menus through classes as well as the `menu` part. Menus live inside the workspace root, so the `--trellis-*` tokens apply.

| Selector                                      | Element                                                                                                                                                                                                     |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `.trellis-menu`, `[data-trellis-part="menu"]` | The menu (`role="menu"`). Background `--trellis-menu`.                                                                                                                                                      |
| `.trellis-menu-item`                          | An item (`role="menuitem"`, or `"menuitemcheckbox"` with `aria-checked`). Hover and focus use `--trellis-menu-hover`. Disabled items have `aria-disabled="true"`, and `danger` items add `.trellis-danger`. |
| `.trellis-menu-shortcut`                      | An item's right-aligned shortcut.                                                                                                                                                                           |
| `.trellis-menu-separator`                     | A separator.                                                                                                                                                                                                |

```css
.trellis .trellis-menu {
  --trellis-menu: #1b1c20;
  --trellis-menu-hover: #5b8cff33;
  border-radius: 6px;
}
.trellis .trellis-menu-item {
  height: 32px;
}
.trellis .trellis-menu-shortcut {
  font-family: ui-monospace, monospace;
}
```

## State attributes

On the **root** (`.trellis`):

| Attribute                                          | When                                                                               |
| -------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `data-theme`                                       | Always: the active theme name.                                                     |
| `data-navigation`                                  | Always: `focus`, `free` or `false`.                                                |
| `data-dragging`                                    | A drag is in progress.                                                             |
| `data-drop`                                        | During a drag: `dock`, `tab`, `stage`, `float` or `none`.                          |
| `data-gesture-key`, `data-gesture`                 | The gesture keys are held (`pan`, `scale` or `rect`), or that drag is in progress. |
| `data-resizing`                                    | Resizing: `x`, `y` (dividers) or `float`.                                          |
| `data-framed`                                      | The camera is zoomed in on something.                                              |
| `data-busy`                                        | A drag or gesture is in progress; content is non-interactive.                      |
| `data-direction`                                   | `rtl` while the workspace is mirrored. See [Right to left](./right-to-left.md).    |
| `data-has-stage`, `data-stage-empty`, `data-empty` | Layout shape.                                                                      |

On **panels**:

| Attribute         | When                                                             |
| ----------------- | ---------------------------------------------------------------- |
| `data-focused`    | The panel has focus.                                             |
| `data-floating`   | The panel is floating.                                           |
| `data-lifted`     | The panel is being dragged.                                      |
| `data-framed`     | The camera is framing the panel.                                 |
| `data-single`     | The panel has one tab.                                           |
| `data-compact`    | The panel is too small for tab titles.                           |
| `data-frame-only` | The panel is smaller than 160 × 64, so only the icon shows.      |
| `data-tabbar`     | `hidden` or `overlay`, when the tab bar isn't above the content. |
| `data-region`     | `stage`, `side` or `floating`.                                   |
| `data-type`       | The selected view's type. Also on the panel's tab bar.           |

On **tabs**: `data-selected`, `data-focused`, `aria-selected`, `data-type` (the view's type) and `data-badge`. The badge attribute is `"dot"` when the badge is `true`, and `""` for a text or number badge.

A `true` badge renders as a dot that swaps with the close button on hover, like the usual "unsaved changes" indicator. Style it with `[data-badge="dot"]`:

```css
.trellis [data-trellis-part="tab"][data-badge="dot"] [data-trellis-part="tab-badge"] {
  background: #f5a524;
}
.trellis [data-trellis-part="tab"][data-type="terminal"] {
  font-family: ui-monospace, monospace;
}
```

On **surfaces**: `data-scaled` while content is scaled below its minimum size (`inert` when it ignores input), and `data-tabbar` = `hidden` \| `overlay`.

### Overlay tab bars

With `tabbar: "overlay"`, a lone view's content extends under its tab bar and draws its own title bar. The overlaid bar is a transparent drag strip. Its tabs are invisible, but accessories and the menu button stay visible. The content receives two custom properties to lay out around the bar:

| Property                       | Value                                                                   |
| ------------------------------ | ----------------------------------------------------------------------- |
| `--trellis-titlebar-height`    | The tab bar's height, so the content can draw a title bar of that size. |
| `--trellis-titlebar-inset-end` | Space the bar's accessories and menu button take at the end of the bar. |

Both are `0px` for views without an overlaid bar. In a tab group, the bar sits above the content as usual.

```css
.my-app-titlebar {
  height: var(--trellis-titlebar-height);
  padding-inline-end: var(--trellis-titlebar-inset-end);
}
```

## Tab styles

The `tabs` option has two independent settings. The defaults give tabs that fit their titles, with 4px of space around them.

| Setting | Default | Effect                                                                                                    |
| ------- | ------- | --------------------------------------------------------------------------------------------------------- |
| `fill`  | `false` | Tabs grow to share the tab row's width. Nothing else about them changes, whether there's one tab or many. |
| `inset` | `4`     | Space in pixels between the tabs and the bar's top and sides. At `0` the tabs meet the bar's edges.       |

```tsx
<Workspace tabs={{ fill: true }} />
<Workspace tabs={{ inset: 0 }} />
<Workspace tabs={{ fill: true, inset: 0 }} />
```

```ts
createWorkspace(el, { types, tabs: { fill: true, inset: 0 } });
ws.update({ tabs: { fill: false } }); // back to tabs that fit their titles
```

Neither setting changes the rest of the bar. View accessories and the panel menu button keep their place and the bar's own background.

The menu button shows unless you pass `panelMenu: false` and the view type has no `menu` items. Otherwise the built-in items (Maximize, Float or Dock, Move to, Hide and Close) give it something to show. The close button sits at the tab's right edge.

The root reflects the settings as `data-tab-fill` and `data-tab-bleed` (when `inset` is `0`), and as the `--trellis-tab-inset` token, so your own CSS can follow them.

## Examples

### A flatter look

```css
.trellis {
  --trellis-gap: 1px;
  --trellis-radius: 0px;
  --trellis-tab-radius: 0px;
  --trellis-bg: #2b2c31;
}
```

### Accent per region

```css
.trellis [data-trellis-part="panel"][data-region="stage"] {
  --trellis-accent: #f5a524;
}
```

### Per-type styling

```tsx
<ViewType id="terminal" title="Terminal" className="is-terminal" />
```

```css
.trellis .is-terminal {
  --trellis-panel: #000;
  font-family: ui-monospace, monospace;
}
```

### Uppercase, spaced tabs

```css
.trellis [data-trellis-part="tab-title"] {
  text-transform: uppercase;
  letter-spacing: 0.06em;
  font-size: 11px;
}
```

### Hide close buttons until hover

```css
.trellis [data-trellis-part="tab"]:not(:hover) [data-trellis-part="tab-close"] {
  visibility: hidden;
}
```

## Using tokens in your content

View content lives inside the workspace root, so it can use the same tokens and follow theme changes:

```css
.my-panel {
  color: var(--trellis-text);
  background: var(--trellis-panel);
  border-bottom: 1px solid var(--trellis-border);
}
```

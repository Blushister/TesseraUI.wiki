# HTML Tags

TesseraUI supports a curated subset of HTML tags mapped to native Minecraft widgets.

---

## Layout containers

### `<col>` / `<div>`

Vertical flex container (children stacked top to bottom).

```html
<col class="panel">
  <label>Line 1</label>
  <label>Line 2</label>
</col>
```

### `<row>`

Horizontal flex container (children placed left to right).

```html
<row>
  <button onclick="save">Save</button>
  <button onclick="cancel">Cancel</button>
</row>
```

### `<grid cols="N">`

Grid layout with N equal-width columns.

```html
<grid cols="3">
  <col class="card">…</col>
  <col class="card">…</col>
  <col class="card">…</col>
</grid>
```

You can also drive column widths from CSS with `grid-template-columns`:

```css
.my-grid { grid-template-columns: 2fr 1fr; }
```

### Semantic containers

The following tags behave identically to `<col>` but carry semantic meaning:

`<section>`, `<article>`, `<main>`, `<nav>`, `<header>`, `<footer>`

---

## Text & rich content

### `<h1>` … `<h6>`

Headings with decreasing default font sizes (14 → 7 px). Font size and weight can be overridden in CSS.

```html
<h2>Inventory</h2>
```

### `<p>`

Paragraph — wraps text by default.

```html
<p>This is a longer description that wraps across multiple lines.</p>
```

### `<label>`

Single-line text. Does not wrap unless `white-space: normal` is set in CSS.

```html
<label class="hint">Press ESC to close</label>
```

### `<span>`

Inline wrapper, useful for applying a CSS class to a segment of text.

```html
<span class="highlight">important</span>
```

### `<strong>` / `<b>`

Bold text.

### `<em>` / `<i>`

Italic text (rendered in a dimmer colour since the vanilla Minecraft font has no italic style).

### `<a>`

Clickable text link. Wire a handler via `onclick`.

```html
<a onclick="openWebsite">Visit our Discord</a>
```

### `<badge>`

Pill-shaped label, useful for tags and status chips.

```html
<badge class="rarity-epic">Epic</badge>
```

### `<ul>` / `<ol>` / `<li>`

Unordered or ordered list.

```html
<ul>
  <li>First item</li>
  <li>Second item</li>
</ul>

<ol>
  <li>Step one</li>
  <li>Step two</li>
</ol>
```

### `<virtual-list>`

Scrollable list that renders only visible rows — use this for large datasets.

```html
<virtual-list id="myList" row-height="18"/>
```

Populate it from Java by passing a `TesseraVirtualList` to the template model, or build it programmatically (see [[Programmatic API]]).

### `<hr>`

A 1 px horizontal separator spanning the available width.

```html
<hr/>
```

---

## Inputs & interactive

### `<button>`

```html
<button onclick="save">Save</button>
```

| Attribute | Description |
|-----------|-------------|
| `onclick` | Handler name registered in Java |
| `data-i18n` | i18n key for button label |

### `<input>`

Single-line text field.

```html
<input id="username" placeholder="Enter name" maxlength="32"/>
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `id` | — | Required for state management |
| `placeholder` | — | Hint text |
| `value` | — | Initial value |
| `maxlength` | `64` | Maximum character count |
| `oninput` | — | Callback on every keystroke |
| `onsubmit` | — | Callback on Enter key |

### `<textarea>`

Multi-line text field.

```html
<textarea id="notes" placeholder="Write notes…" rows="4"/>
```

| Attribute | Default | Description |
|-----------|---------|-------------|
| `rows` | `4` | Visible rows (height) |
| `maxlength` | `4096` | Maximum character count |
| `oninput` | — | Callback on change |

### `<checkbox>`

Toggle checkbox.

```html
<checkbox id="enabled" checked="true" oninput="onToggle"/>
```

### `<slider>`

Continuous value slider.

```html
<slider id="volume" min="0" max="100" value="80" oninput="onVolume"/>
```

### `<select>`

Dropdown selector.

```html
<select oninput="onDifficulty">
  <option value="easy">Easy</option>
  <option value="normal">Normal</option>
  <option value="hard">Hard</option>
</select>
```

---

## Tabs

```html
<tabs>
  <tab label="General">
    <col>
      <label>General settings here</label>
    </col>
  </tab>
  <tab label="Advanced">
    <col>
      <label>Advanced settings here</label>
    </col>
  </tab>
</tabs>
```

---

## Tables

Full table support with `<table>`, `<thead>`, `<tbody>`, `<tfoot>`, `<tr>`, `<td>`, `<th>`.

```html
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Health</td>
      <td>{{ player.health }}</td>
    </tr>
  </tbody>
</table>
```

`<th>` cells are bold and center-aligned by default (overridable via CSS).

---

## Media & data

### `<img>`

```html
<img src="yourmod:textures/gui/banner.png" width="64" height="32"/>
```

### `<icon>`

Shorthand for icons stored in `assets/tesseraui/textures/gui/icons/<name>.png`.

```html
<icon src="settings" width="16" height="16"/>
```

### `<item-slot>`

Displays a single Minecraft item. See [[Item Slots]] for the full API.

```html
<item-slot size="24" item="minecraft:diamond"/>
```

---

## Directives (special attributes)

| Attribute | Description |
|-----------|-------------|
| `v-if="expr"` | Render element only if expression is truthy |
| `v-show="expr"` | Show/hide (keeps layout space) |
| `v-for="item in list"` | Repeat element for each item in a model list |
| `onclick="handler"` | Wire a Java `Runnable` handler |
| `oncontextmenu="handler"` | Wire a right-click handler |
| `oninput="handler"` | Wire a `Consumer<String>` for inputs |
| `draggable="true"` | Make the element draggable |
| `drag-payload="value"` | Payload string for drag-and-drop |
| `data-i18n="key"` | Replace text with translation key |
| `tooltip="text"` | Hover tooltip |
| `tabindex="-1"` | Exclude from tab focus order |

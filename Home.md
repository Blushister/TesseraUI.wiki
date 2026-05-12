# TesseraUI

**TesseraUI** is a lightweight HTML + CSS template renderer for NeoForge mods.  
Write your Minecraft screens in plain HTML and CSS — TesseraUI parses them at runtime and renders native widgets. No JavaScript, no browser engine.

> **Version 1.0** · NeoForge 1.21.1 · Java 21  
> Author: [Blushister](https://github.com/Blushister) · [GitHub](https://github.com/Blushister/TesseraUI)

---

## Why TesseraUI?

| Without TesseraUI | With TesseraUI |
|---|---|
| Hundreds of lines of Java per screen | Declarative HTML + CSS files |
| No live preview, full recompile each change | Hot-reload from disk in development |
| Hard-coded pixel positions | Flexbox / grid layout engine |
| Repetitive widget boilerplate | CSS classes, variables, media queries |

---

## Feature overview

- **HTML templates** — `<col>`, `<row>`, `<grid>`, `<label>`, `<button>`, `<input>`, `<table>`, and more
- **CSS engine** — flexbox, grid, padding, margin, border, opacity, `@media` queries, CSS variables
- **CSS Animations** — `transition` on hover, `@keyframes` with `infinite` / `alternate` / single-shot
- **Data binding** — `{{ player.name }}`, ternary expressions, `v-for`, `v-if`, `v-show`
- **Component system** — `<template>` + `<slot>` for reusable UI components
- **i18n** — `data-i18n` attribute and `{{ t:key }}` inline syntax
- **Programmatic API** — build panels in pure Java when you need full control
- **Drag & Drop** — HTML `draggable` attribute + `TesseraDropZone` Java API
- **Item slots & grid** — `<item-slot>`, `TesseraItemGrid`, inventory picker overlay
- **Hot reload** — reload templates from disk without restarting Minecraft

---

### Recent additions

- **Shared stylesheets** — declare common CSS with `<link rel="stylesheet" href="...">`
- **Persistent input state** — `TesseraRenderContext` keeps form state across rebuilds

## Wiki pages

| Page | Contents |
|------|----------|
| [[Getting Started]] | Installation, first screen in 5 minutes |
| [[HTML Tags]] | All supported HTML elements and attributes |
| [[CSS Reference]] | Every supported CSS property |
| [[CSS Animations]] | `transition` and `@keyframes` |
| [[Layout System]] | Flexbox, grid, positioning explained |
| [[Data Binding]] | `{{ }}`, `v-for`, `v-if`, `v-show` |
| [[Component System]] | `<template>` and `<slot>` |
| [[Localization]] | `data-i18n` and `{{ t:key }}` |
| [[Programmatic API]] | Java API: panels, labels, buttons… |
| [[Color and Palette]] | Color formats, `TesseraPalette` constants |
| [[Font System]] | Custom fonts via resource packs |
| [[Drag and Drop]] | Draggable widgets and drop zones |
| [[Item Slots]] | `<item-slot>`, `TesseraItemGrid`, inventory picker |
| [[Hot Reload]] | Development workflow |
| [[Dev Commands]] | In-game `/tessera` commands |
| [[Changelog]] | Version history |

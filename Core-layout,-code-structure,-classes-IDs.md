

## Code structure

`<html>` \
┝━ `<head>` \
┃ ┝━ `<script>` Javascript to detect user's mode of input. Using [mouse-vs-touch](https://github.com/marko-36/mouse-vs-touch) \
┃ ┝━ `<title>`, essential `<meta>`s, `<link>`s to external fonts and CSS \
┃ ┝━ `<link>`s to core CSS. Also see [Core CSS structure](#core-css-structure) \
┃ ┝━ `<link>`s to optional CSS \
┃ ┗━ import of external fonts using `<style>` \
┗━ `<body>` \
  ┝━ `<div id='_modaloverlay'>` Full/screen layer under dialog pop-ups, covering contents of page \
  ┝━ `<header>` Sticky header (optional, css `display:none` as default) \
  ┝━ `<nav>` \
  ┃ ┝━ `<ul id="nav_user">` \
  ┃ ┗━ `<ul id="nav_main">` \
  ┝━ `<main>` \
  ┃ ┝━ `<div>`s - wrapper handling layout, background and styling of nested page content `div` \
  ┃ ┃ ┗━ `<div>`s - page content inside wrapper \
  ┃ ┗━ `<aside>` \
  ┝━ `<footer>` \
  ┝━ `<div>`s containing dialogs and forms \
  ┗━ non-essential and optional `<script>`s

## CSS logic
### Core CSS
Essential styles are prefixed by underscore (`_`)

Purpose of letters in CSS filenames: \
`_a-*.css` ━ reserved for optional CSS for viewport widths < 1058px \
`_b-*.css` ━ reserved for optional CSS for viewport widths < 1058px \
`_c-*.css` ━ core layout CSS, by default for viewport widths < 1058px \
`_d-*.css` ━ core layout CSS, by default for viewport widths > 1057px \
`_e-*.css` ━ reserved for optional CSS for viewport widths > 1057px \
...

Purpose of numbers in CSS filenames: \
`_*-1.css` ━ layout CSS \
`_*-2.css` ━ styling CSS

`_images.css` ━ styling of default elements using images as background. By default, these are SVG images embedded into CSS tags and can be replaced.

### Optional CSS for add-ons
Add-ons are bundles of CSS and/or JS files to be dropped into the core instance to extend it's functions and looks. The following optional styles are available as add-ons, solo, or accompanied by necessary scripts:

`aside.css` for adding a desktop-only sidebar to default layout \
`collapsible-table.css` for making `<table>`s responsive (1-dimensional) ([https://github.com/marko-36/slfw-collapsible-table](https://github.com/marko-36/slfw-collapsible-table)) \
`imgonly.css` - visual styling decorative of `<div>`s containing only an image
`modals.css` - part of add-on enabling use of dialogs \
`reveal.css` - part of add-on enabling use of dialogs \
`seo-placeholder.css` for styling elements intended to load after 'Finish' browser event, for performance/UX/SEO reasons \
`splits.css` allows horizontal division of a container into multiple parts \




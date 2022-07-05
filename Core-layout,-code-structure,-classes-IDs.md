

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
Core styles and stylesheets are prefixed by underscore (`_`)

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
Add-ons are bundles of CSS and/or JS files to be dropped into the core instance to extend it's functions and looks. The following optional styles are available as add-ons, solo, or accompanied by necessary scripts.

By default, _aside_, _dnimageonly_ and _splits_ add-ons are included and enabled.

See [Optional CSS & JS add-ons](https://github.com/marko-36/spotlightframework/wiki/Optional-CSS-&-JS-add-ons)

## CSS styles
### Core CSS
Core styles and stylesheets are prefixed by underscore (`_`)

`.bordered` ━ Adds a 1px border to an element, typically an image

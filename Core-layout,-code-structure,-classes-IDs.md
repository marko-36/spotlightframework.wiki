

## Code structure

`<html>`\
┝━ `<head>`\
┃ ┝━ `<script>` Javascript to detect user's mode of input. Using [mouse-vs-touch](https://github.com/marko-36/mouse-vs-touch)  
┃ ┝━ `<title>`, essential `<meta>`s, `<link>`s to external fonts and CSS  
┃ ┝━ `<link>`s to core CSS. Also see [Core CSS structure](#core-css-structure)  
┃ ┝━ `<link>`s to optional CSS  
┃ ┗━ import of external fonts using `<style>`  
┗━ `<body>`  
  ┝━ `<div id='_modaloverlay'>` Full/screen layer under dialog pop-ups, covering contents of page  
  ┝━ `<header>` Sticky header (optional, css `display:none` as default)  
  ┝━ `<nav>`  
  ┃ ┝━ `<ul id="nav_user">`  
  ┃ ┗━ `<ul id="nav_main">`  
  ┝━ `<main>`  
  ┃ ┝━ `<div>`s - wrapper handling layout, background and styling of nested page content `div`  
  ┃ ┃ ┗━ `<div>`s - page content inside wrapper  
  ┃ ┗━ `<aside>`  
  ┝━ `<footer>`  
  ┝━ `<div>`s containing dialogs and forms  
  ┗━ non-essential and optional `<script>`s

### Core CSS structure

## Classes/IDs

`_dn` aka _div-narrow_
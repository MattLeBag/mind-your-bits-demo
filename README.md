# Mind Your Bits: homepage concept demo

Static site. No build step: Vercel serves `index.html` and `assets/` as-is.

The page markup lives in the `<template id="tpl">` block of `index.html`; a ~30-line renderer at the bottom fills in the `{{ }}` values and handles the quiz, FAQ and cart clicks.

# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

A responsive recipe page built mobile-first from a Figma design, featuring paired Google Fonts, custom-styled lists, and a nutrition table.

### Links

- Solution URL: [GitHub Repository](https://github.com/KongpobT/recipe-page-main)
- Live Site URL: [GitHub Pages](https://kongpobt.github.io/recipe-page-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first workflow (`@media (min-width: 48rem)`)
- Google Fonts ([Young Serif](https://fonts.google.com/specimen/Young+Serif) & [Outfit](https://fonts.google.com/specimen/Outfit))

### What I learned

In this project, I practiced building a mobile-first layout that transitions from a full-width mobile view into a centered card on larger screens. I also learned how to:

- Pair two Google Fonts (`Young Serif` for headings and `Outfit` for body text) and load specific font weights.
- Convert Figma pixel measurements into relative `rem` units using `calc()` inside `:root` custom properties.
- Style native list bullets and numbers with `::marker` and manage spacing between `ul`/`ol` and `li`.
- Build a clean nutrition table using `border-collapse: collapse` and remove the bottom divider with `tr:last-child td`.

```css
:root {
  --space-8px: calc(8 / 16 * 1rem);
  --space-12px: calc(12 / 16 * 1rem);
  --space-24px: calc(24 / 16 * 1rem);
  --space-36px: calc(36 / 16 * 1rem);
}

table {
  width: 100%;
  border-collapse: collapse;
}

tr:last-child td {
  border-bottom: none;
}
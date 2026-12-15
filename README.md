# Wildroot — Sign-up Form

A responsive sign-up page for Wildroot, a fictional outdoor brand. Built with HTML and CSS as part of The Odin Project's Intermediate HTML and CSS course.

**[Live demo](https://bobvanveendev.github.io/sign-up-form/)**

## Features

- Forest image sidebar with a translucent logo banner.
- Two-column form on desktop and a single-column layout on smaller screens.
- Required fields, email validation, and an eight-character minimum for each password field.
- Focus and invalid input states using CSS pseudo-classes.

## What I learned

This project helped me practice:

- Structuring a page with semantic HTML and accessible labels.
- Building desktop and mobile layouts with Flexbox, Grid, and media queries.
- Organizing CSS into smaller files with shared custom properties.
- Applying a typography scale with `rem` units and unitless line heights.
- Styling form states with `:focus` and `:user-invalid`.
- Using native HTML form validation and connecting a submit button to its form.

## Built with

- HTML
- CSS
- Google Fonts (Inter and Playfair Display)

## How it works

The form uses the browser's built-in validation for required fields, email format, and password length. Invalid fields show an error border after user interaction. The layout changes from two form columns on desktop to one column on smaller screens.

This is a front-end exercise. It does not create accounts or check whether the two passwords match. The login link is a placeholder.

## Run locally

Clone the repository and open `index.html` in a browser. No build step or dependencies are required. Google Fonts needs an internet connection.

## Project assignment

This project is based on [The Odin Project's Sign-up Form assignment](https://www.theodinproject.com/lessons/node-path-intermediate-html-and-css-sign-up-form).

## Credits

- Fonts: [Inter](https://fonts.google.com/specimen/Inter) and [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) via Google Fonts.
- Forest photo: `assets/forrest.jpg` — photographer and original source still need to be credited.

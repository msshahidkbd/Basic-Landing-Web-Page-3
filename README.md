# Basic Landing Web Page 3

A simple, responsive landing page built with **HTML**, **CSS**, and **vanilla JavaScript**.

## Features

- **Sticky header** with logo, navigation links, and a search form
- **Mobile hamburger menu** (collapsible nav on small screens)
- **Hero section** with call-to-action form
- **Feature grid** and **article cards** content sections
- **“Back to top” button** that appears on scroll (smooth scroll to top)

## Project structure

```text
.
├── index.html   # Page markup
├── styles.css   # Styling + responsive layout
└── main.js      # Mobile menu + back-to-top behavior
```

## Run locally

### Option 1: Open directly

1. Open `index.html` in your browser (double-click it).

### Option 2: Use a local server (recommended)

Using VS Code / Cursor:

1. Install the **Live Server** extension (if you don’t already have it).
2. Right-click `index.html` → **Open with Live Server**.

## Customize

- **Brand name / text**: edit `index.html` (e.g., the logo text `MyBrand`, hero headline, and section content).
- **Colors**: update CSS variables at the top of `styles.css` (see `:root`).
- **Nav links**: update the `<nav>` links in `index.html` (currently placeholders).

## Notes

- The search forms currently use `action="#"` as placeholders; wire them to a real search endpoint if needed.

Live Website: [Visit here](https://msshahidkbd.github.io/Basic-Landing-Web-Page-3/)
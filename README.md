# Animated Site

A compact animated landing-page experiment featuring a navigation bar, gradient hover effects, a custom lion logo, and an interactive 3D Spline background.

**Live demo:** https://animated-site-coral.vercel.app/

## Preview locally

This is a static site with no build step or package installation required. Open `index.html` in a browser, or serve the folder with any static-file server. For example:

```bash
npx serve .
```

Then visit the address printed by the server.

## Project structure

```text
.
|- index.html   # Page markup and external font/Spline imports
|- style.css    # Layout, gradients, and hover animations
|- lion.png     # Navigation logo
`- link.txt     # Live deployment URL
```

## External resources

- [Black Ops One](https://fonts.google.com/specimen/Black+Ops+One) is loaded from Google Fonts.
- The 3D background uses the [Spline Viewer](https://www.npmjs.com/package/@splinetool/viewer) web component and a hosted Spline scene. An internet connection is required for both resources to load.

## Customization

- Update navigation labels and the button text in `index.html`.
- Adjust colors, spacing, and hover effects in `style.css`.
- Replace `lion.png` with another logo, keeping the image path in the navbar up to date.
- Change the `url` on the `<spline-viewer>` element to use a different Spline scene.

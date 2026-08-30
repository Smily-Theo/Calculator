# Calculator — Liquid Glass

A premium, fully responsive calculator web app with Normal and Scientific modes, a Liquid Glass / glassmorphism UI, and Light/Dark themes. Pure HTML, CSS, and vanilla JavaScript — no frameworks, no build step, no backend.

## Features

- **Normal Calculator** (default view): digits, decimal, `+ − × ÷ %`, AC, backspace, equals, full keyboard support.
- **Scientific Calculator**: `sin cos tan asin acos atan log ln √ x² xʸ π e n! ( )` plus everything in Normal mode, with a DEG/RAD toggle.
- **Light / Dark mode** toggle that applies across both calculator modes, saved to `localStorage` so it persists across visits.
- **Liquid Glass design**: blurred translucent panels, ambient background orbs, soft depth and highlights.
- **Fully responsive**: desktop, tablet, and mobile, with touch-friendly buttons.
- **Safe evaluation**: expressions are parsed and evaluated with a hand-written recursive-descent parser — `eval()` is never used.
- **Accessible**: visible focus states, ARIA labels on icon/symbol buttons, `aria-live` result region, and `prefers-reduced-motion` support.

## Project structure

```
calculator/
├── index.html
├── style.css
├── script.js
└── README.md
```

## Running locally

No build step is required. Just open `index.html` in a browser, or serve the folder with any static file server, e.g.:

```bash
npx serve .
# or
python3 -m http.server 8080
```

Then visit the printed local URL.

## Switching modes

Use the **Normal / Scientific** segmented control at the top of the app. Clicking **Normal** while in Scientific mode returns you to the standard calculator (this doubles as the "Back to Normal Calculator" control).

## Deployment

This is a static site, so it can be deployed anywhere that serves static files. A few common options:

### Netlify
1. Drag and drop the `calculator` folder onto [app.netlify.com/drop](https://app.netlify.com/drop), or
2. Connect a Git repo containing this folder and set the publish directory to the project root (no build command needed).

### Vercel
1. Run `vercel` inside the `calculator` folder (Vercel CLI), or
2. Import the Git repo in the Vercel dashboard with framework preset "Other" and no build command.

### GitHub Pages
1. Push this folder to a GitHub repository.
2. In the repo settings, enable **Pages** and point it at the branch/folder containing `index.html`.

### Cloudflare Pages
1. Connect the repo in the Cloudflare Pages dashboard.
2. Leave the build command empty and set the output directory to the project root.

### Any static host (S3, Firebase Hosting, etc.)
Upload `index.html`, `style.css`, and `script.js` to the host's root — that's the entire app.

## Notes

- The Scientific calculator's trig functions respect the DEG/RAD toggle shown above the keypad.
- Unclosed parentheses are automatically closed when you press `=`.
- Invalid operations (like division by zero or the square root of a negative number) show a clean "Error" state instead of crashing.

---

Made by Theo

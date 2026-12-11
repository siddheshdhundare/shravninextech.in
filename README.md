# Shravni NexTech — 3D React + Vite Website

A responsive company website rebuilt from the supplied HTML/CSS/JS content using React, Vite, Three.js, React Three Fiber, Drei, Framer Motion and Lucide icons.

## Run locally

1. Install Node.js (LTS).
2. Extract this folder.
3. Open the folder in VS Code.
4. In the terminal run:

```bash
npm install
npm run dev
```

5. Open the local URL printed by Vite (usually http://localhost:5173).

## Production build

```bash
npm run build
npm run preview
```

The production site is generated in `dist/`.

## Customize

- Main page and content: `src/App.jsx`
- 3D scene: `src/components/Scene.jsx`
- Styling and responsive layouts: `src/styles.css`
- Site metadata: `index.html`

## Important notes

- The contact form opens the visitor's email application with a pre-filled message. It does not store submissions. Connect a backend or form service if you need persistent lead management.
- The supplied founder photos and company logo were referenced in the original HTML, but were not included in the uploaded files. This version uses designed monograms and a text-based brand mark rather than inventing portraits or a logo. Add approved assets under `public/` if available.
- The projects are presented as capability examples, not claims of completed client work.
- Verify company details, phone numbers, email address and incorporation information before publishing.

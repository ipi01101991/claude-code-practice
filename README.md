# Flowlane

A Kanban project-management web app: boards, columns, drag-and-drop tasks, checklists, comments, a dashboard, dark mode and keyboard shortcuts.

- **Installable** (PWA): use the browser's *Install app* button, or *Add to Home Screen* on a phone.
- **Works offline**: the app shell is cached by a service worker, and boards are saved in the browser.
- **Live:** https://flowlane-alpha.vercel.app (Vercel, deploys on every push to `main`) · https://ipi01101991.github.io/claude-code-practice/ (GitHub Pages)
- **Cloud sync**: sign in (email + password) to save boards to Supabase and use them on any device.

## Run locally

```
npx http-server -p 5173 -c-1
```

Then open http://localhost:5173.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app (CSS, markup, JS) |
| `manifest.webmanifest` | PWA name, colours and icons |
| `sw.js` | Service worker (offline cache); bump `VERSION` on every release |
| `icons/` | App icons |

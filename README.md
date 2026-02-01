# ToDoList 📝 — Vite + React To‑Do Board

> Simple Kanban-style to‑do app with drag & drop, local persistence, and lightweight UI.

---

## 🚀 Quick overview
**ToDoList** is a small React app bootstrapped with **Vite** that helps you manage tasks across columns (Backlog, To‑do, In progress, Completed). Tasks are persisted to `localStorage`. Drag a task between columns or drag it to the Burn Barrel to delete it.

---

## ✨ Features
- Columns: **Backlog**, **To‑do**, **In progress**, **Completed**
- Native drag & drop for reordering and moving tasks
- Burn Barrel: drag to delete a task
- Add, edit, delete tasks
- Local persistence using `localStorage`
- Theme toggle and quick reset / clear buttons
- Built with React 19, Vite, Tailwind utility classes, and `react-icons`

---

## 🧰 Tech stack
- React 19
- Vite
- Tailwind CSS (utility classes used in styles)
- `react-icons`
- Dev tooling: ESLint, PostCSS

---

## ▶️ Getting started

Prerequisites:
- Node.js (recommended 18+)
- npm (or yarn / pnpm)

Install and run locally:

```bash
# install deps
npm install

# start dev server
npm run dev

# build for production
npm run build

# preview built site
npm run preview

# lint codebase
npm run lint
```

> Tip: On Windows you can use PowerShell (the workspace already includes PS terminals).

---

## 📂 Project structure (key files)
- `src/` — application code  
  - `App.jsx` — app root: task state, localStorage, theme & controls  
  - `List.jsx` — column UI, drag/drop, drop indicators  
  - `src/Task/addTask.jsx` — add task form / button  
  - `src/Task/task.jsx` — individual task (edit, drag)  
  - `src/Task/burnBarrel.jsx` — delete drop zone (trash/fire)  
  - `src/Task/taskReducer.jsx` — reducer for task operations (add/modify/delete/move) — ready to use with `useReducer` for scaling
- `index.html`, `vite.config.js`, `package.json`, styling files in `src/` and `App.css`

---

## 🧩 How it works (short)
- Tasks are stored in state in `App.jsx` and persisted to `localStorage`.
- Drag & drop implemented with native `dragstart`/`dragover`/`drop` handlers in `List.jsx` and `BurnBarrel`.
- `taskReducer.jsx` contains pure reducer logic useful when switching to `useReducer`.

---

## 🔧 Development notes & ideas
- Consider switching to `useReducer` + `taskReducer` for more predictable updates.
- Add unit / component tests (Jest + React Testing Library).
- Add backend sync or offline sync for cross-device persistence.
- Improve accessibility (keyboard DnD alternatives) and ARIA attributes.
- Optionally migrate to a DnD library (`@dnd-kit`) for richer interactions.

---

## ✅ Scripts reference

| Script | Command | Description |
|---|---:|---|
| Dev | `npm run dev` | Start Vite dev server |
| Build | `npm run build` | Build production assets |
| Preview | `npm run preview` | Preview the build locally |
| Lint | `npm run lint` | Run ESLint |

---

## Contributing
1. Fork the repo
2. Create a branch: `feat/your-feature`
3. Open a pull request with a short description of changes

---

## License
MIT — add or update the `LICENSE` file as needed.

---

If you'd like, I can:
- Add a short demo GIF/Screenshot to the README ✅
- Add a code sample showing how to swap `useState` to `useReducer` with `taskReducer` 🔧

Tell me which you'd prefer next.

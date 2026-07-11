# 🗂️ TaskFlow

A minimal Kanban board — three columns (To do / In progress / Done), drag cards
between them, and everything is saved to the browser's `localStorage`. No build
step, no dependencies: it's a single HTML file.

## Run
Just open `index.html` in a browser. That's it.

## Features
- Add and delete task cards
- Drag-and-drop between columns (native HTML5 drag events)
- State persists across page reloads via `localStorage`
- User input is HTML-escaped before rendering

## Why plain JS
The whole point was to see how far the native drag-and-drop API and
`localStorage` get you with zero libraries — the answer is "a complete little
app in ~150 lines."

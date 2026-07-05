# React Todo List

A simple todo list app built with React + Vite, created as an introduction to
core React concepts (components, props, state, and `useEffect`).

Built by following [Learn React With This One Project](https://www.youtube.com/watch?v=SqcY0GlETPk)
by Web Dev Simplified.

## Features

- Add new todo items
- Mark items as complete with a checkbox
- Delete items
- Todos persist across page reloads via `localStorage`

## Concepts demonstrated

- **Components** — the UI is split into `App`, `NewTodoForm`, `TodoList`, and `TodoItem`
- **Props** — data and callbacks passed down to child components
- **State** — `useState` for the todo list and the form input
- **Effects** — `useEffect` to save todos to `localStorage`
- **Lists & keys** — rendering an array of todos with stable `key` props

## Getting started

```bash
npm install
npm run dev
```

Then open the printed local URL (e.g. http://localhost:5173) in your browser.

## Project structure

```
src/
  App.jsx          # top-level component, owns todo state + handlers
  NewTodoForm.jsx  # controlled form for adding todos
  TodoList.jsx     # renders the list of todos
  TodoItem.jsx     # a single todo row (checkbox + delete)
  styles.css       # app styling
  main.jsx         # React entry point
```

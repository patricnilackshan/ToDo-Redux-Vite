<div align="center">

# ToDo Redux Vite

A minimal to-do list built with React and Redux Toolkit on Vite, demonstrating slice-based global state with persistence to `localStorage`.

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Redux](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

## Overview

A personal learning project that applies Redux Toolkit to a simple to-do application. A single `todo` slice holds the list, components read it with `useSelector` and update it with `useDispatch`, and every change is mirrored to the browser's `localStorage` so todos survive a page reload.

## Features

- Add todos through a form; each item gets a unique ID from Redux Toolkit's `nanoid`
- Remove individual todos with a delete button
- Todos persisted to and restored from `localStorage`
- State managed in a single Redux Toolkit slice (`createSlice`) wired to a `configureStore` store
- Dark-themed UI styled with Tailwind CSS

## Tech Stack

| Layer | Technology |
|-------|------------|
| UI | React 18 |
| State management | Redux Toolkit 2, React Redux 9 |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer |
| Build tool | Vite 5 |
| Linting | ESLint 8 |

## Getting Started

### Prerequisites
- Node.js 18+ and npm

### Installation & Run
```bash
git clone https://github.com/patricnilackshan/ToDo-Redux-Vite.git
cd ToDo-Redux-Vite
npm install
npm run dev        # start the Vite dev server
npm run build      # production build to dist/
npm run preview    # preview the production build
npm run lint       # run ESLint
```

## Project Structure

```
ToDo-Redux-Vite/
├── index.html
├── src/
│   ├── app/store.js                 # Redux store configuration
│   ├── features/todo/todoSlice.js   # todo slice: addTodo, removeTodo, localStorage persistence
│   ├── components/                  # AddTodo form and Todo list components
│   ├── App.jsx                      # root layout
│   └── main.jsx                     # entry point, wraps App in the Redux Provider
├── tailwind.config.js
├── postcss.config.js
└── vite.config.js
```

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)

# Learning_app

An interactive learning app for **Data Structures & Algorithms (DSA)**, **OOP in C++**, and related concepts.  
This project is currently implemented as a **static web app** (HTML/CSS/JS) with companion **C++ source files** for the algorithms.

## What’s inside

- **Dashboard**: `index.html` (navigation + overview)
- **Visualizers / topic pages**:
  - `expression.html`: infix → postfix/prefix (stack)
  - `array.html`: array operations (searching, duplicates, etc.)
  - `lru.html`: LRU cache simulation
  - `graph.html`: BFS/DFS traversal visualization
  - `oop.html`: OOP concepts in C++ with examples
- **Shared UI utilities**: `js/app.js` (sidebar, theme toggle, animations, copy buttons)
- **Styling**: `css/style.css` (dark/light theme, glassmorphism UI)
- **C++ reference implementations**: `cpp/*.cpp`
- **Per-topic JavaScript**: `js/*.js`

## Run locally

### Option A: Open directly (quickest)

1. Open `index.html` in your browser.
2. Use the sidebar/cards to navigate between topics.

### Option B: Run a local web server (recommended)

Some browsers restrict certain features when opening HTML files directly. Running a local server avoids those issues.

#### Using Python (if installed)

```bash
python -m http.server 5173
```

Then open `http://localhost:5173/` in your browser.

#### Using Node (if installed)

```bash
npx serve .
```

## Project structure

```text
tech-training/
  index.html
  array.html
  expression.html
  lru.html
  graph.html
  oop.html
  css/
    style.css
  js/
    app.js
    array.js
    expression.js
    lru.js
    graph.js
  cpp/
    array_operations.cpp
    expression_converter.cpp
    graph_traversal.cpp
    lru_cache.cpp
    oop_concepts.cpp
```

## Notes

- UI uses **Bootstrap 5** via CDN.
- Theme (dark/light) is stored in `localStorage` under the key `dsa-theme`.

## License

Add a license file (e.g., `LICENSE`) if you plan to publish this project.


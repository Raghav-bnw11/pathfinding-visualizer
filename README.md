# 🧭 Smart Pathfinding Algorithm Visualizer

> An interactive, browser-based tool that visualizes and compares classical pathfinding algorithms on a customizable grid — built as a portfolio project for a 2nd year Computer Science student.

![Demo](https://img.shields.io/badge/demo-live-brightgreen) ![Tech](https://img.shields.io/badge/tech-HTML%20%7C%20CSS%20%7C%20JS-blue) ![Algorithms](https://img.shields.io/badge/algorithms-BFS%20%7C%20DFS%20%7C%20A*%20%7C%20Greedy-purple)

---

## 🎯 What This Project Does

This tool lets you draw a maze on a grid and watch four classic graph algorithms find a path from start to goal — in real time. You can compare how differently each algorithm explores the space and whether it finds the optimal path.

---

## ✨ Features

| Feature | Details |
|---|---|
| **4 Algorithms** | BFS, DFS, A\*, Greedy Best-First |
| **Interactive Grid** | 10×10 to 40×40, adjustable live |
| **Draw Tools** | Set Start / Goal / Walls / Eraser |
| **Live Animation** | Watch nodes explored in real time |
| **Speed Control** | Slow → Fast slider |
| **Compare Mode** | Run all 4 algorithms, see metrics side by side |
| **Maze Generator** | Recursive Division algorithm |
| **Metrics** | Path length, nodes explored, time taken |
| **Keyboard Shortcuts** | `1-4` tools, `B/D/A/G` algos, `Enter` run, `M` maze |
| **Zero Dependencies** | Single HTML file, runs offline |

---

## 🔬 Algorithms Explained

### BFS — Breadth-First Search
- **Data Structure**: Queue (FIFO)
- **Strategy**: Explores layer by layer, radiating outward from start
- **Optimal**: ✅ Always finds the shortest path (unweighted graph)
- **Complexity**: Time O(V+E), Space O(V)

### DFS — Depth-First Search
- **Data Structure**: Stack (LIFO)
- **Strategy**: Plunges deep along one branch before backtracking
- **Optimal**: ❌ Does NOT guarantee shortest path
- **Complexity**: Time O(V+E), Space O(V)

### A* (A-Star)
- **Data Structure**: Min-Heap (Priority Queue)
- **Strategy**: `f(n) = g(n) + h(n)` — balances actual cost + estimated cost to goal
- **Heuristic**: Manhattan distance `|Δr| + |Δc|`
- **Optimal**: ✅ Optimal with admissible heuristic
- **Complexity**: Time O(E log V), Space O(V)

### Greedy Best-First Search
- **Data Structure**: Min-Heap (Priority Queue)
- **Strategy**: Only uses `h(n)` — purely goal-directed, ignores cost so far
- **Optimal**: ❌ Not guaranteed — can get fooled by local heuristic minima
- **Complexity**: Time O(E log V), Space O(V)

---

## 🚀 How to Run

### Option 1 — Open Directly (Fastest)
```bash
# No installation needed. Just open the file:
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

### Option 2 — Local Dev Server (Recommended for development)
```bash
# Using Python (pre-installed on most systems)
python3 -m http.server 8000
# Then visit: http://localhost:8000

# Using Node.js
npx serve .
# Then visit: http://localhost:3000
```

### Option 3 — VS Code Live Server
1. Install the **Live Server** extension in VS Code
2. Right-click `index.html` → **Open with Live Server**

---

## 📁 Project Structure

```
pathfinding-visualizer/
│
├── index.html          # Complete app — all modules in one file
│
└── README.md           # This file
```

### Code Modules (inside `index.html`)

```
Module 1  — Grid State & Canvas Setup
Module 2  — Rendering Engine (canvas drawing)
Module 3  — Input Handling (mouse/touch/keyboard)
Module 4  — Algorithm Implementations
            ├── BFS (Queue)
            ├── DFS (Stack)
            ├── A* (MinHeap + g+h scoring)
            └── Greedy (MinHeap + h-only)
Module 5  — MinHeap (Priority Queue implementation)
Module 6  — Animation Engine (async frame-by-frame)
Module 7  — Maze Generator (Recursive Division)
Module 8  — UI Controls & Stats
```

---

## 🎮 How to Use

1. **Select a tool** from the left panel (or use keys `1`, `2`, `3`, `4`)
2. **Click** on the grid to place Start `S` and Goal `G`
3. **Click/drag** to draw walls
4. **Choose algorithm** (or switch to Compare mode)
5. **Hit RUN** (or press `Enter`)
6. Watch the algorithm explore, then trace the final path

### Keyboard Shortcuts
| Key | Action |
|---|---|
| `1` | Select Start tool |
| `2` | Select Goal tool |
| `3` | Select Wall tool |
| `4` | Select Eraser |
| `B` | Select BFS |
| `D` | Select DFS |
| `A` | Select A* |
| `G` | Select Greedy |
| `Enter` | Run visualization |
| `M` | Generate random maze |
| `R` | Clear path |
| `Shift+R` | Reset entire grid |

---

## 🎨 Color Legend

| Color | Meaning |
|---|---|
| 🟢 Green | Start node |
| 🔴 Red | Goal node |
| ⬛ Dark | Wall / obstacle |
| 🔵 Blue | Visited / explored |
| 🟡 Yellow | Final path |
| ⬜ Dark teal | Frontier (open set) |

---

## 🔧 Suggested Improvements

1. **Weighted Edges** — Add terrain types (grass, water) with different movement costs; show Dijkstra's algorithm
2. **Diagonal Movement** — Add 8-directional support; switch heuristic to Euclidean or Chebyshev distance
3. **Bidirectional BFS** — Search from both start and goal simultaneously
4. **Jump Point Search** — Advanced optimization for A* on uniform grids
5. **Path Smoothing** — Post-process the path to eliminate unnecessary turns
6. **Export/Import** — Save/load grid layouts as JSON
7. **Step-by-step Mode** — Pause and inspect the algorithm at each step
8. **Mobile-Responsive Layout** — Adapt sidebar to bottom sheet on small screens

---

## 🛠 Tech Stack

- **HTML5 Canvas** — Grid rendering and animation
- **Vanilla JavaScript** — All algorithm logic, no frameworks
- **CSS3** — Custom design system with CSS variables
- **Google Fonts** — Share Tech Mono + Exo 2

---

## 📚 Concepts Demonstrated

- Graph traversal (BFS, DFS)
- Heuristic search (A*, Greedy)
- Priority queue / Min-Heap data structure
- Algorithmic complexity analysis
- Recursive maze generation
- Async animation with requestAnimationFrame patterns
- Modular JavaScript architecture

---

## 👨‍💻 Author

Built as a resume/portfolio project demonstrating strong understanding of Data Structures and Algorithms.

---

## 📄 License

MIT — free to use, modify, and showcase.

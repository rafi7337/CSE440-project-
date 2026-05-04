# 🧭 A* Indoor Navigation Simulator

A visual and interactive **A* Pathfinding Simulator** built using **HTML, CSS, and JavaScript**.
This project demonstrates how an agent navigates a grid environment while dynamically avoiding obstacles using the A* algorithm.

---

## 🚀 Features

* 🟩 **A* Pathfinding Algorithm**

  * Finds the shortest path from start to goal
  * Uses Manhattan distance heuristic

* 🟨 **Dynamic Obstacles**

  * Moving obstacles that force real-time replanning
  * Agent adapts automatically when path is blocked

* 🧱 **Interactive Grid Editor**

  * Draw walls
  * Place start and goal
  * Add/remove obstacles

* ⚡ **Simulation Controls**

  * Run / Pause simulation
  * Adjust speed
  * Reset grid or generate new layouts

* 📊 **Live Statistics**

  * Steps taken
  * Number of replans
  * Current path length
  * Active obstacles

---

## 🎮 How to Use

### 1. Draw Environment

* **Wall** → Click/drag to create barriers
* **+ Obstacle** → Place moving obstacles
* **Start** → Set agent position (green)
* **Goal** → Set target position (red ▲)
* **Erase** → Remove walls or obstacles

---

### 2. Run Simulation

* Click **▶ RUN** to start
* Click again to pause

---

### 3. Controls

* **Speed Slider** → Adjust simulation speed
* **Dyn. Obstacles Toggle** → Enable/disable moving obstacles
* **Reset Grid** → Clear everything
* **New Floor Plan** → Generate random rooms

---

## 🧠 How It Works

### A* Algorithm

The simulator uses the **A*** search algorithm:

* Combines:

  * `g(n)` → cost from start
  * `h(n)` → heuristic (Manhattan distance)
* Selects path with lowest:

```
f(n) = g(n) + h(n)
```

---

### Dynamic Replanning

* Obstacles move randomly
* If path becomes invalid:

  * Agent **recalculates path**
  * Continues navigation seamlessly


---

## 🛠️ Technologies Used

* HTML5 (Canvas API)
* CSS3 (Custom UI styling)
* JavaScript (Vanilla)
* A* Pathfinding Algorithm

---

## 💡 Learning Purpose

This project is great for understanding:

* Pathfinding algorithms (A*)
* Grid-based simulations
* Canvas rendering
* Real-time system updates
* Interactive UI design

---

## 📸 Preview

> Interactive grid where an agent navigates toward a goal while avoiding walls and moving obstacles.

---

## ⚙️ Setup

1. Clone the repository:

```
git clone https://github.com/your-username/astar-navigation.git
```

2. Open the project:

```
cd astar-navigation
```

3. Run:

* Open `index.html` in your browser

---

## 🔮 Future Improvements

* Diagonal movement support
* Different heuristics (Euclidean, Dijkstra)
* Weighted grids (terrain cost)
* Multiple agents
* Visual path smoothing

---

## 📄 License

This project is open-source and free to use.

---

⭐ If you found this helpful, consider giving the repo a star!

# 🧩 Maze Solver AI — Pygame

> **An interactive maze generation, pathfinding, and algorithm visualization system built with Python and Pygame.**

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.7%2B-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Pygame-GUI-00A86B?style=for-the-badge">
  <img src="https://img.shields.io/badge/Algorithms-5-F7931E?style=for-the-badge">
  <img src="https://img.shields.io/badge/Pathfinding-AI-8A2BE2?style=for-the-badge">
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge">
</p>

---

## ⚡ Project at a Glance

| 🧱 Maze Generation | 🤖 AI Pathfinding |    📊 Analytics   |
| :----------------: | :---------------: | :---------------: |
|    Random Mazes    |        BFS        |   Execution Time  |
|  Multiple Terrains |        DFS        |    Path Length    |
|  Walls & Obstacles |        UCS        |   Nodes Explored  |
|   Movement Costs   | Best-First Search |     Path Cost     |
|  Interactive Grid  |     A* Search     | Performance Score |

---

## 📌 Overview

**Maze Solver AI** is a graphical maze generation and pathfinding application developed using **Python and Pygame**.

The system combines an interactive maze game with classic artificial intelligence search algorithms. Users can manually navigate through generated mazes while also visualizing how different pathfinding algorithms solve the same environment.

The project focuses on comparing search strategies based on:

* ⏱️ Execution time
* 📏 Path length
* 🔎 Nodes explored
* 💰 Path cost
* 📊 Overall performance

---

## 🧠 Core Workflow

```text
🎲 Random Maze Generation
          ↓
🧱 Walls & Terrain Creation
          ↓
🏃 Player Navigation
          ↓
🤖 Pathfinding Algorithms
          ↓
📊 Performance Analysis
          ↓
🏆 Algorithm Comparison
```

---

# 🧱 01 — Random Maze Generation

The application generates a random maze containing walls and different terrain types.

### 🗺️ Maze Elements

* ⬛ Walls
* 🟫 Mud
* 🟦 Water
* 🔴 Traps
* 🟨 Goal
* 🟢 Player

Different terrain types have different movement costs, allowing the algorithms to make cost-aware pathfinding decisions.

---

## 🎨 Terrain & Movement Costs

The maze contains multiple terrain types that influence pathfinding.

| Terrain   | Description             |
| --------- | ----------------------- |
| ⬛ Wall    | Blocks movement         |
| 🟫 Mud    | Higher movement cost    |
| 🟦 Water  | Higher movement cost    |
| 🔴 Trap   | Very high movement cost |
| 🟨 Goal   | Destination             |
| 🟢 Player | Starting position       |

This allows the project to demonstrate the difference between algorithms that focus primarily on path length and algorithms that consider movement cost.

---

# 🕹️ 02 — Player Mode

The application includes an interactive player mode where users can manually navigate the generated maze.

### 🎮 Controls

| Control        | Action        |
| -------------- | ------------- |
| ⬆️ Arrow Up    | Move upward   |
| ⬇️ Arrow Down  | Move downward |
| ⬅️ Arrow Left  | Move left     |
| ➡️ Arrow Right | Move right    |

### 🎯 Objective

Reach the **yellow goal tile** while navigating around walls and terrain with different movement costs.

### ⚠️ Avoid

**Red trap tiles** have a high movement cost and should generally be avoided when searching for an efficient route.

---

# 🤖 03 — Pathfinding Algorithms

Five classic search algorithms are implemented and can be visualized directly on the generated maze.

| Algorithm                | Search Strategy         |
| ------------------------ | ----------------------- |
| 🔵 **BFS**               | Breadth-First Search    |
| 🟣 **DFS**               | Depth-First Search      |
| 🟢 **UCS**               | Uniform Cost Search     |
| 🟠 **Best-First Search** | Heuristic-guided search |
| 🔴 **A***                | Cost + heuristic search |

---

## 🔵 Breadth-First Search — BFS

BFS explores the maze level by level.

```text
Start
  ↓
Nearest Nodes
  ↓
Next Level
  ↓
Next Level
  ↓
Goal
```

It is useful for finding the shortest path in terms of the number of steps when movement costs are uniform.

---

## 🟣 Depth-First Search — DFS

DFS explores one path as deeply as possible before backtracking.

```text
Start
  ↓
Explore Deep
  ↓
Backtrack
  ↓
Try Another Path
  ↓
Goal
```

It demonstrates depth-oriented exploration and can behave very differently from BFS.

---

## 🟢 Uniform Cost Search — UCS

UCS prioritizes paths based on their accumulated movement cost.

```text
Start
  ↓
Calculate Path Cost
  ↓
Expand Lowest-Cost Path
  ↓
Continue
  ↓
Goal
```

This makes UCS particularly relevant for mazes containing terrain with different movement costs.

---

## 🟠 Best-First Search

Best-First Search uses heuristic information to prioritize nodes that appear closer to the goal.

```text
Start
  ↓
Evaluate Heuristic
  ↓
Choose Promising Node
  ↓
Continue Toward Goal
```

It focuses strongly on estimated distance to the destination.

---

## 🔴 A* Search

A* combines the cost already spent with an estimate of the remaining distance.

```text
              Path Cost
                   +
              Heuristic
                   ↓
             A* Evaluation
                   ↓
             Best Candidate
                   ↓
                 Goal
```

This allows A* to balance the cost of the path already travelled with the estimated cost of reaching the goal.

---

# 📊 04 — Performance Analytics

After solving the maze, the application provides performance information for comparing the algorithms.

### 📈 Metrics

| Metric            | Description                           |
| ----------------- | ------------------------------------- |
| ⏱️ Time           | Algorithm execution time              |
| 📏 Path Length    | Number of steps in the resulting path |
| 🔎 Nodes Explored | Number of nodes visited during search |
| 💰 Cost           | Total movement cost                   |
| 🏆 Score          | Overall performance comparison        |

These metrics allow users to understand the trade-offs between different search strategies.

---

# 🔄 05 — Algorithm Comparison

The same maze can be used to visualize and compare different algorithms.

```text
                 🧩 SAME MAZE
                      │
          ┌───────────┼───────────┐
          ↓           ↓           ↓
         BFS         DFS         UCS
          │           │           │
          ├───────────┼───────────┤
          ↓           ↓
     Best-First       A*
          │           │
          └─────┬─────┘
                ↓
       📊 PERFORMANCE ANALYSIS
                ↓
        🏆 ALGORITHM COMPARISON
```

This makes it possible to observe how different search strategies behave when solving the same problem.

---

# 🖥️ Interactive User Interface

The application provides a graphical interface built with **Pygame**.

### ✨ Interface Features

* 🎨 Color-coded maze tiles
* 🧱 Visual walls and terrain
* 🟨 Clearly marked goal
* 🟢 Interactive player
* 📊 Performance statistics
* 🔘 Interactive side-panel controls
* 🛣️ Visualized algorithm paths
* 📖 Terrain legend

After completing the maze, users can toggle algorithm paths and inspect performance information using the side-panel controls.

---

# 🛠️ Technologies Used

| Category                | Technology                    |
| ----------------------- | ----------------------------- |
| 💻 Programming Language | Python                        |
| 🖥️ GUI / Game Engine   | Pygame                        |
| 🤖 AI                   | Search Algorithms             |
| 🧭 Pathfinding          | BFS, DFS, UCS, Best-First, A* |
| 📊 Analytics            | Algorithm Performance Metrics |

---

# 📁 Project Structure

```text
Maze Solver AI/
│
├── mazewguicost.py
│   ├── Maze generation
│   ├── Terrain handling
│   ├── Player movement
│   ├── BFS
│   ├── DFS
│   ├── UCS
│   ├── Best-First Search
│   ├── A* Search
│   ├── Performance analytics
│   └── Pygame interface
│
└── README.md
```

---

# ⚙️ Requirements

Before running the project, make sure you have:

* **Python 3.7 or higher**
* **Pygame**

Install Pygame using:

```bash
pip install pygame
```

---

# 🚀 How to Run

### 1️⃣ Clone the Repository

```bash
git clone <repository-url>
cd <repository-folder>
```

### 2️⃣ Install Dependencies

```bash
pip install pygame
```

### 3️⃣ Run the Application

```bash
python mazewguicost.py
```

The Pygame interface will launch and generate an interactive maze.

---

# 🎮 How to Use

### Step 1 — Start the Application

Launch the Python program to generate a random maze.

### Step 2 — Navigate

Use the **arrow keys** to move the player around the maze.

### Step 3 — Reach the Goal

Navigate toward the **yellow goal tile**.

### Step 4 — Explore Algorithms

After finishing, use the side-panel controls to toggle and visualize the paths generated by different search algorithms.

### Step 5 — Compare Performance

Use the analytics panel to compare:

```text
⏱️ Execution Time
📏 Path Length
🔎 Nodes Explored
💰 Path Cost
🏆 Performance Score
```

---

# ⚙️ Customization

The maze configuration can be adjusted from the configuration section at the top of the Python script.

You can customize:

* 🧩 Maze size
* 📐 Cell size
* 🧱 Wall generation
* 🟫 Terrain probabilities
* 🟦 Water probability
* 🔴 Trap probability
* 💰 Movement costs

This makes it possible to experiment with different maze environments and observe how the algorithms respond.

---

# 🧪 What This Project Demonstrates

This project provides practical implementation of:

* Artificial Intelligence search
* Pathfinding
* Graph traversal
* Heuristic search
* Cost-based search
* Algorithm comparison
* Performance analysis
* Interactive visualization
* Game-loop programming with Pygame

---

# 📚 Algorithms Summary

| Algorithm     | Main Idea                          | Cost-Aware |
| ------------- | ---------------------------------- | :--------: |
| 🔵 BFS        | Explore level by level             |      ❌     |
| 🟣 DFS        | Explore deeply before backtracking |      ❌     |
| 🟢 UCS        | Expand lowest accumulated cost     |      ✅     |
| 🟠 Best-First | Prioritize heuristic estimate      |      ❌     |
| 🔴 A*         | Combine path cost + heuristic      |      ✅     |

---

# 🎯 Project Objective

The main objective of the project is to create an interactive environment where users can **see, control, and compare AI search algorithms** rather than simply viewing their numerical results.

By combining a playable maze with algorithm visualization and performance analytics, the project demonstrates how different search strategies behave under the same conditions.

---

# 🔮 Future Enhancements

Potential improvements include:

* 🧩 User-created maze layouts
* 🎚️ Adjustable algorithm parameters
* 📈 More detailed performance graphs
* 🧠 Additional search algorithms
* 🎨 Custom maze themes
* 💾 Save/load maze configurations
* 🏆 Automated algorithm leaderboard
* 🔊 Sound effects and animations
* 🗺️ Larger and more complex environments

---

# 📄 License

This project is provided for **educational purposes** and demonstrates the implementation and visualization of classical AI search and pathfinding algorithms.

---

<div align="center">

## 🧩 Maze Solver AI

### **Explore → Search → Visualize → Compare 🤖**

**Built with Python & Pygame**

</div>

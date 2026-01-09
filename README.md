# Maze Solver AI (Pygame)

This project is a graphical maze solver and pathfinding visualizer built with Python and Pygame. It generates a random maze with different terrain types and allows you to control a player to reach the goal, while also visualizing and comparing classic search algorithms.

## Features
- **Random Maze Generation** with walls and multiple terrain types (mud, water, traps) with different movement costs
- **Player Mode:** Navigate the maze manually using arrow keys
- **Pathfinding Algorithms:** Visualize and compare BFS, DFS, UCS, Best-First Search, and A* Search
- **Performance Analytics:** View stats and compare algorithm efficiency (time, path length, nodes explored, cost, score)
- **Modern UI:** Intuitive interface with color-coded tiles, legend, and interactive buttons

## Controls
- **Arrow Keys:** Move the player
- **Goal:** Reach the yellow tile (bottom-right)
- **Avoid:** Red traps (high cost)
- **After finishing:** Toggle algorithm paths and view analytics using the side panel buttons

## Requirements
- Python 3.7+
- Pygame (`pip install pygame`)

## How to Run
1. Install dependencies:
   ```bash
   pip install pygame
   ```
2. Run the program:
   ```bash
   python mazewguicost.py
   ```

## File Overview
- `mazewguicost.py` — Main application file containing maze generation, algorithms, UI, and game loop

## Algorithms Implemented
- **BFS** (Breadth-First Search)
- **DFS** (Depth-First Search)
- **UCS** (Uniform Cost Search)
- **Best-First Search**
- **A* Search**

Each algorithm can be visualized and compared for path length, cost, and performance.

## Customization
- Maze size, cell size, and terrain probabilities can be adjusted in the configuration section at the top of the script.

## License
This project is provided for educational purposes.

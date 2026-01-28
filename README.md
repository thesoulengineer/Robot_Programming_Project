# PID Waypoint Navigator

2D robot navigation simulator with PID control and A* pathfinding.

## Features
- A* pathfinding with obstacle avoidance
- Dual PID control (heading + velocity)
- Multi-waypoint sequencing
- Real-time visualization with matplotlib

## Installation

```bash
pip install -r requirements.txt
```

## Usage

Run the complete simulation:
```bash
# Option 1: Using the run script (recommended)
python run.py

# Option 2: Direct execution
python src/main.py
```

This will:
1. Navigate a robot through 5 waypoints in a square pattern
2. Avoid 2 obstacle clusters
3. Generate `simulation_result.png` with trajectory visualization
4. Print simulation statistics

Run tests:
```bash
python run_tests.py
```

## Configuration

Edit `src/main.py` to customize:
- Grid size
- Obstacle positions
- Waypoint locations
- PID gains (heading and velocity)
- Robot parameters

## Docker

```bash
docker build -t pid-navigator .
docker run pid-navigator
```

## Project Structure

```
src/
├── core/           # Robot, PIDController, Waypoint
├── planning/       # PathPlanner (A*)
├── control/        # PathFollower
├── simulation/     # Simulator, Visualizer
└── main.py         # Entry point
```

## Results

The simulator outputs:
- Console statistics (time, steps, final position)
- PNG visualization showing robot trajectory and waypoints
- All waypoints reached confirmation

Example output:
```
Simulation complete!
Time: 64.50s
Steps: 645
Final position: (0.50, 0.52)
All waypoints reached: True
```

## Architecture

See `PRD.md` for detailed requirements and specifications.

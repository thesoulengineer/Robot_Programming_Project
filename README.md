# PID Waypoint Navigator

2D robot navigation simulator with PID control and A* pathfinding.

## Features
- A* pathfinding with obstacle avoidance
- Dual PID control (heading + velocity)
- Multi-waypoint sequencing
- Real-time visualization

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```bash
python src/main.py
```

## Docker

```bash
docker build -t pid-navigator .
docker run pid-navigator
```

## Testing

```bash
pytest tests/
```

## Project Structure

```
src/
├── core/           # Robot, PIDController, Waypoint
├── planning/       # PathPlanner (A*)
├── control/        # PathFollower
└── simulation/     # Simulator, Visualizer
```

## Architecture

See `PRD.md` for detailed requirements and specifications.

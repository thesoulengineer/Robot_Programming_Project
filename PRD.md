# Product Requirements Document (PRD)
## PID Waypoint Navigator

---

## 1. Overview

### 1.1 Purpose
A Python-based 2D robot navigation simulator that demonstrates PID control theory applied to waypoint following with A* pathfinding.

### 1.2 Target Users
- Robotics students learning control systems
- Engineers prototyping navigation algorithms
- Researchers benchmarking path-following controllers

### 1.3 Success Criteria
- Robot successfully navigates through 4+ waypoints
- Tracking error < 0.2m average
- Tunable PID gains produce observable behavior changes
- Clean, maintainable codebase demonstrating SOLID principles

---

## 2. Functional Requirements

### 2.1 Core Features

#### F1: Robot Kinematics
- **Description**: Simulate a differential-drive robot in 2D space
- **Inputs**: Linear velocity (m/s), angular velocity (rad/s)
- **Outputs**: Updated pose (x, y, theta)
- **Constraints**: 
  - Max velocity: 1.0 m/s
  - Continuous heading: [-π, π]
  - Update rate: 10 Hz (dt = 0.1s)

#### F2: PID Control
- **Description**: Generic PID controller for error correction
- **Parameters**: Kp, Ki, Kd gains
- **Functionality**:
  - Compute control output from error signal
  - Maintain integral and derivative state
  - Reset capability for new tasks
- **Usage**: Two instances (heading control, velocity control)

#### F3: A* Pathfinding
- **Description**: Plan collision-free path on 2D grid
- **Inputs**: Start position, goal position, obstacle map
- **Outputs**: List of waypoints forming path
- **Grid**: 10x10 cells, 1m resolution
- **Heuristic**: Euclidean distance

#### F4: Path Following
- **Description**: Track planned path using PID controllers
- **Control Strategy**:
  - Heading controller: Steer toward next waypoint
  - Velocity controller: Maintain desired speed
- **Lookahead**: 0.3m distance to next target point
- **Goal tolerance**: 0.1m to waypoint

#### F5: Waypoint Sequencing
- **Description**: Manage ordered list of navigation goals
- **Behavior**:
  - Plan path to next waypoint when current reached
  - Advance through queue sequentially
  - Signal completion when all visited

#### F6: Simulation Loop
- **Description**: Orchestrate robot motion over time
- **Frequency**: 10 Hz
- **Termination**: Max time (100s) OR all waypoints reached
- **Outputs**: Full trajectory (list of poses)

#### F7: Visualization
- **Description**: Real-time plotting of robot motion
- **Display Elements**:
  - Robot position and heading (triangle marker)
  - Planned path (line)
  - Waypoints (circles)
  - Obstacles (filled squares)
  - Trajectory history (fading trail)
- **Update**: Every simulation step
- **Tool**: matplotlib

---

## 3. Non-Functional Requirements

### 3.1 Code Quality
- **PEP 8 Compliance**: Enforced via linter
- **SOLID Principles**: 
  - Single Responsibility: Each class has one clear purpose
  - No premature abstraction
- **DRY**: No duplicated logic
- **KISS**: Minimal complexity
- **YAGNI**: Only implemented features, no "future-proofing"

### 3.2 Documentation
- **Docstrings**: Public methods only (what, not how)
- **Type Hints**: All function signatures
- **Comments**: ONLY for non-obvious algorithms (e.g., A* heuristic)
- **README**: Installation, usage, Docker instructions

### 3.3 Testing
- **Unit Tests**: Core logic (PID, PathPlanner, Robot kinematics)
- **Framework**: pytest
- **Coverage Goal**: >70% for core modules
- **Test Scope**: Edge cases, not integration tests

### 3.4 Performance
- **Simulation Speed**: Real-time or faster
- **Pathfinding**: <1s for 10x10 grid
- **Memory**: <100MB runtime

### 3.5 Containerization
- **Docker Support**: Reproducible environment
- **Base Image**: python:3.10-slim
- **Dependencies**: Frozen in requirements.txt

---

## 4. Technical Specifications

### 4.1 Architecture

```
Modules:
├── core/           # Robot, PIDController, Waypoint
├── planning/       # PathPlanner (A*)
├── control/        # PathFollower
└── simulation/     # Simulator, Visualizer
```

### 4.2 Data Models

**Pose**
```python
@dataclass
class Pose:
    x: float       # meters
    y: float       # meters
    theta: float   # radians [-π, π]
```

**Waypoint**
```python
@dataclass
class Waypoint:
    x: float
    y: float
```

### 4.3 Key Algorithms

**A* Pathfinding**
- Cost function: g(n) + h(n)
- g(n): Path cost from start
- h(n): Euclidean distance to goal
- Grid connectivity: 8-connected (diagonal moves allowed)

**PID Control Law**
```
u(t) = Kp*e(t) + Ki*∫e(τ)dτ + Kd*de/dt
```

**Heading Control**
- Error: Angle difference to desired heading
- Wrapping: atan2(sin(Δθ), cos(Δθ))
- Output: Angular velocity

**Velocity Control**
- Error: Desired velocity - current velocity
- Output: Linear acceleration (clipped to max velocity)

### 4.4 Default Parameters

```python
# Robot
max_velocity = 1.0  # m/s

# PID Gains (initial tuning)
heading_kp = 2.0
heading_ki = 0.0
heading_kd = 0.1

velocity_kp = 1.0
velocity_ki = 0.0
velocity_kd = 0.0

# Path Following
lookahead_distance = 0.3  # m
goal_tolerance = 0.1       # m

# Simulation
dt = 0.1         # s
max_time = 100.0 # s

# Grid
grid_size = (10, 10)
cell_size = 1.0  # m
```

---

## 5. User Scenarios

### 5.1 Basic Usage
```python
# Define waypoints
waypoints = [
    Waypoint(0, 0),
    Waypoint(5, 0),
    Waypoint(5, 5),
    Waypoint(0, 5)
]

# Run simulation
python src/main.py
```

### 5.2 Custom PID Tuning
```python
# Modify gains in main.py
follower = PathFollower(
    heading_gains=(3.0, 0.1, 0.2),  # More aggressive
    velocity_gains=(1.5, 0.0, 0.0)
)
```

### 5.3 Adding Obstacles
```python
obstacles = [(2, 2), (2, 3), (3, 2), (3, 3)]
planner = PathPlanner(grid_size=(10, 10), obstacles=obstacles)
```

---

## 6. Deliverables

### 6.1 Week Timeline

| Day | Deliverable | Git Commits |
|-----|-------------|-------------|
| 1-2 | Robot, PID, basic tests | 3-5 commits |
| 3-4 | A* pathfinding, PathFollower | 4-6 commits |
| 5-6 | Simulator, Visualizer, WaypointQueue | 4-5 commits |
| 7   | Tests, Dockerfile, README | 3-4 commits |

### 6.2 Final Outputs
- [ ] Working simulator with visualization
- [ ] 5+ unit tests passing
- [ ] Docker container runs successfully
- [ ] README with clear usage instructions
- [ ] Clean git history (15-20 meaningful commits)

---

## 7. Success Metrics

### 7.1 Functional Validation
- ✅ Robot reaches all waypoints in square pattern
- ✅ No collisions with obstacles
- ✅ Smooth trajectory (no oscillations)
- ✅ Simulation completes in <30s wall-clock time

### 7.2 Code Quality Validation
- ✅ All classes follow Single Responsibility Principle
- ✅ No code duplication detected
- ✅ PEP 8 compliant (via `flake8`)
- ✅ All tests pass (`pytest tests/`)

### 7.3 Documentation Validation
- ✅ README allows new user to run simulation in <5 minutes
- ✅ Docker build succeeds without errors
- ✅ Every public method has docstring

---

## 8. Out of Scope

### 8.1 Explicitly NOT Included
- ❌ Dynamic obstacle avoidance (replanning)
- ❌ Multi-robot coordination
- ❌ 3D navigation
- ❌ ROS/ROS2 integration
- ❌ Hardware deployment
- ❌ GUI with interactive PID tuning
- ❌ MPC implementation (future work)
- ❌ Performance optimization beyond basic functionality

### 8.2 Potential Future Extensions
- Model Predictive Control comparison
- Dynamic replanning with moving obstacles
- Export to ROS2 nav2 format

---

## 9. Dependencies

```
numpy>=1.24.0      # Numerical computation
matplotlib>=3.7.0  # Visualization
pytest>=7.4.0      # Testing
```

**Python Version**: 3.10+

---

## 10. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| PID tuning takes too long | Timeline slip | Use conservative default gains, timebox tuning to 2 hours |
| A* too slow on grid | Poor UX | Use 10x10 grid max, optimize early termination |
| Visualization refresh slow | Laggy display | Update plot every 5 steps instead of every step |
| Scope creep | Incomplete project | Strict adherence to YAGNI, reject feature additions |

---

**Document Version**: 1.0  
**Last Updated**: 2026-01-28  
**Author**: Katlego  
**Review Status**: Ready for Implementation

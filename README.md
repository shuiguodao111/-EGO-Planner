# EGO-Planner Replication Project

## 1. Project Contents
This package contains the full ROS workspace (`ego_ws`) for the EGO-Planner replication task.

## 2. Environment Setup
- OS: Ubuntu 20.04
- ROS Version: Noetic
- Python Environment: 3.8 (empy==3.3.4 required)

## 3. How to Run
Since this project was developed on a cloud server, the following steps are required for visualization:

1. **Start VNC Server (Cloud Side):**
   `vncserver -localhost no :1`
2. **Establish SSH Tunnel (Local Side):**
   `ssh -L 15901:127.0.0.1:5901 root@<YOUR_IP> -p <YOUR_PORT>`
3. **Connect via VNC Viewer:**
   Address: `127.0.0.1:15901`
4. **Launch Simulation:**
   `source devel/setup.bash`
   `roslaunch ego_planner simple_run.launch`

## 4. Key Observation
Target points are managed via the `/waypoint_generator/waypoints` interface. Trajectory optimization results are published on `/planning/bspline`.
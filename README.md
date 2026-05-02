<<<<<<< HEAD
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
=======
# EGO-Planner Cloud Simulation & Deployment

This repository contains the deployment configuration and core workspace for the EGO-Planner 3D navigation algorithm. 
The primary challenge addressed in this project is the **remote visualization and smooth simulation of ROS-based 3D trajectories on a Headless (no-display) Cloud Server**.

## 🛠 Environment & Dependencies
- **OS:** Ubuntu 20.04 LTS
- **Middleware:** ROS Noetic
- **Python:** Python 3.8 (Downgraded `empy==3.3.4` to fix Catkin build crash)
- **Visualization:** XFCE4 + VNC Server

## 🚀 Cloud-to-Local Visualization Pipeline
Due to the headless nature of the high-performance cloud server, standard RViz simulation cannot be directly rendered. I implemented a robust SSH tunneling solution:

**1. Start VNC Server (Cloud Side):**
```bash
vncserver -localhost no :1

2. Establish SSH Tunnel (Local Side):
Securely forward the VNC traffic to the local machine:
code
Bash
ssh -L 15901:127.0.0.1:5901 root@<YOUR_IP> -p <YOUR_PORT>

3. Local Connection:
Open VNC Viewer and connect to 127.0.0.1:15901.
🏃‍♂️ How to Run
Once the VNC desktop is accessed, compile and launch the simulation:
code
Bash
source devel/setup.bash
roslaunch ego_planner simple_run.launch


📡 Data Interfaces
Target Injection: /waypoint_generator/waypoints
B-spline Trajectory Output: /planning/bspline

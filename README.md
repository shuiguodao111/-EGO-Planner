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

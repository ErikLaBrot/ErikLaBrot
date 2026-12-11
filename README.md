# Erik LaBrot

I’m a robotics engineer working in C++, Python and ROS 2. I build software that connects sensors and embedded controllers, estimates vehicle motion and tests navigation algorithms in simulation.

[LinkedIn](https://www.linkedin.com/in/eriklabrot)

## Selected projects from the University of West Florida

| Project | What I built |
| --- | --- |
| [**Applied Robotics**](https://github.com/ErikLaBrot/CAP6990_Applied_Robotics)<br>CAP6990 | A simulated rover that plans around obstacles and estimates its motion by combining [LiDAR scan matching](https://github.com/ErikLaBrot/CAP6990_Applied_Robotics/blob/main/applied_robotics/applied_robotics/icp.py) with IMU readings. |
| [**Tello Navigation**](https://github.com/ErikLaBrot/EEL6606_Tello_Navigation)<br>EEL6606 | A drone navigation prototype that tracks an ArUco marker and uses [four PID loops](https://github.com/ErikLaBrot/EEL6606_Tello_Navigation/blob/main/project-3/Controller.py) to correct position and yaw as new camera frames arrive. |
| [**Stereo Vision**](https://github.com/ErikLaBrot/CAP6665_Stereo_Vision)<br>CAP6665 | A stereo camera pipeline that aligns image pairs, [compares two matching algorithms](https://github.com/ErikLaBrot/CAP6665_Stereo_Vision/blob/main/project-2/stereoPoints.py) and reconstructs colored 3D point clouds. |

## How much drift could I correct after a drive?

In Applied Robotics, I recorded the rover’s estimated path and observations of marked cubes in Gazebo. I then used [Ceres](https://github.com/ErikLaBrot/CAP6990_Applied_Robotics/blob/main/offline_graph_optimizer/graph_slam_solver.cpp) to optimize the full trajectory offline.

Across 540 poses in [one saved simulation run](https://github.com/ErikLaBrot/CAP6990_Applied_Robotics/tree/d709d8a49a3efbd91fc14a55ecadd2fbb8534729/offline_graph_optimizer/data), 2D position error (RMSE) fell from **1.029 m to 0.232 m**. The largest correction came on the lower straightaway. Error grew again near the end of the drive.

![The optimized trajectory stays closer to Gazebo ground truth, with a 77.5% reduction in position RMSE on one saved run.](CAP6990-trajectory.png)

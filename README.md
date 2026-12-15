# Robotic Task and Motion Planning for Battery Replacement

An Advanced Robotics coursework project at UPC. A UR3 manipulator opens a device enclosure, removes and discards the old battery, inserts a charged battery and closes the enclosure. The project integrates symbolic task planning with geometric motion planning and includes separate scripts for the laboratory robot.

## Planning and execution

- The [PDDL domain and problem](kautham_scenario/ff-domains/) describe the objects, locations, goal and pick-and-place actions. The domain only allows access to the battery compartment while the lid is open.
- The [TAMP configuration](kautham_scenario/tampconfig_battery.xml) maps symbolic actions to lab-derived grasp and placement configurations. The [Kautham scene](kautham_scenario/OMPL_RRTConnect_battery_change_ur3.xml) uses OMPL RRT-Connect to plan joint-space paths. The enclosure, lid, batteries, fixtures and table are modelled in [URDF](kautham_scenario/models_obstacles_battery_task/).
- The [physical-execution scripts](robot_real/) send a fixed sequence of joint motions and gripper commands to the lab UR3. They depend on the original robot, fixtures and calibration.

## Simulation and demonstration

In a compatible Kautham installation, make the UR3 and Robotiq 85 model available at the robot-model path referenced by the scene XML. Place the supplied obstacle URDFs under `obstacles/battery_task/` in Kautham's model directory so its obstacle references resolve. Open the scene XML to inspect the robot and motion-planning queries. The TAMP configuration links the PDDL files, scene and control mapping relative to the scenario directory. The [Kautham tutorials](https://sir.upc.edu/projects/kautham_tutorials/index.html) describe the simulator and TAMP tools.

The [recorded Kautham demonstration](Videos/Ejecucion_kautham.mp4) shows the simulated sequence. The repository provides this qualitative demonstration and a [saved task file](kautham_scenario/taskfile_battery.xml). It does not report planning-time benchmarks or repeated-trial success rates.

## Contributors

Joel Blanco and Pablo Avilés Pérez.

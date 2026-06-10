# Hi, I'm Shivam Sharma

I build robotics systems at the intersection of **vision-based manipulation**, **classical geometric perception**, and **embodied AI**.

My work focuses on taking robots from pixels to action: RGB-D perception, point cloud processing, pose estimation, grasp synthesis, SLAM, motion planning, and increasingly **Vision-Language-Action (VLA)** style pipelines for more capable robot behavior.

I am especially interested in research projects where we combine:

- classical perception and control as strong, interpretable baselines
- foundation-model perception for robotics
- VLM/VLA methods for manipulation and long-horizon decision making
- simulation-first development with a path toward real robot deployment

## Research Focus

- **Vision-based robotic manipulation**
  From RGB-D observations to grasp execution, with an emphasis on perception-driven pick-and-place.
- **Classical geometric approaches**
  Multi-view geometry, Structure from Motion, point cloud reasoning, plane segmentation, clustering, and visual servoing.
- **Embodied foundation models**
  Exploring how segmentation models, pose estimators, and VLA-style systems can augment or replace hand-engineered robotics pipelines.
- **Robot systems**
  ROS/ROS 2, robosuite, Gazebo, motion planning, navigation, and full-stack robotics experimentation.

## What I Work On

My recent work has centered on **Panda manipulation pipelines** that combine:

- SAM-style segmentation with RGB-D unprojection
- geometry-driven object localization and grasp selection
- point cloud processing with RANSAC, DBSCAN, convex hulls, and PCA
- top-down pick execution in simulation
- comparisons between **classical pipelines** and **foundation-model-based perception**

One current direction I am especially excited about is a **robosuite-based manipulation stack** that benchmarks:

- geometry-only grasp generation from RGB-D and point clouds
- SAM-style segmentation for object-centric perception
- foundation-model pose estimation for manipulation in clutter
- classical baselines versus more general embodied policies

I care a lot about building systems that are not just interesting in theory, but are also **reproducible, inspectable, and useful as research baselines**.

## Pinned / Best Projects

### Vision-Based Manipulation and Perception

- **Geometry-driven grasping and visual servoing**
  [Panda_simulation_vision_based_grasping](https://github.com/shivam15sharmaulp/Panda_simulation_vision_based_grasping)
  Gazebo + Panda simulation work for vision-based grasping and visual servoing, including RANSAC-based perception components.

- **Grasping with shape completion assumptions**
  [Grasping-assuming-symmetry](https://github.com/shivam15sharmaulp/Grasping-assuming-symmetry)
  Point-cloud-centric grasping work focused on completing object structure under symmetry assumptions for manipulation reasoning.

- **Encoderless visual servoing**
  [Visual-servoing-robot](https://github.com/shivam15sharmaulp/Visual-servoing-robot)
  A vision-based manipulation setup for a planar robot, centered on feedback-driven control directly from visual observations.

### Classical Vision, SLAM, and 3D Reconstruction

- **Structure from Motion**
  [SFM](https://github.com/shivam15sharmaulp/SFM)
  An SfM initializer built around feature matching, pose estimation, triangulation, and bundle-adjustment-style optimization for 3D scene recovery.

- **ROS 2 + ORB-SLAM3 integration**
  [ORB_SLAM3_ROS2](https://github.com/shivam15sharmaulp/ORB_SLAM3_ROS2)
  ROS 2 wrapping and deployment work around ORB-SLAM3 for practical SLAM experimentation.

- **Fixed ORB-SLAM3 ROS 2 Humble deployment**
  [Fixed-ORB-SLAM-3-ROS-2-Humble-With-Docker-Image](https://github.com/shivam15sharmaulp/Fixed-ORB-SLAM-3-ROS-2-Humble-With-Docker-Image)
  A deployment-oriented ROS 2 Humble setup with Docker support to make SLAM workflows easier to reproduce.

### Navigation and Robot Planning

- **Social Navigation**
  [Social-Navigation](https://github.com/shivam15sharmaulp/Social-Navigation)
  Comparative work across global and local planners including A*, Dijkstra, lattice planning, DWA, and TEB for dynamic navigation settings.

### Efficient and On-Device Learning

- **On-device deep learning**
  [On-Device-DL](https://github.com/shivam15sharmaulp/On-Device-DL)
  Gesture recognition and efficient inference workflows aimed at resource-constrained deployment.

- **Neural Architecture Search**
  [Neural-Architecture-Search](https://github.com/shivam15sharmaulp/Neural-Architecture-Search)
  Once-For-All based NAS work for efficient models under microcontroller-style compute constraints.

## Current Direction

Right now, I am most excited about research problems that connect:

- **classical manipulation pipelines** and **foundation-model perception**
- **point clouds and geometry** with **language-conditioned decision making**
- **robust robot baselines** with **VLA-style policies**
- **simulation pipelines** with eventual **real-world manipulation**

In practice, that means I am actively exploring systems for:

- RGB-D based pick-and-place
- pose estimation for grasping in clutter
- geometry-first grasp generation
- embodied perception stacks using segmentation and foundation models
- VLA-inspired robot control for manipulation tasks

## Why I'd Be a Strong Research Collaborator

- I enjoy turning research ideas into working prototypes quickly.
- I can work across the full robotics stack: perception, control, planning, and deployment.
- I am comfortable building both **classical baselines** and **learning-based systems**.
- I like projects that require careful experimentation, iteration, and strong technical ownership.

## Looking For

I am actively interested in:

- robotics research collaborations
- vision-based manipulation projects
- embodied AI / VLA research
- research internships, RA roles, and applied robotics projects
- teams working on perception, grasping, SLAM, or robot learning

If you're working on **robot manipulation**, **classical vision for robotics**, **foundation-model perception**, or **Vision-Language-Action systems**, I would be excited to connect.

---

### Technical Areas

`Robotics` `Computer Vision` `Manipulation` `SLAM` `ROS2` `Motion Planning` `Point Clouds` `RGB-D` `Visual Servoing` `Embodied AI` `VLMs` `VLAs`

### Philosophy

I like building research systems that are:

- technically rigorous
- easy to analyze
- grounded in strong baselines
- ready to evolve from classical pipelines to learned embodied agents


<!--
**shivam15sharmaulp/shivam15sharmaulp** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

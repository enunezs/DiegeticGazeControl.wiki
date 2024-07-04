
![](https://github.com/enunezs/DiegeticGazeControl/blob/update-readme/doc/images/DiegeticGazeControlLogo.png)


<a href="https://www.youtube.com/watch?v=hrXuNYLDFds&feature=youtu.be">
  <img src="https://img.shields.io/badge/youtube-d95652.svg?style=flat-square&logo=youtube" alt="youtube" style="height: 20px;">
</a>

[![Docker Image Version (latest semver)](https://img.shields.io/docker/v/enunezs/diegetic_gaze_control/1.0?logo=docker)](https://hub.docker.com/repository/docker/enunezs/diegetic_gaze_control/general)

<p align="center">
<b>Diegetic Gaze Control</b> allows you to interact with printed paper interfaces, the world, and even robots, using only <b>your eye-gaze</b>.
</p>


![](https://github.com/enunezs/DiegeticGazeControl/blob/update-readme/doc/images/DGUI_StartTrim.gif)


<p align="center">
Define and interact with <b>printed interfaces</b> or with <b>everyday objects</b> directly.
</p>

![](https://github.com/enunezs/DiegeticGazeControl/blob/update-readme/doc/images/DGUI_OtherInputsTrim.gif)

Made with:

<p align="center">
  <img src="https://raw.githubusercontent.com/fkromer/awesome-ros2/master/ros_logo.svg?sanitize=true" alt="Description Anim" height="30" style="margin: 0 10px;">
  <img src="https://upload.wikimedia.org/wikipedia/commons/7/70/Docker_logo.png" alt="Description Anim" height="30" style="margin: 0 10px;">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/OpenCV_Logo_with_text.png/487px-OpenCV_Logo_with_text.png" alt="Description Anim" height="40" style="margin: 0 10px;">
</p>

---

The project is detailed in the preprint:

<p align="center">

  <a href="https://arxiv.org/abs/2401.03944">
  Diegetic Graphical User Interfaces and Intuitive Control of Assistive Robots via Eye-gaze
  </a>
</p>

## Why

Our goal is to empower people with disabilities to interact with the world without constraining them to a screen.

- Compared to other approaches, gaze is always kept on the robot. This makes it easier, more intuitive and safer.
- Compared to screens, it does not constrain the user to a specific location.
- Paper interfaces are flexible, cheap, and easy to create and customise.
- No VR illness, no need for a large VR headset.

Our aim is to enable interaction with prepared environments via eye-gaze using ArUco markers. Using the **_Pupil Neon Glasses_**, the user's gaze is detected and used to interact with printed interfaces or everyday items. The **_final output is a `/joy` message_** in ROS2.

![](https://github.com/enunezs/DiegeticGazeControl/blob/humble/doc/images/DGUI_DescriptionTrim.gif)
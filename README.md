# Jacob Celniker

Robotics engineer: M.S. Electrical and Computer Engineering (Dec 2026) and B.S. Mechatronics Engineering, CSU Chico.
I build complete robots from hardware design to inference optimization with 3D-printed mechanics, wiring and PCBs to embedded firmware, real-time Linux, ROS 2, perception and learned control.

<p align="center">
  <img src="https://github.com/jtzelnik/realtime_gimbal_tracker/raw/main/docs/media/tracker_vid_small.gif" width="43%" alt="Pan/tilt gimbal tracking a target">
  <img src="https://github.com/jtzelnik/realtime_gimbal_tracker/raw/main/docs/media/tracker_rviz_small.gif" width="54%" alt="The same gimbal visualized in RViz">
</p>
<p align="center">
  <img src="https://github.com/jtzelnik/RL_inv_pendulum/raw/main/docs/media/pendulum_small.gif" width="42%" alt="DQN controlling the physical cart-pendulum">
  <img src="https://github.com/jtzelnik/HOPEJr_ros2_control/raw/main/docs/media/arm_small.gif" width="56%" alt="HOPEJr arm under gamepad teleop">
</p>

## Projects

| Project | What it does | Stack |
|---|---|---|
| [realtime_gimbal_tracker](https://github.com/jtzelnik/realtime_gimbal_tracker) | Pan/tilt robot that detects, tracks and aims a laser at a moving target; 14 µs worst-case latency on an isolated PREEMPT_RT core | C++, ROS 2, TensorRT, Jetson Orin Nano |
| [RL_inv_pendulum](https://github.com/jtzelnik/RL_inv_pendulum) | DQN trained directly on a physical cart-pendulum: swings up from rest and holds near upright | C++ on Raspberry Pi 4, PyTorch, ZeroMQ |
| [HOPEJr_ros2_control](https://github.com/jtzelnik/HOPEJr_ros2_control) | 23-joint humanoid arm and hand under ros2_control, with MoveIt 2 planning and gamepad teleop | C++, ROS 2, MoveIt 2 |
| [cpp_rt_template](https://github.com/jtzelnik/cpp_rt_template) | Starting point for periodic real-time loops on Linux | C++20, PREEMPT_RT |

## Smaller builds

<p align="center">
  <img src="https://github.com/jtzelnik/jtzelnik/raw/main/media/boat.gif" height="300" alt="3D-printed RC paddlewheel pontoon boat">
  <img src="https://github.com/jtzelnik/jtzelnik/raw/main/media/pcb.jpeg" height="300" alt="16-channel Hall-sensor joint-position PCB">
</p>

- **Pontoon boat:** 3D-printed RC paddlewheel boat; a brushed motor and ESC drive the paddlewheel through a gear stage and a belt-and-sprocket stage.
- **Joint-position sensor PCB:** USB-C board, designed in KiCad, that reads 16 diametric magnets over Hall sensors through a multiplexer, op-amp buffer and level shifter into an ESP32 ADC.

## Papers

- [A Survey: Advancements Towards Real-Time in Linux-Based Systems Using ROS 2](https://github.com/jtzelnik/jtzelnik/blob/main/Celniker_Real-Time_ROS2.pdf) (2026)
- [BugleNet: Convolutional Neural Network for Efficient Garbage Type Image Classification](https://github.com/jtzelnik/jtzelnik/blob/main/Celniker_Image_Classification.pdf) (2025)

## Contact

jcelniker@gmail.com

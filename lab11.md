---
layout: page
title: Lab 11
description: >-
    PID Control, Visualization, and Parameter Tuning.
mathjax: true
nav_exclude: true
---

# Lab 11
{:.no_toc}

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Overview

Welcome to Lab 11, the **final lab** of CS 6983! In Lab 10, you built the shared control loop foundations: reference state selection (`BaseController.get_reference_index`) and Frenet-frame error computation (`compute_position_in_frame`).

In this lab, you will complete the control stack by implementing a **PD (PID) feedback controller**, visualizing how your MuSHR car tracks reference paths in RViz and PlotJuggler, and tuning the controller gains $K_p$ and $K_d$ to achieve accurate path tracking.

As a reminder, Labs 10 and 11 share the common architecture described in the [Lab 10 Code Overview]({{ site.baseurl }}/lab10#code-overview).

## Getting Started

Make sure you are in your project workspace, have pulled any updates from `skeleton main`, and built the workspace:

```bash
$ cd ~/mushr_ws/src/mushr478
$ git pull skeleton main
$ cd ..
$ catkin build
$ source ~/mushr_ws/devel/setup.bash
```

If the build succeeds and you can run `roscd control`, you’re ready to start! Please ask on the course discussion board or reach out to course staff if you run into any issues at this point.

---

## Q1: PID (PD) Controller

The proportional-integral-derivative (PID) controller is a feedback control mechanism that is simple to implement and widely used. It is often defined as:

$$
u(t) = -\left( K_p e(t) + K_i \int_0^t e(t') \, dt' + K_d \frac{d e(t)}{dt} \right)
$$

where $K_p$, $K_i$, and $K_d$ are all non-negative coefficients for the proportional, integral, and derivative terms of the error $e(t)$ at time $t$. In this lab, we will implement a **PD controller**, which drops the integral term ($K_i = 0$).

**Requirement:** Implement the PD control law in `PIDController.get_control` (`src/control/pid.py`, marked `# BEGIN QUESTION 2.1` in the starter code) for $e(t) = e_{\text{ct}}$.

*   The `error` argument is the result of `get_error` (which calls your `compute_position_in_frame` from Lab 10): a two-element NumPy array $[e_{\text{at}}, e_{\text{ct}}]$.
*   The returned control should be a two-element NumPy array $[v, \delta]$, where $v$ is copied directly from the reference velocity and $\delta$ is the steering angle computed by the PD control law.
*   **Hint:** Recall from lecture that the derivative of the cross-track error can be written analytically as:

$$
\frac{d e_{\text{ct}}}{dt} = v \sin(\theta - \theta_{\text{ref}})
$$

> **HINT:** Inside `PIDController.get_control`, the gains are stored on `self.kp` and `self.kd`. Remember that `pose` has format `[x, y, theta]` and `reference_xytv` has format `[x_ref, y_ref, theta_ref, v_ref]`, while `error` is `[e_at, e_ct]`. Make sure you return a 1D NumPy array of shape `(2,)` containing `[v, delta]`.
{: .post-it }

#### Testing PID Control

You can verify your implementation on the provided unit test suite by running:
```bash
python3 $(rospack find control)/test/pid.py
```
*(or `python3 test/pid.py` from within the `control` directory)*

After completing Q1, expect your code to pass all four unit tests in `test/pid.py` (`test_get_error`, `test_get_control_p`, `test_get_control_d`, and `test_get_control_pd`).

---

## Q2: Visualizing and Tuning Your PD Controller

The PD controller is governed by the gains $K_p$ and $K_d$. We have provided some initial values in `control/config/parameters.yaml` (note that $K_i = 0$ since our implementation is a PD controller). It is up to you to tune $K_p$ and $K_d$ in `control/config/parameters.yaml` to achieve good path tracking performance.

[This Wikipedia article](https://en.wikipedia.org/wiki/PID_controller#Manual_tuning) describes a principled approach to finding robust PID gains[^1]. You may also find [this blog post](https://www.a1k0n.net/2018/11/13/fast-line-following.html) useful: the notation is somewhat different, but it describes several tracking controllers and lets you use sliders to build intuition for how each gain affects the controller.

### Controller Visualization Tools

To evaluate and visualize your controller with reference paths, you will launch the simulator and controller across a few terminals.

Open one terminal and start the simulator:
```bash
$ roslaunch cse478 teleop.launch teleop:=false
```

In another terminal, launch the PID/PD controller:
```bash
$ roslaunch control controller.launch type:=pid
```

In a third terminal, open RViz to see the controller node's visualization data:
```bash
$ rosrun rviz rviz -d $(rospack find control)/config/control.rviz
```

Finally, in a fourth terminal, send a reference path to the controller. The available path names are: `line`, `circle`, `left-turn`, `right-turn`, `wave`, and `saw`. (`saw` is a challenging path, so don't worry if your controller cannot track it very well.)
```bash
$ rosrun control path_sender line
```

In the RViz window, you should see a visualization of the reference path you selected, as well as how the MuSHR car moves according to your PD controller. Here is a snapshot of the staff solution PD controller tracking the default `wave` path. To test the robustness of your controller, you can also vary the parameters of the paths and the initial state of the car (learn more about the path parameterizations by running `path_sender` with the `-h` flag).

![Figure 1: The MuSHR car tracking the default wave path with the staff PD controller.]({{ site.baseurl }}/assets/lab11-assets/pid_wave.png)

While tuning your controller, it can also be helpful to see a plot of its output over time. We have included a configuration for [PlotJuggler](https://github.com/facontidavide/PlotJuggler), a time series visualization tool that lets you see the error and controls calculated by the controller in real time. Run the following command to start it:
```bash
$ roslaunch control plotjuggler.launch
```

When PlotJuggler starts up, you will have to answer two questions fairly quickly so that it starts while the path is still being tracked. Click yes when it asks "Start the previously used streaming plugin? ROS Topic Subscriber" and select all the ROS topics that it asks about (`Ctrl-A`). If you see a warning about "Can't find one or more curves.", just close PlotJuggler and start again. Once PlotJuggler has been completely initialized, you can issue more paths and see the plots in real time! When a path is complete, press the pause button on the left. You might see something similar to the figure below. (To see the full path, you may want to increase the default value of "Buffer" to 30 in PlotJuggler.)

![Figure 2: The MuSHR car tracking the default saw path, as seen through PlotJuggler.]({{ site.baseurl }}/assets/lab11-assets/plotjuggler_pid_saw.png)

If PlotJuggler is not already installed on your virtual machine, you can install it with:
```bash
$ sudo apt install ros-noetic-plotjuggler-ros
```

### Evaluating Tracking Performance

After tuning your gains $K_p$ and $K_d$ in `control/config/parameters.yaml`, evaluate your implementation on the reference paths (`line`, `left_turn`, `right_turn`, `circle`, and `wave`) with the following test. Your tuned controller is expected to track each path within a specified error threshold:

```bash
$ rostest control controller_performance.test type:=pid
```

*(Tip: you can also pass `rviz:=true` to watch the performance test run live in RViz!)*

---

## 📝 Write-up

Create a **new file** `control/writeup/lab11.md`. **List the names and Northeastern emails** of students in your lab group at the top, and answer the following questions:

1. **Effect of $K_p$:** What tradeoffs did varying the $K_p$ gain have on your PD controller's performance?
2. **Tuning Process & Final Gains:** Describe the tuning process for your PD controller and justify your final gains $K_p, K_d$ (saved in `control/config/parameters.yaml`).

Please also include controller plots for three reference paths (`circle`, `left-turn`, and `wave`) in the `control/writeup/` directory (you may submit **either an image of PlotJuggler or a screenshot of RViz** after each path has completed):

3. `pid_circle.png`: Controller plot for the `circle` reference path.
4. `pid_left.png`: Controller plot for the `left-turn` reference path.
5. `pid_wave.png`: Controller plot for the `wave` reference path.

---

## 🔥 Grading Breakdown

**Total Lab Points:** 100

*   **Q1 (Unit Tests):** 40 points if `python3 $(rospack find control)/test/pid.py` passes (10 points per test, 4 tests, all or nothing per test).
*   **Q2 (Tracking Performance Test):** 30 points if `rostest control controller_performance.test type:=pid` passes (6 points per path test, 5 tests, all or nothing per test).
*   **Write-Up (Questions & Analysis):** 15 points (5 points for $K_p$ tradeoffs, 10 points for your tuning process and justification of final gains).
*   **Write-Up (Plots):** 15 points (5 points per plot: `pid_circle.png`, `pid_left.png`, and `pid_wave.png`).

---

## 🚀 Submission

When you are finished with the lab, **make sure** to commit all your changes (including your tuned `control/config/parameters.yaml`, your code in `control/src/control/pid.py`, and your write-up and plots in `control/writeup/`) and push them to your private GitHub repository.

Use the Git tag `submit-lab11` to signal completion:

```bash
$ cd ~/mushr_ws/src/mushr478
$ git tag submit-lab11
$ git push origin main submit-lab11
```

### Re-submitting

If you need to make changes after you have already submitted (and before the deadline), you can re-submit by deleting the old tag and creating a new one:

```bash
# Delete the tag locally
$ git tag -d submit-lab11
# Delete the tag on GitHub
$ git push origin :refs/tags/submit-lab11
# Create and push the new tag
$ git tag submit-lab11
$ git push origin submit-lab11
```

**CONGRATULATIONS!!** You have completed Lab 11 and finished the **very last lab** of Computational Robotics!! Over the semester you built the entire **Sense, Plan, Act** autonomy stack from scratch: a Particle Filter for localization, PRM and LazySP for motion planning, and a PD feedback controller to actually drive the car. Be proud of what you built, and good luck on the Final Exam! 🎉🏎️💨

---

[^1]: Note that this approach is designed to tune $K_i$ as well, so it may not perform quite as well when only given $K_p$ and $K_d$ to tune.

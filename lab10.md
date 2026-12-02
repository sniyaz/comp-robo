---
layout: page
title: Lab 10
description: >-
    Reference State Selection and Error Computation.
mathjax: true
nav_exclude: true
---

# Lab 10
{:.no_toc}

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

![A MuSHR car that has deviated from a pre-planned path tries to correct its course.]({{ site.baseurl }}/assets/lab10-assets/act.svg){: style="width: 60%;" }

## Overview

Welcome to Lab 10! Now that we have finished motion planning (Labs 7 through 9), we move on to the final stage of the robotics stack: **feedback control**.

In Labs 10 and 11, you will build a fundamental path tracking control algorithm: a **PD (PID) controller**[^1]. To accurately track desired reference paths, you will implement the core feedback control loop and then tune the parameters that govern its behavior, gaining intuition for the strengths and tradeoffs of feedback control.

In **this lab (Lab 10)**, you will implement the shared building blocks of the control loop:
1. **Reference state selection** (`BaseController.get_reference_index`), which chooses a target lookahead state along the reference path.
2. **Frenet frame error computation** (`compute_position_in_frame`), which expresses the robot's position error in the reference state's Frenet frame (giving longitudinal / along-track and lateral / cross-track error).

In **Lab 11**, you will build directly on these components to implement and tune the PD control law itself.

## Getting Started

The control code for CS 6983 lives in the `control` subdirectory. Make sure you are in your project workspace, have pulled any updates from `skeleton main`, and built the workspace:

```bash
$ cd ~/mushr_ws/src/mushr478
$ git pull skeleton main
$ cd ..
$ catkin build
$ source ~/mushr_ws/devel/setup.bash
```

If the build succeeds and you can run `roscd control`, you’re ready to start! Please ask on the course discussion board or reach out to course staff if you run into any issues at this point.

## Code Overview

Labs 10 and 11 share a common codebase to handle the components of path-tracking feedback control. We provide a full walkthrough here, though please note that not all of these components will be implemented in **this** lab (you will complete the PD controller in Lab 11).

We decompose the problem of computing the robot’s actions into two components: motion planning and control. A motion planning algorithm generates an ideal **reference path**, while a feedback controller uses the robot’s current state (e.g. from the `localization` package) to follow this reference path. You implemented motion planning algorithms in Labs 7 through 9; in Labs 10 and 11, we will use a series of pre-programmed paths so we can focus specifically on control.

We’ve provided a `BaseController` class in `src/control/controller.py`. The `PIDController` class you will complete in Lab 11 (`src/control/pid.py`) extends this base class. *(You may also notice other controller subclasses in the repository, such as Pure Pursuit and MPC; in CS 6983, we will only implement through the PD/PID controller.)*

The `ControlROS` class in `src/control/control_ros.py` provides a ROS interface to the controller classes. `ControlROS` provides a [ROS service](http://wiki.ros.org/Services) defined by `FollowPath.srv`. This service accepts a request (consisting of a [`nav_msgs/Path`](http://docs.ros.org/en/noetic/api/nav_msgs/html/msg/Path.html) and desired speed) and asks the controller to track the geometric path at that speed. While the controller is tracking the path, `ControlROS` also publishes to several visualization topics.

The control loop is implemented in `BaseController`. `BaseController.get_reference_index` selects a reference state from the path. Each subclass implements controller-specific logic in the `get_error` and `get_control` methods. In order to operate at the desired control rate[^2], your implementations of these methods must be efficient. Try to vectorize where you can!

The reference paths being tracked by your controller have reference velocities, and are represented as NumPy arrays of shape `(L, 4)`. Paths with velocity information are named `path_xytv`, while paths without velocity information are named `path_xyt`[^3]. Similarly, a reference state with velocity information is named `reference_xytv`.

The control vectors returned by `get_control` contain both velocity and steering angle. In Labs 10 and 11, the velocity is copied directly from the reference velocity, and the commanded steering angle will come from your PD (PID) control logic (which you will implement in Lab 11).

> **NOTE:** Unlike in lecture (where discrete motion plans only contain $(x, y, \theta)$), the discrete paths passed to your controller (`path_xytv`) also include a velocity dimension $(x, y, \theta, v)$ that `ControlROS` adds to ramp speed up and down. Everything you learned in lecture still applies: Q1 only uses $(x, y)$, Q2 only uses $(x, y, \theta)$, and in Lab 11 your PD controller just copies $v$ directly into the output while computing the steering angle from the lecture control law.
{: .post-it }

---

## Q1: Reference State Selection

**Requirement:** Implement the `BaseController.get_reference_index` method in `src/control/controller.py` (marked `# BEGIN Lab 10, Q1` in the starter code) to select a reference state from the path that is about `distance_lookahead` from the current robot state.

This reference state will be used as the target state for your controller. To avoid selecting a reference state that would take the robot backwards, you should first compute the closest waypoint on the path and only consider states on the path that come after this closest waypoint.

To compute a reference state that is some lookahead distance away, we recommend first finding the state on the path that is closest to the current vehicle state. Then, step along the path's waypoints and select the index of the first state that is greater than the lookahead distance from the current state. (You can also look back one index to see which state is closer to the desired lookahead distance.) If no such state exists, you can simply return the final state (`len(path_xytv) - 1`).

> **HINT:** Remember that `pose` is `[x, y, heading]` and `path_xytv` has shape `(L, 4)` with columns `[x, y, theta, v]`, so the 2D positions are `pose[:2]` and `path_xytv[:, :2]`. Try computing the distances from the current state to all waypoints in one vectorized NumPy call — `np.argmin` will give you the index of the closest waypoint right away!
{: .post-it }

> **EDGE CASE (End of Path):** When the robot is near the goal $q_g$, its lookahead circle of radius $\ell$ may extend *past* the end of the path — meaning **no** remaining waypoint ahead of the closest state has distance greater than `distance_lookahead`. In that case, simply return the index of the final waypoint (`len(path_xytv) - 1`, which is already provided as the fallback return at the bottom of `get_reference_index`).
{: .post-it }

#### Testing Reference State Selection

You can verify your implementation on the provided test suite by running:
```bash
python3 $(rospack find control)/test/controller.py
```
*(or `python3 test/controller.py` from within the `control` directory)*

Your code should pass all three test cases starting with `test_get_reference_index` (`test_get_reference_index_on_path`, `test_get_reference_index_near_path`, and `test_get_reference_index_near_dense_path`).

> ### 🛑 EXPECTED FAILING TEST AFTER Q1 🛑
>
> After finishing Q1, you **WILL still have 1 failing test** when running `test/controller.py`: `test_compute_position_in_frame` will fail with `NotImplementedError` because it tests **Q2** (`compute_position_in_frame`). If all three `test_get_reference_index_*` tests pass (3 of 4 total), you can move on to Q2.
{: .post-it }

---

## Q2: Error Computation

**Requirement:** Implement the `compute_position_in_frame` function in `src/control/controller.py` (marked `# BEGIN Lab 10, Q2` in the starter code).

You may find the **Frenet Frame** slides from lecture (or the formula below) useful. This function will be used by your PD (PID) controller (`PIDController.get_error` in `src/control/pid.py` is already implemented to call `compute_position_in_frame(pose, reference_xytv[:3])`): it transforms the robot's current position $(x, y)$ into the **Frenet frame** defined by the reference state $(x_{\text{ref}}, y_{\text{ref}}, \theta_{\text{ref}})$. Because the origin of this Frenet frame is the reference state itself, **the robot's position in the Frenet frame IS the 2D position error**, decomposed into the **longitudinal (along-track) error** $e_{\text{at}}$ and the **lateral (cross-track) error** $e_{\text{ct}}$, returned as a two-element NumPy array $[e_x, e_y]$.

#### Computing Position in a New Coordinate Frame (Frenet Frame)

Let $\mathbf{p} = (x, y)$ be the position that we want to express in a new coordinate frame $F$ defined by the state $(x_F, y_F, \theta_F)$. For our PD controller, $F$ is the **Frenet frame** at the reference state $(x_{\text{ref}}, y_{\text{ref}}, \theta_{\text{ref}})$, so ${^F}\mathbf{p}$ gives the position error $[e_{\text{at}}, e_{\text{ct}}]^\top$ directly:

$$
\begin{align}
{^F}\mathbf{p}
&= R(-\theta_F) \left( \begin{bmatrix} x \\ y \end{bmatrix} - \begin{bmatrix} x_F \\ y_F \end{bmatrix} \right) \\
&= \begin{bmatrix} \cos \theta_F & \sin \theta_F \\ -\sin \theta_F & \cos \theta_F \end{bmatrix} \left( \begin{bmatrix} x \\ y \end{bmatrix} - \begin{bmatrix} x_F \\ y_F \end{bmatrix} \right)
\end{align}
$$

> **NOTE:** Both inputs `p` and `frame` are 3-element vehicle states `[x, y, heading]`, while `compute_position_in_frame` returns only the **2-element** position vector `[e_x, e_y]` (shape `(2,)`, corresponding to the first two rows $e_{\text{at}}$ and $e_{\text{ct}}$ of the Frenet frame error equation from lecture). Heading error $\theta_e$ is **not** included in this return value. Your PD controller in Lab 11 will compute heading error separately when computing the derivative term.
{: .post-it }

#### Testing Error Computation

After completing Q1 and Q2, run the test suite again:
```bash
python3 $(rospack find control)/test/controller.py
```
*(or `python3 test/controller.py` from within the `control` directory)*

Expect your code to pass **all** test cases in `test/controller.py` (including `test_compute_position_in_frame`). *(As a bonus check, `test_get_error` in `test/pid.py` should now pass as well, though the remaining tests in `test/pid.py` are for Lab 11!)*

---

## 📝 Write-up

Create a **new file** `control/writeup/lab10.md`. **List the names and Northeastern emails** of students in your lab group at the top, and answer the following questions:

1. **Reference State Selection & Lookahead:** In Q1, why do we first find the closest waypoint on the path and only search *ahead* of it, rather than simply picking the waypoint on the entire path whose distance to the robot is closest to `distance_lookahead`? Additionally, what issues might arise if the lookahead distance $\ell$ is too small or too large?
2. **Reference-Frame Error Representation:** In Q2, why do we transform the robot's position into the reference state's Frenet coordinate frame (producing along-track error $e_{\text{at}}$ and cross-track error $e_{\text{ct}}$) instead of just subtracting global coordinates $(x - x_{\text{ref}}, y - y_{\text{ref}})$?

---

## 🔥 Grading Breakdown

**Total Lab Points:** 100

*   **Q1:** 45 points if `python3 $(rospack find control)/test/controller.py` passes all `test_get_reference_index_*` tests (15 points per test, all or nothing per test).
*   **Q2:** 35 points if `python3 $(rospack find control)/test/controller.py` passes `test_compute_position_in_frame`.
*   **Write-Up:** 20 points (10 points per question).

---

## 🚀 Submission

When you are finished with the lab, **make sure** to commit all your changes and push them to your private GitHub repository.

Use the Git tag `submit-lab10` to signal completion:

```bash
$ cd ~/mushr_ws/src/mushr478
$ git tag submit-lab10
$ git push origin main submit-lab10
```

### Re-submitting

If you need to make changes after you have already submitted (and before the deadline), you can re-submit by deleting the old tag and creating a new one:

```bash
# Delete the tag locally
$ git tag -d submit-lab10
# Delete the tag on GitHub
$ git push origin :refs/tags/submit-lab10
# Create and push the new tag
$ git tag submit-lab10
$ git push origin submit-lab10
```

**Congratulations!** You've completed Lab 10! Next week in Lab 11, you'll put these pieces to work by implementing and tuning your PD controller! 🏎️💨

---

[^1]: The control methods covered in this module have been used in the [DARPA Grand Challenge](http://robots.stanford.edu/papers/thrun.stanley05.pdf) and [DARPA Urban Challenge](https://www.ri.cmu.edu/pub_files/pub4/urmson_christopher_2008_1/urmson_christopher_2008_1.pdf) among many other scenarios.
[^2]: Our PID/PD implementation operates at ~50 Hz.
[^3]: A `path_xyt` is a converted `nav_msgs/Path` message, represented as a NumPy array of shape `(L, 3)`. `ControlROS` adds velocity information to create `path_xytv` before sending that to your controller.

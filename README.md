# OpenBridge

**English** | [简体中文](./README.zh-CN.md)

**OpenBridge** is the open-source ecosystem developed by Zeroth Robotics. Its hardware platform is **Zeroth Bridge** (小桥, *Xiaoqiao*), a compact humanoid robot.

This repository introduces the robot and points you to the hardware designs, software tools, and training projects.

**Document version** V1.0  
**Model** Zeroth Bridge (小桥)

## Repositories

<table width="100%">
  <thead>
    <tr>
      <th width="150">Area</th>
      <th width="260">Repository</th>
      <th>What you'll find</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap="nowrap">1. Product</td>
      <td><a href="https://github.com/ZerothRobot/openbridge">openbridge</a></td>
      <td>Robot overview and a guide to the OpenBridge repositories</td>
    </tr>
    <tr>
      <td nowrap="nowrap">2. Hardware</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Hardware-Hub">OpenBridge-Hardware-Hub</a></td>
      <td>Hardware documentation and STEP models of mechanical components</td>
    </tr>
    <tr>
      <td nowrap="nowrap">3. Software</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Software-Hub">OpenBridge-Software-Hub</a></td>
      <td>Release notes, system images for upgrades and flashing, device utilities, over-the-air (OTA) updates, and the PICO APK</td>
    </tr>
    <tr>
      <td nowrap="nowrap">4. SDK</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-SDK-Hub">OpenBridge-SDK-Hub</a></td>
      <td>Zeroth Bridge SDK, integration guides, and sample code</td>
    </tr>
    <tr>
      <td nowrap="nowrap">5. Training</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Training-Hub">OpenBridge-Training-Hub</a></td>
      <td>Training project for the walking demo and simulation-to-simulation (sim-to-sim) validation</td>
    </tr>
  </tbody>
</table>

---

## Product Overview

<p align="center">
  <img src="images/1.1-product-overview.jpg" alt="Zeroth Bridge humanoid robot" width="560" />
</p>

Zeroth Robotics brings together the OpenBridge developer community and the Zeroth Bridge robot. OpenBridge is the first fully open-source ecosystem for developers working on embodied AI. It aims to make the robot easy to use so people around the world can build, share, and improve robot skills together.

- **Platform** — A common hardware platform makes it easier to develop robotics applications and create new skills.
- **Tools and resources** — Developers, hobbyists, and hardware partners can use the same development tools, share training resources, and find skills in the community marketplace.
- **Community** — Contributors can publish their own skills and techniques, adapt existing work, and share improvements with others.

Zeroth Bridge is designed for demonstrations, education, teleoperation, and handling small objects. It runs quietly and is light enough to carry with one hand. Its compact, lightweight design helps reduce the risk of injury to people and damage to furniture. You can use the robot at home without a dedicated robotics lab.

---

## Exterior

<p align="center">
  <img src="images/2.1-appearance.png" alt="Full view of Zeroth Bridge" width="48%" />
</p>

---

## Specifications

| Measurement | Value | Notes |
| --- | --- | --- |
| Overall height | 88 cm | Suited to demonstrations, education, teleoperation, and handling small objects. |
| Shoulder height | 72 cm | Suited to low tables, children's desks, and tasks near the floor. Standard kitchen counters are too high for precise manipulation. |
| Hip height | 46 cm | Affects the center of mass during walking, fall height, and safety test limits. The low stance helps the robot feel approachable. |
| Leg length | Approx. 46 cm | Segment lengths affect cable routing, enclosure design, and component placement. Their vertical projection affects standing height and gait. |
| Arm length | 31.5 cm (including the fist) | The short arms suit motion demonstrations and teleoperation tests. Their compact profile fits naturally into a home setting. |
| Shoulder width | 22 cm | The shoulder spacing gives the arms room to move while maintaining clearance to prevent self-collisions. |
| Total mass | 13 kg(Including Battery) | The lightweight design supports dynamic movements. |

---

## Degrees of Freedom

Zeroth Bridge has **21 degrees of freedom (DoF)** across the arms (4 each, 8 total), waist (1), and legs (6 each, 12 total). The table shows one arm, the waist, and one leg.

<table width="90%">
  <thead>
    <tr>
      <th width="150" align="center">Body part</th>
      <th width="320" align="center">Joint</th>
      <th width="120" align="right">DoF</th>
      <th width="190" align="right">Torque per axis</th>
    </tr>
  </thead>
  <tbody>
    <tr><td rowspan="2" align="center" valign="middle">One arm</td><td>Shoulder</td><td align="right">3</td><td align="right">10 N·m</td></tr>
    <tr><td>Elbow</td><td align="right">1</td><td align="right">10 N·m</td></tr>
    <tr><td align="center" valign="middle">Waist</td><td>Waist</td><td align="right">1</td><td align="right">25 N·m</td></tr>
    <tr><td rowspan="4" align="center" valign="middle">One leg</td><td rowspan="2" valign="middle">Hip</td><td align="right">1</td><td align="right">55 N·m</td></tr>
    <tr><td align="right">2</td><td align="right">25 N·m</td></tr>
    <tr><td>Knee</td><td align="right">1</td><td align="right">55 N·m</td></tr>
    <tr><td>Ankle</td><td align="right">2</td><td align="right">25 N·m</td></tr>
  </tbody>
</table>

---

## Current Capabilities

| Item | Current Capabilities |
| --- | --- |
| Maximum Forward Speed | 0.6 m/s |
| Maximum Backward Speed | 0.3 m/s |
| Maximum Lateral Speed | 0.3 m/s |
| Maximum Yaw Rate | 0.78 rad/s |
| Payload Support | Supports mounting additional equipment on the robot body |
| Applications | Demonstrations, education, teleoperation, and small-object interaction, as well as motion demonstrations and development validation |
| Reliably Executed Motions | Standing, walking, back handsprings, and simple dance routines |
| Teleoperation Modes | Basic remote control and VR-based motion following |

> **Notes:**
> - All listed speeds are theoretical maximum values. Actual performance may vary depending on the payload and operating environment.
> - Lateral velocity commands must be issued independently and cannot be combined with other velocity commands.

**Wireless connectivity**  
The controller and VR equipment connect via Bluetooth. The system transmits data over Wi-Fi. You can operate the robot from another location when both ends have stable network connections.

**Sensors and feedback**  
The standard configuration includes an inertial measurement unit (IMU) and feedback from the motors. The robot has interfaces for a LiDAR sensor and a camera, but neither comes installed.

---

## Mechanical Structure

Zeroth Bridge is a compact humanoid with a slender frame. It stands 88 cm tall and weighs 13 kg. See the [specifications](#specifications) for the full set of dimensions.

<p align="center">
  <img src="images/4.1-structure.png" alt="Mechanical structure of Zeroth Bridge" width="640" />
</p>

---

## Getting Started

OpenBridge is fully open source. There are no restricted tiers for SDK or API access.

1. Read the [product overview](#product-overview), then use the [repository guide](#repositories) to find the resources you need.
2. Visit the [hardware repository](https://github.com/ZerothRobot/OpenBridge-Hardware-Hub) for hardware documentation and STEP files.
3. Before developing software or upgrading the robot, read the release notes for your target version in the [software repository](https://github.com/ZerothRobot/OpenBridge-Software-Hub). Download the SDK, tools, software images, OTA package, or Pico APK as needed.
4. To train a walking policy or validate it in another simulator, start with the walking demo in the [training repository](https://github.com/ZerothRobot/OpenBridge-Training-Hub).

The robot includes interfaces for third-party hardware. You can customize its appearance, build your own add-ons, and share or reuse skills in the community.

Each repository records release notes in `CHANGELOG.md`.

---

## Roadmap

We will continue to improve the open-source code and documentation, update the illustrations, and publish more engineering details.

---

**License**　[Apache-2.0](LICENSE)

> **Safety**　If you build or modify the robot, assess the risks of operating it near people and of performing fast, dynamic movements.

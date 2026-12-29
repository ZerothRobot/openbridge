# OpenBridge

**简体中文** | [English](./README.md)

**OpenBridge** 是元点机器人的开源生态。机器人本体为**小桥（Zeroth Bridge）**。

本仓库为产品整体介绍，包含小桥的基础介绍、开源仓库介绍等。

**文档版本** V1.0  
**适用机型** 小桥 / Zeroth Bridge

## 仓库介绍

<table width="100%">
  <thead>
    <tr>
      <th width="150">类别</th>
      <th width="260">仓库</th>
      <th>主要内容</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td nowrap="nowrap">1. 产品介绍</td>
      <td><a href="https://github.com/ZerothRobot/openbridge">openbridge</a></td>
      <td>基础介绍、仓库介绍</td>
    </tr>
    <tr>
      <td nowrap="nowrap">2. 硬件仓库</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Hardware-Hub">OpenBridge-Hardware-Hub</a></td>
      <td>硬件介绍文档、结构件 STEP 文件</td>
    </tr>
    <tr>
      <td nowrap="nowrap">3. 软件仓库</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Software-Hub">OpenBridge-Software-Hub</a></td>
      <td>软件版本与发布说明（Release Notes）、升级镜像、刷机镜像、配套工具、OTA 更新和 PICO 应用安装包（APK）</td>
    </tr>
    <tr>
      <td nowrap="nowrap">4. SDK 仓库</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-SDK-Hub">OpenBridge-SDK-Hub</a></td>
      <td>小桥软件开发工具包（SDK）、接入指南与示例代码</td>
    </tr>
    <tr>
      <td nowrap="nowrap">5. 训练工程</td>
      <td><a href="https://github.com/ZerothRobot/OpenBridge-Training-Hub">OpenBridge-Training-Hub</a></td>
      <td>行走 Demo 的训练工程、Sim to Sim 仿真验证</td>
    </tr>
  </tbody>
</table>

---

## 产品概述

<p align="center">
  <img src="images/1.1-product-overview.jpg" alt="Zeroth Bridge 小桥机器人" width="560" />
</p>

开源体系由 OpenBridge 开发者生态和硬件本体 Zeroth Bridge「小桥」两部分构成。品牌主体为元点机器人。

OpenBridge 是首个面向具身智能领域开发者的全开源生态，旨在基于最好用的具身本体，打造开放协作的开发者平台，支持全球创作者共建、共享、共创机器人能力。

- **平台属性**　机器人创新协作平台，核心价值是降低具身机器人开发与技能创作的门槛，而非构建封闭的技术壁垒。
- **核心载体**　提供统一开发工具、共享训练资源与技能广场，为开发者、爱好者、硬件合作伙伴提供标准化的协作底座。
- **社区理念**　鼓励机器人技能与技术方案在社区内自由分享、复用迭代，让参与者彼此促进、共同成长，以群体共创推动行业整体进步。

Zeroth Bridge「小桥」面向展示、教育、遥操及小物体交互，也适配家庭部署。小桥单手可拎取，低噪、轻量化，对家具和人员的潜在伤害更低，无需实验室级场地。

OpenBridge 支撑开发者、爱好者与硬件合作伙伴在统一底座上完成技能创作、训练资源共享与社区协作。

---

## 整机外观

<p align="center">
  <img src="images/2.1-appearance.png" alt="Zeroth Bridge 整机外观（图 1）" width="48%" />
</p>

---

## 整机规格

| 项目 | 规格 | 说明 |
| --- | --- | --- |
| 整机高度 | 88 cm | 适合展示、教育、遥操和小物体交互 |
| 肩膀高度 | 72 cm | 适合在低台面、儿童桌和地面附近展示动作 |
| 髋部高度 | 46 cm | 决定步态质心、摔倒高度和安全测试边界，也更容易给人平等、可靠的助手感 |
| 腿部长度 | 约 46 cm | 结构段长度影响布线、外壳与机械堆叠，Z 向投影长度影响站立高度和步态 |
| 手臂长度 | 31.5 cm（含拳头） | 短臂动作展示与遥操验证平台，视觉上融入家居，无压迫感 |
| 肩宽 | 22 cm | 在保留自碰撞避让空间的同时，减少对手臂工作空间的占用 |
| 整机质量 | 13 kg（含电池） | 轻量化 |

---

## 自由度配置

小桥整机共有 **21 个自由度**，其中双臂共 8 个（每侧 4 个），腰部 1 个，双腿共 12 个（每侧 6 个）。下表按单侧列出手臂和腿部的关节配置，腰部单列。

<table width="90%">
  <thead>
    <tr>
      <th width="150" align="center">身体部位</th>
      <th width="320" align="center">名称</th>
      <th width="120" align="right">自由度</th>
      <th width="190" align="right">单轴扭矩</th>
    </tr>
  </thead>
  <tbody>
    <tr><td rowspan="2" align="center" valign="middle">单臂</td><td>肩关节</td><td align="right">3</td><td align="right">10 N·m</td></tr>
    <tr><td>肘关节</td><td align="right">1</td><td align="right">10 N·m</td></tr>
    <tr><td align="center" valign="middle">腰部</td><td>腰关节</td><td align="right">1</td><td align="right">25 N·m</td></tr>
    <tr><td rowspan="4" align="center" valign="middle">单腿</td><td rowspan="2" valign="middle">髋关节</td><td align="right">1</td><td align="right">55 N·m</td></tr>
    <tr><td align="right">2</td><td align="right">25 N·m</td></tr>
    <tr><td>膝关节</td><td align="right">1</td><td align="right">55 N·m</td></tr>
    <tr><td>踝关节</td><td align="right">2</td><td align="right">25 N·m</td></tr>
  </tbody>
</table>

---

## 当前能力

| 项目 | 当前能力 |
| --- | --- |
| 最大前进速度 | 0.6 m/s |
| 最大后退速度 | 0.3 m/s |
| 最大横向平移速度 | 0.3 m/s |
| 最大转身角速度 | 0.78 rad/s |
| 负载能力 | 支持在机器人本体上加装设备 |
| 作业任务 | 支持展示、教育、遥操作及小物体交互，可用于动作演示与开发验证 |
| 已稳定实现的动作 | 站立、行走、后手翻、低难度舞蹈 |
| 遥操作方式 | 基础遥控、VR 跟随 |

> **说明：**
> - 以上运动速度均为理论最大值，实际表现可能因负载及运行环境而异。
> - 横向平移指令需独立下发，不支持与其他速度指令同时下发。

**无线连接**　手柄与 VR 设备通过蓝牙连接，业务数据通过 Wi-Fi 传输。

**传感器与反馈**　极客版本标配 IMU 与电机内部反馈，不搭载激光雷达或摄像头，已预留相关硬件接口。

---

## 机械结构

小桥采用小型人形设计，机身苗条，整机高度为 88 cm，质量为 13 kg。关键尺寸与质量以整机规格表为准。

<p align="center">
  <img src="images/structure_zh.png" alt="Zeroth Bridge 机身结构" width="640" />
</p>

---

## 开源怎么用

OpenBridge 全面开源，不另设受限级别的 SDK 或 API。

1. 从本仓库的[产品概述](#产品概述)了解小桥，按[仓库介绍](#仓库介绍)查找开发资料。
2. 查看硬件说明或下载结构件 STEP 文件，请前往[硬件仓库](https://github.com/ZerothRobot/OpenBridge-Hardware-Hub)。
3. 开发或升级软件时，先在[软件仓库](https://github.com/ZerothRobot/OpenBridge-Software-Hub)查看对应版本的发布说明，再按需获取 SDK、工具包、软件镜像、OTA 或 Pico APK。
4. 训练行走策略或进行 Sim to Sim 验证，请前往[训练工程](https://github.com/ZerothRobot/OpenBridge-Training-Hub)查看行走 Demo。

欢迎在社区内分享与复用技能。小桥已预留硬件接口，支持 DIY、外观改造与第三方硬件接入。

各仓库用 `CHANGELOG.md` 记录每一版的发布说明（Release Notes）。

---

## 后续计划

持续完善开源代码、文档、图片、工程细节。

---

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE) 文件。

> **安全提示**　自制或改装整机时，请自行评估近人使用与高动态动作的风险。

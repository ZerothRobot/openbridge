# OpenBridge

元点机器人开源生态。机器人本体 = 小桥 = Zeroth Bridge。

本仓库为**产品整体介绍**，包含小桥的基础介绍、仓库介绍和第一个 Demo。

文档版本：V1.0  
适用机型：小桥 / Zeroth Bridge

## 仓库介绍

| 目录 | 仓库 | 主要内容 |
| --- | --- | --- |
| 1. 产品介绍 | OpenBridge（本仓库） | [基础介绍](#产品概述)、仓库介绍、[第一个 Demo](#第一个-demo) |
| 2. 硬件仓库 | [OpenBridge-Hardware-Hub](https://github.com/Zeroth-OpenBridge/OpenBridge-Hardware-Hub) | 硬件介绍文档、结构件 STEP 文件 |
| 3. 软件仓库 | [OpenBridge-Software-Hub](https://github.com/Zeroth-OpenBridge/OpenBridge-Software-Hub) | 软件版本与发布说明（Release Notes）、升级镜像、刷机镜像、工具包、SDK、OTA、Pico APK |
| 4. 训练工程 | [OpenBridge-Training-Hub](https://github.com/Zeroth-OpenBridge/OpenBridge-Training-Hub) | 行走 Demo 的训练工程、Sim to Sim 仿真验证 |

---

## 产品概述

<p align="center">
  <img src="images/1.1-product-overview.jpg" alt="Zeroth Bridge 小桥机器人" width="560" />
</p>

开源体系由两部分构成：OpenBridge 开发者生态，以及硬件本体 Zeroth Bridge「小桥」。品牌主体为元点机器人。

OpenBridge 是首个面向具身智能领域开发者的全开源生态，旨在基于最好用的具身本体，打造开放协作的开发者平台，支持全球创作者共建、共享、共创机器人能力。

- 平台属性：机器人创新协作平台，核心价值是降低具身机器人开发与技能创作的门槛，而非构建封闭的技术壁垒。
- 核心载体：提供统一开发工具、共享训练资源与 Skill Hub 技能广场，为开发者、爱好者、硬件合作伙伴提供标准化的协作底座。
- 社区理念：鼓励机器人技能与技术方案在社区内自由分享、复用迭代，让参与者彼此促进、共同成长，以群体共创推动行业整体进步。

Zeroth Bridge「小桥」面向展示、教育、遥操及小物体交互，也适配家庭部署：单手可拎取，低噪、轻量化，对家具和人员的潜在伤害更低，无需实验室级场地。OpenBridge 支撑开发者、爱好者与硬件合作伙伴在统一底座上完成技能创作、训练资源共享与社区协作。

---

## 整机外观与结构

<p align="center">
  <img src="images/2.1-appearance.png" alt="Zeroth Bridge 整机外观" width="48%" />
  <img src="images/2.1-appearance-alt.png" alt="Zeroth Bridge 整机外观" width="60%" />
</p>

---

## 整机规格

| 核心参数 | 参数需求 | 说明 |
| --- | --- | --- |
| 整机高度 | 85 cm | 适合展示、教育、遥操和小物体交互 |
| 肩膀高度 | 73 cm | 适合低台面、儿童桌、地面附近动作展示，不适合成人厨房台面精细操作 |
| 髋 / 基座高度 | 50 cm | 决定步态质心、摔倒高度和安全测试边界；更易形成平等、可靠的工具或助手感 |
| 腿部长度 | 约 50 cm | 结构段长度影响布线、外壳与机械堆叠；Z 向投影长度影响站立高度和步态 |
| 手臂长度 | 30–40 cm，带二指夹爪 | 当前更接近短臂动作展示 / 遥操验证平台；视觉上融入家居，无压迫感 |
| 肩宽 | 关节中心距离 13 cm | 在不牺牲自碰撞空间的情况下控制肩宽，减少手臂工作空间侵占 |
| 整机质量 | 13 kg | 轻量化、高动态 |

---

## 自由度配置

<table>
  <thead>
    <tr><th>身体部位</th><th>名称</th><th>自由度</th><th>峰值力矩</th></tr>
  </thead>
  <tbody>
    <tr><td rowspan="4" align="center" valign="middle">手臂</td><td>肩部上下</td><td>1</td><td>10 N·m</td></tr>
    <tr><td>肩部前后</td><td>1</td><td>10 N·m</td></tr>
    <tr><td>肩部内外</td><td>1</td><td>10 N·m</td></tr>
    <tr><td>肘部上下</td><td>1</td><td>10 N·m</td></tr>
    <tr><td align="center">腰部</td><td>腰部旋转</td><td>1</td><td>25 N·m</td></tr>
    <tr><td rowspan="4" align="center" valign="middle">腿部</td><td>髋关节</td><td>1</td><td>55 N·m</td></tr>
    <tr><td>大腿</td><td>2</td><td>25 N·m</td></tr>
    <tr><td>膝盖</td><td>1</td><td>55 N·m</td></tr>
    <tr><td>踝关节</td><td>2</td><td>25 N·m</td></tr>
  </tbody>
</table>

---

## 运动与作业能力

- 行走 / 运动速度：0.2 m/s
- 负载能力：本体上可进行加装
- 作业任务：展示、教育、遥操和小物体交互；可覆盖动作演示与开发验证
- 当前已稳定：站立、行走、后手翻、低难度舞蹈与蒙古舞

遥操作含基础遥控、VR 上半身跟随、WBC 全身同步三类。全链路无线：手柄与 VR 经蓝牙连接，业务传输依托 WiFi，两端网络稳定即可跨地域控制。当前版本标配为 IMU 与电机内部反馈，不搭载激光雷达、摄像头；相关硬件接口已预留。

---

## 机械本体整体结构设计

小型人形，机身苗条。关键尺寸与质量以整机规格表为准（85 cm / 13 kg）。胸壳为 TPU 软质材料。

<p align="center">
  <img src="images/4.1-structure.png" alt="Zeroth Bridge body structure" width="640" />
</p>

硬件介绍文档与结构件 STEP 文件见[硬件仓库](https://github.com/Zeroth-OpenBridge/OpenBridge-Hardware-Hub)。

---

## 开源怎么用

区别于只开放部分软件的半开源，OpenBridge 为全面开源：无额外限制级 SDK / API。

1. 从本仓库的[产品概述](#产品概述)了解小桥，按[仓库介绍](#仓库介绍)查找开发资料。
2. 查看硬件说明或下载结构件 STEP 文件，请前往[硬件仓库](https://github.com/Zeroth-OpenBridge/OpenBridge-Hardware-Hub)。
3. 开发或升级软件时，先在[软件仓库](https://github.com/Zeroth-OpenBridge/OpenBridge-Software-Hub)查看对应版本的发布说明，再按需获取 SDK、工具包、软件镜像、OTA 或 Pico APK。
4. 训练行走策略或进行 Sim to Sim 验证，请前往[训练工程](https://github.com/Zeroth-OpenBridge/OpenBridge-Training-Hub)查看行走 Demo。

鼓励在社区内分享与复用技能；硬件接口已预留，支持 DIY、外观改造与第三方硬件接入。

各仓库用 `CHANGELOG.md` 记录每一版的发布说明（Release Notes）。

---

## 第一个 Demo

示例代码、运行环境、操作步骤和预期结果待补充。

---

## 后续计划

持续完善开发工具、共享训练资源与 Skill Hub。图片、工程细节与尚未放入仓库的资料后续补齐。

许可证为 [GNU 通用公共许可证 v3.0（GPL-3.0）](LICENSE)。自制或改装整机请自行评估近人使用与高动态动作风险。

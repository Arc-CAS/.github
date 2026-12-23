<p align="center">
<img src="profile/arc-192.png" width="96px">
</p>

### **<p align="center">Arc-CAS Calculator</p>**

<p align="center"> ❤️ Algebraic Systems · 代数计算 &emsp;|&emsp; Natural Notation · 自然书写 &emsp;| &emsp; User-Friendly · 快速上手 ❤️ </p>

---

Arc-CAS 是一个跨平台的轻量级 CAS 计算器软件。其目标是打造**人机交互友好、适合大众使用**的 CAS 计算工具。<br> _Arc-CAS is a cross-platform CAS (Computer Algebra System) calculator. Its goal is to provide a CAS tool with a **user-friendly interface** that is **accessible to the general public**._

**_Online Calculator · 在线体验：[https://calculator.fritia.online/](https://calculator.fritia.online/)_**

<p align="center">
<img src="profile/banner.png">
</p>

### 🎖️ 功能特性

- 软件支持 CAS 计算 (函数求导、不定积分、因式分解……)、2D 函数绘图、数据统计等功能，直接引入成熟计算库以保障计算准确性。
- 软件支持通过**自然书写**所见即所得地输入表达式，还设计了 “引导” 输入模式 (可自由选择是否开启)，方便不了解 CAS 语法的用户使用。
- 软件具有 **计算器模拟器** 和 **大屏 APP** 两种操作界面。用户可以像使用真正的计算器或 APP 那样使用本软件。

### 🧵 仓库分支

软件具有 **标准** 和 **Lite** 两个分支，使用不同的代数计算引擎：
| 仓库名 | 代码仓库地址 | CAS 计算引擎 | 适配 |
| - | - | - | - |
| Arc-CAS | [https://github.com/Arc-CAS/Arc-CAS](https://github.com/Arc-CAS/Arc-CAS) | **SymPy+mpmath** | PC/移动端等 (高性能) |
| Arc-CAS-Lite | [https://github.com/Arc-CAS/Arc-CAS-Lite](https://github.com/Arc-CAS/Arc-CAS-Lite) | **Giac/Xcas** | STM32 嵌入式设备 (轻量级) |

外围操作界面 UI 通用，并与计算固件完全分离，仅用于在不同平台上通过 WASM 加载固件。这允许开发者根据自己使用的平台，自行构建适宜的外围 UI 或硬件设备 (自然书写等必要 UI 已经包含在计算固件内)。

**注意**：预设的外围 UI 预计会带来**相对较高的资源开销**。如果计划在性能有限的设备上运行计算软件，建议使用 **Arc Lite** 分支固件，并参考代码仓库的文档，根据实际需要重构外围 UI 或定制硬件设备。

### ♥️ 鸣谢
Arc-CAS 依旧处于原始开发阶段，不保证稳定或准确性。欢迎大家试用/测试本软件，并进行 BUG 反馈 ~

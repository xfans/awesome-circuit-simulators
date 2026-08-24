# 电路模拟器推荐清单

面向儿童、学生、创客、教师和工程师的电路模拟器精选列表。

> 最后核对日期：**2026 年 8 月 24 日**。功能和价格可能变化，请以各产品官网为准。

[English](README.md) · [贡献指南](CONTRIBUTING.md)

## 快速选择

| 需求 | 推荐工具 |
|---|---|
| 用可视化拼接元件搭建第一个电路 | [Circuit for Kids](https://circuitforkids.com/zh/simulator) |
| 教电压、电流、串联和并联 | [PhET 电路构建套件](https://phet.colorado.edu/zh_CN/simulations/circuit-construction-kit-dc) |
| 模拟 Arduino 或 ESP32 | [Wokwi](https://wokwi.com/) |
| 快速观察模拟电路和电流动画 | [CircuitJS1 / Falstad](https://www.falstad.com/circuit/circuitjs.html) |
| 在线学习数字逻辑 | [CircuitVerse](https://circuitverse.org/) |
| 进行专业 SPICE 分析 | [KiCad](https://www.kicad.org/discover/spice/)、[Qucs-S](https://qucs-s-help.readthedocs.io/) 或 [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) |

## 儿童与入门

### Circuit for Kids

- **适合：** 儿童、家庭和第一次接触电子电路的学习者
- **特点：** 使用电池、LED、开关、电机、蜂鸣器、麦克风和三极管等可视化拼接元件；包含教程、电路图和在线模拟器
- **平台：** 浏览器；支持中文和英文
- **价格：** 免费
- **链接：** [中文模拟器](https://circuitforkids.com/zh/simulator) · [英文模拟器](https://circuitforkids.com/simulator) · [电路项目](https://circuitforkids.com/zh/)
- **披露：** Circuit for Kids 由本清单维护者开发和维护

### PhET Circuit Construction Kit: DC

- **适合：** 课堂教学、欧姆定律、串并联、电流和电压测量
- **特点：** 可切换实物与原理图视图，显示电流，并提供虚拟电流表和电压表
- **平台：** 浏览器、Chromebook、平板
- **价格：** 免费
- **链接：** [打开中文版](https://phet.colorado.edu/zh_CN/simulations/circuit-construction-kit-dc)

### Tinkercad Circuits

- **适合：** 面包板接线、Arduino 入门和课堂项目
- **特点：** 在 3D 工作区中结合虚拟面包板、电子元件、Arduino 代码和基础仿真
- **平台：** 浏览器，需要账号
- **价格：** 免费
- **链接：** [Tinkercad Circuits](https://www.tinkercad.com/circuits)

## 在线通用模拟器

| 工具 | 最适合 | 平台 | 费用与开源状态 |
|---|---|---|---|
| [CircuitJS1 / Falstad](https://www.falstad.com/circuit/circuitjs.html) | 模拟/数字电路、电流动画、示波器 | 浏览器 | 免费，[开源](https://github.com/sharpie7/circuitjs1) |
| [EveryCircuit](https://everycircuit.com/) | 触控友好的动态电路与公开案例 | 网页、Android、iOS | 免费版有限制，完整版付费 |
| [CircuitLab](https://www.circuitlab.com/) | 在线原理图、直流/交流/瞬态分析 | 浏览器 | 免费沙盒，完整功能付费 |
| [OpenCircuits](https://opencircuits.io/) | 在线数字逻辑实验 | 浏览器 | 免费，[开源](https://github.com/OpenCircuits/OpenCircuits) |

## 微控制器

### Wokwi

- **适合：** Arduino、ESP32、STM32、Raspberry Pi Pico 和嵌入式代码实验
- **特点：** 在浏览器中运行微控制器固件并模拟传感器、显示器及其他外设，支持分享和虚拟逻辑分析仪
- **平台：** 浏览器，也提供 IDE 集成
- **价格：** 免费套餐和付费套餐
- **链接：** [Wokwi](https://wokwi.com/) · [文档](https://docs.wokwi.com/)

## 数字逻辑

| 工具 | 最适合 | 平台 | 费用与开源状态 |
|---|---|---|---|
| [CircuitVerse](https://circuitverse.org/) | 在线数字逻辑、真值表、状态机和计算机组成 | 浏览器 | 免费，[开源](https://github.com/CircuitVerse/CircuitVerse) |
| [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) | 数字逻辑教学、CPU/数据通路和 FPGA 课程 | Windows、macOS、Linux | 免费开源（GPL-3.0） |
| [Digital](https://github.com/hneemann/Digital) | 数字逻辑、测试用例、状态机和大型逻辑设计 | Windows、macOS、Linux | 免费开源 |

## 工程与 SPICE 工具

| 工具 | 最适合 | 平台 | 费用与开源状态 |
|---|---|---|---|
| [KiCad](https://www.kicad.org/discover/spice/) | 从 ngspice 仿真走向真实 PCB 设计 | Windows、macOS、Linux | 免费开源 |
| [Qucs-S](https://qucs-s-help.readthedocs.io/) | 图形化模拟、混合信号和 RF 仿真 | Windows、macOS、Linux、FreeBSD | 免费，[开源](https://github.com/ra3xdh/qucs_s) |
| [LTspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) | 模拟电路、电源和详细 SPICE 分析 | Windows、macOS | 免费使用，闭源 |

## 如何选择

- **儿童或第一次学习：** 选择元件少、视觉直观并带引导案例的工具。
- **课堂概念教学：** 选择能显示仪表、电流方向和串并联关系的工具。
- **微控制器：** 确认模拟器能执行真实固件，并支持目标开发板和外设。
- **数字逻辑：** 使用事件驱动的逻辑模拟器，而不是模拟 SPICE 工具。
- **模拟电路：** 使用 SPICE，并确认工具支持需要的器件模型与分析类型。
- **PCB 工作流：** 选择与原理图和 PCB 布局集成的工具。

## 收录标准

工具应当具有可访问的官网或仍在维护的代码仓库，能够真正进行交互式电路仿真，面向明确的学习或工程用途，并且其价格和许可证描述可被核实。

本清单不接受付费排名。商业产品和维护者自己的项目必须披露。失效、长期废弃、描述误导或以链接推广为主要目的的条目可能被移除。

## 参与贡献

欢迎补充工具和纠正信息。提交 Issue 或 Pull Request 前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

清单内容使用 [CC0 1.0](LICENSE) 发布。产品名称和商标属于各自所有者。

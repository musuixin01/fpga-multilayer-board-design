# Cyclone IV FPGA 四层最小系统板

> 基于 Altera Cyclone IV `EP4CE6E22C8N` 的 FPGA 最小系统硬件设计，完成从器件选型、原理图设计、元件与封装库建设，到四层 PCB 布局布线及 DRC 检查的完整 EDA 流程。

![FPGA](https://img.shields.io/badge/FPGA-Cyclone%20IV-1f6feb)
![EDA](https://img.shields.io/badge/EDA-Altium%20Designer-ff9d00)
![PCB](https://img.shields.io/badge/PCB-4--Layer-2ea44f)
![DRC](https://img.shields.io/badge/DRC-0%20Violations-brightgreen)

<p align="center">
  <img src="docs/images/pcb-layout.png" alt="Cyclone IV FPGA 四层板 PCB 布局布线图" width="900">
</p>

## 项目概述

本项目面向 FPGA 教学、数字逻辑验证及外设扩展场景，构建了一块可独立供电、下载和启动的 Cyclone IV 最小系统板。板卡集成 FPGA 所需的多路电源、时钟、复位、JTAG 下载、EPCS4 掉电配置、按键与 LED，并通过双排接口引出大量 I/O，可连接显示、通信、传感器和控制类外设。

项目重点不只是“画出一块板”，而是按硬件产品开发流程组织工程文件、设计库、源文件、检查报告与可恢复备份，形成可继续迭代的 Altium Designer 工程。

## 核心参数

- 主控器件：Altera Cyclone IV `EP4CE6E22C8N`
- PCB 层叠：四层板，`Top Signal / GND / Power / Bottom Signal`
- 供电入口：USB Type-C 5 V 供电及板载电源开关
- 核心电源：3.3 V、2.5 V、1.2 V 三路 LDO
- 系统时钟：50 MHz 有源晶振
- 配置方式：JTAG 在线下载 + EPCS4 上电自动加载
- 人机交互：4 个用户按键、4 个用户 LED、复位按键和电源指示灯
- 扩展能力：上下两组 `2 × 24` 双排针，引出 FPGA I/O 与电源
- 设计工具：Altium Designer 20
- 设计检查：已有 DRC 报告为 `0` 个警告、`0` 个规则违规

> USB Type-C 接口当前用于供电，数据线未接入 FPGA，不作为 USB 通信接口使用。

## 系统架构

<p align="center">
  <img src="docs/images/system-overview.svg" alt="Cyclone IV FPGA 最小系统板电源、配置、时钟与扩展接口架构图" width="100%">
</p>

<sub>功能结构图用于快速理解板卡组成；PCB 布局图和完整原理图仍是硬件细节核对的依据。</sub>


```mermaid
flowchart LR
    USB[USB Type-C 5 V] --> SW[电源开关]
    SW --> P33[3.3 V LDO]
    SW --> P25[2.5 V LDO]
    SW --> P12[1.2 V LDO]
    P33 --> FPGA[Cyclone IV FPGA]
    P25 --> FPGA
    P12 --> FPGA
    CLK[50 MHz 时钟] --> FPGA
    RST[上电/按键复位] --> FPGA
    JTAG[JTAG 下载接口] --> FPGA
    FLASH[EPCS4 配置 Flash] <--> FPGA
    KEY[4 路用户按键] --> FPGA
    FPGA --> LED[4 路用户 LED]
    FPGA <--> IO[双排扩展 I/O]
```

## 工程亮点

### 1. FPGA 多电源域设计

围绕 FPGA 核心电压、I/O 电压和辅助电压需求，设计 3.3 V、2.5 V、1.2 V 电源轨，并配置就近去耦电容，为各 Bank 与核心供电提供基础的电源完整性保障。

### 2. 完整下载与启动链路

同时提供 JTAG 调试下载接口和 EPCS4 配置存储器。开发阶段可通过 JTAG 快速迭代，完成配置后可由 Flash 在上电时自动加载 FPGA 程序。

### 3. 四层 PCB 布局布线

采用信号层、完整地平面、电源层和底层信号的四层结构。围绕 FPGA 中心布局电源、时钟、配置与交互模块，并将扩展 I/O 分布在板卡上下两侧，兼顾信号回流路径和后续接线便利性。

### 4. 可复用的工程资产

仓库包含 Altium 工程、原理图、PCB、原理图库、封装库、DRC 报告和分类后的最新历史备份，便于后续修改、复查与恢复。

## 原理图

原理图覆盖电源输入、电源指示、三路稳压、时钟、复位、JTAG、EPCS4、用户 LED、用户按键、FPGA Bank、电源引脚及扩展排针。

[查看或下载完整原理图 PDF](PCB_SYN/SYN.pdf)

<p align="center">
  <img src="docs/images/schematic.png" alt="Cyclone IV FPGA 最小系统完整原理图" width="1000">
</p>

## 验证情况

- 已完成：原理图设计、PCB 布局布线、元件库与封装库整理
- 已完成：Altium DRC 检查，报告记录为 0 个警告、0 个规则违规
- 已归档：项目方案、原理图 PDF、DRC 输出及每类设计文件的最新历史备份
- 待补充：Gerber、BOM、坐标文件等生产资料的最终版本
- 待验证：PCB 打样、焊接、上电波形及 FPGA 程序实板测试

DRC 通过只能证明当前设计满足已配置的规则，并不能替代制板、焊接和实物电气验证。

## 仓库结构

```text
.
├── PCB_SYN/
│   ├── PCB_SYN.PrjPcb       # Altium PCB 工程
│   ├── SYN.SchDoc           # 原理图源文件
│   ├── SYN.pdf              # 原理图 PDF
│   ├── SYN.PcbDoc           # PCB 源文件
│   ├── SYN.SchLib           # 原理图库
│   ├── SYN.PcbLib           # PCB 封装库
│   ├── SchLibYuSuMask.SchLib
│   └── Project Outputs for PCB_SYN/  # DRC 等已有输出
├── backups/latest/          # 每类设计文件最新的一份历史备份
└── docs/
    ├── FPGA-multilayer-board-project-proposal.pdf
    └── images/              # README 预览图
```

## 打开工程

1. 使用 Altium Designer 20 或兼容版本打开 `PCB_SYN/PCB_SYN.PrjPcb`。
2. 确认原理图、PCB、原理图库和封装库均已加载。
3. 修改设计后重新执行 ERC/DRC。
4. 投产前重新核对层叠、阻抗、封装、BOM、Gerber 和坐标文件，并完成实物验证。

## 简历项目描述

**Cyclone IV FPGA 四层最小系统板｜硬件设计**

- 基于 Altium Designer 独立完成 Cyclone IV `EP4CE6E22C8N` 最小系统板设计，覆盖需求拆解、器件选型、原理图、元件/封装库及四层 PCB 布局布线。
- 设计 3.3 V、2.5 V、1.2 V 多路电源，集成 50 MHz 时钟、复位、JTAG、EPCS4 掉电配置、按键、LED 与双排扩展 I/O，形成完整的 FPGA 启动与调试链路。
- 完成设计规则检查并获得 0 警告、0 规则违规结果；规范归档工程源文件、检查报告和最新历史备份，提升项目的可维护性与可恢复性。

## 项目资料

- [项目方案 PDF](docs/FPGA-multilayer-board-project-proposal.pdf)
- [完整原理图 PDF](PCB_SYN/SYN.pdf)
- [最新历史备份说明](backups/latest/README.md)

# 基于 FPGA 的多层板卡硬件设计

本项目是一个使用 Altium Designer 完成的 FPGA 最小系统多层 PCB 实训工程。设计围绕 Altera Cyclone IV 系列 FPGA `EP4CE6E22C8N` 展开，覆盖原理图设计、元件库与封装库建设、PCB 布局布线和设计规则检查等硬件开发流程。

## 主要功能

- FPGA 主控：Altera Cyclone IV `EP4CE6E22C8N`
- 电源：核心电压、I/O 电压与辅助电压
- 时钟：50 MHz 有源晶振
- 复位：上电自动复位与手动按键复位
- 配置与下载：JTAG 接口和 EPCS4 配置存储器
- 人机接口：LED 状态指示、独立按键和电源开关
- 扩展接口：双排针引出 FPGA I/O，便于后续功能扩展
- PCB：多层板布局布线与 DRC 检查

## 当前设计检查

仓库内现有 DRC 报告记录为 `0` 个警告、`0` 个规则违规。该结果对应报告生成时的设计版本；后续修改 PCB 后应重新运行检查。

## 设计预览

### 原理图

电源、时钟、复位、JTAG、Flash、LED、按键、扩展排针及 FPGA 各 Bank 的完整连接如下。可在仓库中[下载完整原理图 PDF](PCB_SYN/SYN.pdf)。

![FPGA 最小系统原理图](docs/images/schematic.png)

### PCB 布局布线图

![FPGA 多层板 PCB 布局布线图](docs/images/pcb-layout.png)

## 仓库结构

```text
.
├── PCB_SYN/
│   ├── PCB_SYN.PrjPcb       # Altium PCB 工程
│   ├── SYN.SchDoc           # 原理图
│   ├── SYN.pdf              # 原理图 PDF
│   ├── SYN.PcbDoc           # PCB 设计
│   ├── SYN.SchLib           # 原理图库
│   ├── SYN.PcbLib           # PCB 封装库
│   ├── SchLibYuSuMask.SchLib
│   └── Project Outputs for PCB_SYN/  # DRC 等输出
├── backups/latest/          # 每类设计文件最新的一份历史备份
└── docs/
    ├── FPGA-multilayer-board-project-proposal.pdf
    └── images/              # README 使用的原理图与 PCB 预览图
```

## 使用方法

1. 使用 Altium Designer 20 或兼容版本打开 `PCB_SYN/PCB_SYN.PrjPcb`。
2. 在工程面板中检查原理图、原理图库、封装库和 PCB 文档是否加载完整。
3. 修改设计后重新执行 ERC/DRC，并按需导出 Gerber、BOM 和坐标文件。

## 项目资料

- [项目方案 PDF](docs/FPGA-multilayer-board-project-proposal.pdf)

## 说明

仓库保留核心设计源文件、已有的项目输出，以及每类设计文件最新的一份历史备份。其余 Altium 自动历史版本及操作日志已通过 `.gitignore` 排除，以控制仓库体积。

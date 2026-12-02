# GitHub 领域日报 · 2026-12-03

生成时间：2026-12-03 07:35（北京时间）。数据拉取开始于 2026-12-03 07:35:13（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-03（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-11-26 及之后有推送、总 star > 3。轮换页 `page = (当年第 337 天 mod 4) + 1 = 2`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [jingyaogong/minimind](https://github.com/jingyaogong/minimind) 让人用自己的显卡从零训一个大约 64M 的小模型；总 star 74790，24 小时新增 star 557。这是今日热度里唯一命中领域的仓库。
2. [simplexai-labs/linger](https://github.com/simplexai-labs/linger) 在自己的电脑上跑一个私人代理，模型和记忆留在本机；总 star 5874，没有 24 小时新增数据。这是近 30 天新项目里星数最高的命中仓库。
3. [bve/OpenOSC](https://github.com/bve/OpenOSC) 给 ZT703S 和 ZT706S 手持示波表换上开源固件，同一台仪器做示波器、万用表和信号发生器；总 star 775，没有 24 小时新增数据。这是近 30 天新项目里嵌入式星数最高的命中仓库。

## A. 今日热度

Trending 页面解析到 16 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 1 条。

嵌入式、功率器件、电力电子电源、自动控制在这 16 条里都没有命中。

### AI

- [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
  - 说明：把大模型的训练过程拆到个人显卡上能跑完，用来看懂预训练、微调和对齐。README 写主线最小版本大约 64M，并用 PyTorch 从零实现整条训练链路。同一段注明「2 小时」是监督微调阶段在单张 NVIDIA 3090 上跑完 1 个 epoch 的实测，「3 块钱」是这段时间的租卡费用。搜索描述里的 LLM 计入 AI。
  - 领域：AI
  - 总 star：74790
  - 24 小时新增 star：557

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言有英语、简体中文、俄语、西班牙语和乌克兰语。`vendor/` 里写明 STM32CubeH7 与 LVGL 9.6.0，并写有一个可选的 ESP32-C3 配套，用来做 Wi-Fi 和蓝牙 SCPI；搜索话题没有 esp32。烧录步骤不写入正文。话题含 embedded、stm32 与 firmware。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：775
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和三款小游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；VirusTotal 徽章写的是 v2.0.2，正文另有一节 “New in v2.0.0”。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 esp32 与 esp32-s3。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：260
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机。README 写固件是 ESP-IDF v5.5 加 LVGL，手刷示例路径里写的是 `esp-idf-v5.5.1`；屏是 4.3 英寸 B 款、800×480 电容触摸，只连 2.4 GHz Wi-Fi。Windows 上的配套程序负责把电脑数据送过来，时钟和天气在电脑关机后仍由板子自己显示。README 的目录里还有 Codex、Antigravity、GitHub 贡献图，以及 Plex 或 Jellyfin。描述里的 Claude Code 不是 llm，不跨到 AI。话题为空，靠描述里的 ESP32 计入。烧录步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：195
- [PopaSpinka/PopkaStudio](https://github.com/PopaSpinka/PopkaStudio)
  - 说明：在浏览器里给 ESP32 的表和屏设计界面，预览用的是板子自己的代码编译成的 WebAssembly，按下 Load 才会把刚好包含这些界面的固件写到板子上。搜索描述写的就是在浏览器里设计表盘，并在真表上一次看到结果。README 列出的板子包括 1.75 英寸圆表、7 英寸 ESP32-P4 屏（标成 2.0 新增）、4 英寸方屏，以及 2.06 英寸矩形 AMOLED 表（标成 2.8 新增）；社区板有 3.5 英寸 WT32-SC01 Plus，并把 GUITION 的 4 英寸方屏标成 2.9 新增。Windows 支持标成 2.8 新增，语音助手的点阵表情标成 2.7 新增。同一段写按下 Load 之后，板子上的固件以每秒 60 帧运行。话题含 embedded、esp32 与 esp32-s3；`embedded-ui` 按词边界计入 embedded。烧录步骤不写入正文。`created_at` 为 `2026-11-05T20:36:25Z`。
  - 领域：嵌入式 Embedded
  - 总 star：191
- [elitehomeznoida20-blip/dma-firmware-customization](https://github.com/elitehomeznoida20-blip/dma-firmware-customization)
  - 说明：仓库自称是一份给安全研究用的硬件混淆指南，对象是 PCIe DMA 固件。搜索描述是 “Hardware Obfuscation Guide: PCIe DMA Firmware Customization for Security Research”，README 标题是 “DMA Firmware Customization Framework for Windows”。正文不写配置、构建和改写步骤。话题含 embedded 与 esp32，仓库名含 firmware，因此归入嵌入式；README 全文没有 ESP32，不把话题里的 esp32 写成这块板的主控。话题里同时有 adc、battery-monitor、hub75、oled 等和这份说明对不上的标签，也有 xilinx-vivado。`created_at` 为 `2026-11-26T21:01:17Z`。
  - 领域：嵌入式 Embedded
  - 总 star：165
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：4959。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，对话不必按次送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡上跑。图注写这个模型的 2-bit 文件是 39 GB；常用专家留在 12 GB 显卡上，有时用到的放在 64 GB 内存，很少用到的放在固态硬盘。速度表里 RTX 3060（12 GB）那一格是 45.5 token/s，同一行 RTX 5090（32 GB）是 179。2026 年 11 月的更新另写 PolyStrata v0.2.20-poly.6 加上 Inkling 2 Mini，8 GB 笔记本显卡最高 53 token/s，12 GB 的 RTX 3060 是 68 token/s，RTX 5090 是 196 token/s。这些数字是 README 的说法，不是本次实测。话题 `local-llm` 按词边界计入 llm。话题里的 mcp 不是本次 AI 关键词，不另计。`created_at` 为 `2026-11-10T03:50:38Z`。
  - 领域：AI
  - 总 star：5874
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编做大模型推理和训练，不靠 C 运行库，让人在没有常规机器学习栈的时候也能把一个小模型跑起来。搜索描述仍写三件东西的体积是 12 KB、22 KB、32 KB，并写全部是纯汇编、零 C。README 表格现在有七行（00 到 06）。和这三件对应的是 01、02、03：Qwen3-0.6B 推理 33,248 B，可启动的裸机系统 39,188 B，Mini-GPT 训练器 33,872 B，这三行的技术栈都写纯 x86-64 NASM。第 00 行是 528 KB 的 EFI。第 04 行的技术栈写的是 NASM 加零 libc 的 C。00 与 04 到 06 不展开。话题含 llm 与 transformer，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：4959
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把已经在用的编程代理接成一个做游戏的工作室，从一个想法走到能玩的小游戏，并带一批可以改的模板。搜索描述写 100 个以上可 remix 的游戏、20 个以上编程代理。README 写的是 25 个内置可玩模板、22 个本地代理，英雄图的替代文字也是这两个数；本次读到的 README 里没有 “100+”。徽章要求 Node.js 22.18 及以上，正文写 CI 钉在 Node.js 26.11.1。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。安装命令不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：4924
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个编程代理在 GitHub 的免费运行器上各管一台手机模拟器，并行点开同一个应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个测试员、20 台不同的手机。README 写每个测试员是一个 Claude Code 代理，配一台 iOS 模拟器或 Android 模拟器，并按人设使用应用；公开仓库的运行器不另收费，模型费用在它列出的那些运行里大约是每台手机 0.15 到 0.55 美元。演示应用故意放了 11 个问题，README 写其中一次 4 个测试员找出 9 个，这 4 个的模型费用是 0.87 美元。这些是 README 的数字，不是本次实测。话题含 llm 与 ai-agents。运行命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：3210

### 功率器件 Power Devices

本日无新项目。`total_count=5`，5 条全部返回。规则留下的那条是文献工具，话题 `sic` 不是碳化硅。详见数据源状态。

### 电力电子电源 Power Supply

本日无新项目。返回的 5 条里，名称或描述撞上 `llc` 的两条是网站域名和公司后缀，其余三条的 `dc` 也不是 `dc-dc`。详见数据源状态。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：从不断进来的彩色画面里估计相机位姿、内参、深度和置信度，用来做可以一直往前算的在线重建，而不是先把整段视频收齐再算。搜索描述写的是 LingBot-Map 2.0 的可再巩固流式三维重建。README 写本仓库给出的是技术报告里不带 GCR 的那一版，按因果的在线流式训练。同一页的表 2 把序列平均、Sim(3) 对齐后的绝对轨迹误差写成：KITTI 上这一版 17.56 米，上一版 24.07 米；VBR 上 17.01 米对 31.12 米；Oxford Spires 上 6.17 米对 8.25 米。这些是技术报告里的数字，不是本次实测。许可证徽章是 CC BY-NC 4.0，arXiv 徽章写的是 2611.36099。新闻写 2026-11-30 在 Hugging Face Spaces 上线了交互演示。话题含 slam。话题 `3d-vision` 不等于 computer-vision，不跨到 AI。安装命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：637
- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、走得很长的轨迹做一套离线的视觉惯性定位，补上普通流水线在野外会漂的那一块。搜索描述写的是野外长时程的第一人称 SLAM。README 写相机标定漂移和陀螺仪内参是它补上的两件物理现象，并把 LaMAria 训练集的控制点分数从 69.1 提高到 82.4；同一段写测试集上与 Aria 的 SLAM 打平，并在五类里的三类上第一次超过它，UZH-FPV 排行榜上排第二。这些是 README 的数字，不是本次实测。仓库名含 slam。运行命令不写入正文。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：168

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

`page = 2`，每页 5 条，本页是各查询按总 star 排序后的第 6 到第 10 条。没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [wled/WLED](https://github.com/wled/WLED)
  - 说明：给 ESP32 写一套灯带固件，用手机或网页控制可寻址的彩色灯，从一条灯带到二维灯阵都能用。搜索描述写的是用 ESP32 经 Wi-Fi 控制 WS2812B 和更多数字 RGB 灯。README 写它覆盖灯条、大型二维矩阵和 HUB75 面板，内置效果超过 200 种，并写 ESP32 包括初代、S2、S3 和 C3，并行输出最多 17 路。这些数量是 README 的说法，不是本次实测。README 全文没有 ESP8266，话题仍含 esp8266。文件名是 `readme.md`。话题含 esp32。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：19157
- [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo)
  - 说明：用 Go 写小地方能跑的程序，包括单片机、WebAssembly 和命令行工具，而不必为每块板换一种语言。搜索描述写的就是面向微控制器、WASM/WASI 和命令行的 Go 编译器，基于 LLVM。README 的标题句也是这个意思。话题含 esp32 与 stm32。编译命令不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：18150
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)
  - 说明：让 Arduino 的写法直接用在 ESP32 系列上，同一套草图能对上乐鑫的这几颗芯片。搜索描述写的就是 ESP32 系列的 Arduino 核心。README 的支持表把 ESP32、ESP32-C3、C5、C6、H2、P4、S2、S3、S31 都标成稳定版和支持开发；附注写 ESP32-C2 和 ESP32-C61 也支持，但要把 Arduino 当作 ESP-IDF 组件，或者重新构建静态库。构建步骤不写入正文。话题含 esp32。
  - 领域：嵌入式 Embedded
  - 总 star：17842
- [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)
  - 说明：给常见的 3D 打印机提供一份开源固件，8 位和 32 位板子共用同一套代码，厂商机器上也经常预装它。搜索描述写的就是面向 RepRap、同时照顾 8 位和 32 位控制器的固件。README 写 Marlin 2.1 支持 32 位 ARM 和 8 位 AVR，最多 9 个协调轴、8 个挤出机。话题含 esp32 与 firmware。构建步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17693
- [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr)
  - 说明：给资源很少的板子提供一套可伸缩的实时操作系统，从传感器、可穿戴到物联网网关都能用同一内核。搜索描述写 Zephyr 是面向多种硬件架构的新一代 RTOS。README 写内核覆盖 ARM Cortex-A/R/M、x86、ARC、Xtensa、RISC-V、SPARC 和 MIPS。文件名是 `README.rst`。话题含 embedded、rtos、zephyr 与 mcu。
  - 领域：嵌入式 Embedded
  - 总 star：17243
- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：726。这条来自电力电子常青检索，不在嵌入式本查询前 5。

### AI

- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：给编程代理一个可以自己改的外壳，交互、脚本和别的程序都能接上同一套循环，而不必从零写代理运行时。搜索描述写它是统一的 LLM API、代理循环、终端界面和编程代理命令行。README 把它写成一个小而可扩展的代理外壳，并写需要 Node.js 22.19 或更新。话题为空，靠描述里的 LLM 计入。安装命令不写入正文。
  - 领域：AI
  - 总 star：125297
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
  - 说明：给编程代理一套做网站的品味规则，让它交出有明确版式的页面，并用真实浏览器检查，而不是交一页通用落地页。搜索描述写的是艺术指导、参考图和浏览器检查。README 写版本是 `tasteskill 2.5.1`，页首图的替代文字把 TasteCode 写成带设计代理的桌面应用。话题含 ai-agents。
  - 领域：AI
  - 总 star：124696
- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
  - 说明：让编程代理在下一轮会话里还记得上一轮做过什么，不必每次从空白上下文重新读文件。搜索描述写它记下代理在会话里做的事，压缩之后把相关上下文注回以后的会话，并列出 Claude Code、OpenClaw、Codex、Gemini、Hermes、Copilot、OpenCode 等。README 写旁边有第二个代理负责记笔记，下一轮先给一份短索引，并写适用于 Claude Code、Codex、Cursor、OpenCode 和另外 11 个代理。Node 徽章写的是 `^20.19 || >=22.12`。话题含 ai-agents。话题里的 rag 不是本次 AI 关键词，不另计。安装和登录步骤不写入正文。
  - 领域：AI
  - 总 star：121393

### 功率器件 Power Devices

本页没有以功率器件为最贴近领域的完整条目。规则留下的 `OpenVVVF/Hardware` 是一套三相逆变器，完整条目写在电力电子。详见数据源状态。

- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware) — 见下方「电力电子电源」完整条目。话题含 igbt，此处不展开。领域：功率器件 Power Devices。总 star：27。这条就在本查询本页。

### 电力电子电源 Power Supply

- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)
  - 说明：把阳光电源的逆变器接到 Home Assistant，读运行数据，也能对能量管理做设置，而不必等厂家做一个完整集成。搜索描述列出 SH*RT（SH10RT）、SHx.RS（SH3.RS）、SH*K（SH4K6）和 SxT（S20T）。README 写 2026-11-07 起，用来替换这份 YAML 的正式集成放在 `proper-ha-integration` 分支，目标是 2026 年 12 月；在那之前这份 YAML 继续维护，实体 ID 会保留。同一页写主要在一台经网线连接的 SH10RT 上测试。话题含 inverter，所以完整条目放在电力电子；话题含 modbus，嵌入式一节一行带过。配置步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：726
- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware)
  - 说明：做一套开源的三相电压源逆变器，给交流电机驱动用，功率级用 IGBT 半桥，控制板另有一块安全协处理器，这样牵引逆变不必整套锁在封闭厂商方案里。搜索描述写的就是大功率三相 VSI、独立安全协处理器、隔离栅极驱动，以及用节点来生成配置。README 写固件、实时检查和遥测在 OpenVVVF/RTE，用户文档在另一个仓库；硬件表把主逆变器原理图标成完成，满载测功机测试标成计划中。话题 `traction-inverter` 按词边界计入 inverter，所以完整条目放在电力电子；话题含 igbt，功率器件一节一行带过。话题含 motor-control，控制不单列（最多 2 节）。README 写主控运行 FOC，搜索描述和话题没有 foc，不另计。README 写了 STM32H723 与 STM32G474，搜索话题没有 stm32，不跨到嵌入式。装配、保护和电流试验的细节不写入正文。这条来自功率器件常青检索，不在电力电子本查询的本页 5 条里。
  - 领域：电力电子电源 Power Supply
  - 总 star：27

### 自动控制 Control

- [MichaelGrupp/evo](https://github.com/MichaelGrupp/evo)
  - 说明：把里程计和 SLAM 算出来的轨迹放在一起比较，用来看哪套算法在同一段路上偏得更少。搜索描述写的就是里程计和 SLAM 的评估包。README 写它读取 TUM、KITTI、EuRoC 轨迹，以及 ROS 和 ROS 2 的 bag。话题含 ros2 与 slam。
  - 领域：自动控制 Control
  - 总 star：4377
- [introlab/rtabmap](https://github.com/introlab/rtabmap)
  - 说明：用相机或激光一边走一边建图，并在回到老地方时把地图合上，库和独立程序都在这个仓库里。搜索描述写的就是 RTAB-Map 的库和独立应用。README 写要在 ROS 里用它，得到 rtabmap_ros：ROS 2 的文档和演示在 `ros2` 分支，ROS 1（Noetic）在 `master` 分支。话题含 ros2 与 slam。
  - 领域：自动控制 Control
  - 总 star：4139
- [luigifreda/pyslam](https://github.com/luigifreda/pyslam)
  - 说明：在一个 Python 环境里把视觉 SLAM 的特征、回环、深度和稠密重建串成可以换模块的流水线，单目、双目和 RGB-D 都能接。搜索描述写的就是这条混合 Python/C++ 的视觉 SLAM 流水线。README 标题是 pySLAM v2.14.0。话题含 slam。话题里的深度估计和语义分割没有写成 computer-vision，不跨到 AI。
  - 领域：自动控制 Control
  - 总 star：3444

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、Sungrow（电力电子完整，嵌入式一行）、OpenVVVF/Hardware（电力电子完整，功率器件一行；话题里的 motor-control 不单列，最多 2 节）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。文件名是 `readme.md` 的是 `wled/WLED`，是 `README.rst` 的是 `zephyrproject-rtos/zephyr`，是 `docs/README.md` 的是 `Aleksoid1978/MPC-BE`，其余都是 `README.md`：`jingyaogong/minimind`、`bve/OpenOSC`、`melihkoray/phosphor`、`zacharyinserra/deskhub`、`PopaSpinka/PopkaStudio`、`elitehomeznoida20-blip/dma-firmware-customization`、`simplexai-labs/linger`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`tinygo-org/tinygo`、`espressif/arduino-esp32`、`MarlinFirmware/Marlin`、`earendil-works/pi`、`Leonxlnx/taste-skill`、`thedotmack/claude-mem`、`OpenVVVF/Hardware`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`MichaelGrupp/evo`、`introlab/rtabmap`、`luigifreda/pyslam`、`SlashSci/slashsci`、`saltyfireball/bad-llc`、`darkfibr/artex-forensics`、`inmusic-software/mpc-plugin-builder-sdk`、`EasyNavigation/StrataSLAM`。`dma-firmware-customization` 的 README 没有 ESP32，身份改写的配置、构建和步骤未写入正文。`artex-forensics` 的漏洞细节未写入正文。`OpenVVVF/Hardware` 的装配、保护和电流试验未写入正文。`OpenOSC`、`PopkaStudio`、`deskhub`、`phosphor`、`slam-dunk`、`lingbot-map-v2`、`mobile-agent-testers`、`opengame`、`pi`、`claude-mem`、`tinygo`、`arduino-esp32`、`Marlin`、`WLED` 的烧录、安装或运行步骤未写入正文。`llm.asm` 的第 00 行和第 04 到 06 行未展开。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 16 条，规则命中 1 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 命中：`jingyaogong/minimind`（74790，557；描述含 LLM）。
- 核对：脚本解析出 16 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 16 个，仓库集合和顺序相同，stars today 全部不变。总 star 有增加的是：`Claude-BugHunter` 33113→33115，`superpowers` 331405→331406，`CLI-Anything` 69944→69947，`cursor/plugins` 21074→21077，`firecrawl` 215370→215375，`nginx` 34246→34247，`openvino` 13604→13606，`diagram-design` 77865→77867，`last30days-skill` 79553→79555，`stitch-skills` 15682→15684，`app-store-compliance` 10582→10583，`opensre` 17583→17585，`AFFiNE` 81734→81736，`Ghost-Downloader-3` 23494→23497，`autoclip` 20953→20956。`jingyaogong/minimind`（74790，557）两次一致。正文用第一次解析的数字。今日页面本身有 16 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`elementalsouls/Claude-BugHunter`（33113，1593；技能包，描述写 85 个技能、16 个斜杠命令、681 份已披露报告模式和 24 个漏洞类别，没有 `llm`，攻击步骤和漏洞分类不写入正文）、`obra/superpowers`（331405，975；代理技能框架，没有 `llm`）、`firecrawl/firecrawl`（215370，842；给代理接网页，没有 `llm`）、`cathrynlavery/diagram-design`（77865，807；图示设计，54 种图，没有 `llm`）、`zhouxiaoka/autoclip`（20953，793；本地 AI 剪辑，描述里的 MCP server 是裸 mcp，没有 `llm`）、`XiaoYouChR/Ghost-Downloader-3`（23494，771）、`mvanhorn/last30days-skill`（79553，691；“AI agent skill”，没有 `llm`）、`HKUDS/CLI-Anything`（69944，578；把软件做成代理能调用的命令行，没有 `llm`）、`toeverything/AFFiNE`（81734，466）、`google-labs-code/stitch-skills`（15682，399；“coding agents” 与 “Stitch MCP server” 里的裸 mcp 都不计入）、`mjmirza/app-store-compliance`（10582，395；描述末尾 “a skill for AI coding agents” 是空格写法，不等于 `ai-agents`）、`Tracer-Cloud/opensre`（17583，303；CI/CD 代理，没有 `llm`）、`cursor/plugins`（21074，232；Cursor 插件规范）、`openvinotoolkit/openvino`（13604，157；“AI inference” 是弱词，没有 `llm`）、`nginx/nginx`（34246，130）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-03 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-03 stars:>2`。HTTP 200。`total_count=446`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（775）、`melihkoray/phosphor`（260）、`zacharyinserra/deskhub`（195）、`PopaSpinka/PopkaStudio`（191）、`elitehomeznoida20-blip/dma-firmware-customization`（165）。窗口起点从 2026-11-02 移到 2026-11-03。这 5 个仓库的 `created_at` 都落在新窗口内，前 5 的成员没有换。昨日搜索总 star 是 OpenOSC 634、phosphor 250、deskhub 190、PopkaStudio 178、dma 165。今日是 OpenOSC 775、phosphor 260、deskhub 195、PopkaStudio 191、dma 165。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`dma-firmware-customization` 的话题含 `esp32`，README 全文没有 ESP32。`phosphor` 与 `PopkaStudio` 的话题 `esp32-s3` 按词边界计入 esp32。`deskhub` 话题为空，靠描述里的 ESP32。`OpenOSC` 的 README 新增了乌克兰语，并仍写可选 ESP32-C3，搜索话题没有 esp32。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（4959，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-03 stars:>2`。HTTP 200。`total_count=2668`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 27。正文保留 `simplexai-labs/linger`（5874）、`alesha-pro/llm.asm`（4959）、`nexu-io/opengame`（4924）、`pierridotite/mobile-agent-testers`（3210）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日 linger 的搜索总 star 是 5725，本次是 5874；昨日 llm.asm 是 4580，本次是 4959；昨日 opengame 是 4528，本次是 4924；昨日 mobile-agent-testers 是 3013，本次是 3210。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`opengame` 的搜索描述写 100 个以上游戏和 20 个以上代理，README 写 25 个模板和 22 个代理。`llm.asm` 的搜索描述仍写 12 KB、22 KB、32 KB。昨日正文记录的 README 前三行是 15,064 B、27,164 B、33,872 B，共六行；本次表格改成七行（00 到 06），对应的 01、02、03 行是 33,248 B、39,188 B、33,872 B，第 04 行写明有零 libc 的 C。
  - 未命中：`sarpstar/cinecode`（总 star 3330；描述是 “an AI coding agent writes the script”，空格写法不等于 `ai-agents`，也没有 `llm`）。它排在 opengame（4924）和 mobile-agent-testers（3210）之间。昨日搜索是 3302。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-03 stars:>2`。HTTP 200。`total_count=5`，返回 5，规则保留 1，未命中 4。剩余配额 25。5 条就是全部结果，不是接口少给。规则留下的 `SlashSci/slashsci`（4）经人工剔除后，正文无新项目。未命中按脚本丢弃列表的顺序是 `scarlet763/fake-sick-script-hub`（171）、`SicTerm/sicterm`（4）、`EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP`（4）、`SicoKaleb/SicoAutoTerms`（3）。`slashsci`、`sicterm` 与 `SICIP` 同为 4 星，脚本把命中和未命中分成两份列表，没有保存这三条 4 星在接口里的先后，本次不补查、不猜测。昨日 `fake-sick-script-hub` 的搜索总 star 是 176，本次是 171；`sicterm` 昨日是 3，本次是 4。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`SlashSci/slashsci`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。
  - 名称词边界未命中：`fake-sick-script-hub`（171；名称 `fake-sick` 不等于 `sic`，搜索描述是重复的 “Fake Sick Script”，与碳化硅无关）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）、`DOKKHO-E_Commerce-Porject-SICIP`（4；名称 `SICIP` 不等于 `sic`，搜索描述为空）、`SicoAutoTerms`（3；`Sico` 不等于 `sic`，描述与碳化硅无关）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-03 stars:>2`。HTTP 200。`total_count=82`，返回 5，规则保留 2，未命中 3。剩余配额 23。规则留下的 `bad-llc` 和 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页是 `saltyfireball/bad-llc`（113）、`gibletto/mvc2-naomi-dc`（105）、`Statecraft-Labs/isometric-cities`（93）、`darkfibr/artex-forensics`（80）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（79）。`bad-llc` 昨日搜索是 113，本次仍是 113。`artex-forensics` 昨日搜索是 80，本次仍是 80。`mvc2-naomi-dc` 昨日是 104，本次是 105。这是两次搜索的总 star，没有 24 小时新增字段。昨日同页第 5 条是 `gibletto/cvs2-naomi-dc`，本次前 5 没有它，不猜 star。
  - 人工剔除：`saltyfireball/bad-llc`（总 star 113）。仓库名里的 `llc` 和描述里的 `bad.llc` 是网站域名，README 写这是 Bad Omen 的落地页，托管在 Cloudflare Pages，不是谐振变换器 LLC。正文不收。`darkfibr/artex-forensics`（总 star 80）。搜索描述末尾是 “Blackfish Security LLC”，不是谐振变换器。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不因 README 里出现的字样跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`gibletto/mvc2-naomi-dc`（105）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（93；描述里的 DC 是城市示例，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（79；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-03 stars:>2`。HTTP 200。`total_count=121`，返回 5，规则保留 3，未命中 2。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（637）、`jacobvm04/slam-dunk`（168）。`lingbot-map-v2` 昨日搜索是 603，本次是 637。`slam-dunk` 昨日搜索是 168，本次仍是 168。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（637）、`mpc-plugin-builder-sdk`（267）、`slam-dunk`（168）、`StrataSLAM`（106）、`melodee-sample`（97）。窗口起点从 2026-11-02 移到 2026-11-03。`mpc-plugin-builder-sdk` 的 `created_at` 为 `2026-11-03T11:22:45Z`，落在窗口起点当天。
  - 撞名剔除：`inmusic-software/mpc-plugin-builder-sdk`（总 star 267）。名称命中 `mpc`。描述和 README 写明这是给 Akai MPC 独立硬件做乐器和效果插件的 SDK，插件支持要求 MPC OS 3.10.1 或更新，不是模型预测控制，正文不收。README 还写 MPC Sample 要固件 v1.4.0 或更新，只做效果。描述里的 “AI coding agent” 是空格写法，不等于 `ai-agents`。昨日搜索是 265。
  - 名称和 topics 未命中：`EasyNavigation/StrataSLAM`（总 star 106；搜索描述为空，名称 `StrataSLAM` 里 slam 前面是字母，词边界不等于 `slam`）。README 写的是多层 ROS 2 SLAM，徽章是 ROS 2 Jazzy 和 Lyrical，状态现为 v0.4.0，不参与归类，正文不收。昨日搜索是 105，昨日 README 记录的状态是 v0.3.1。`keremimo/melodee-sample`（总 star 97；搜索描述写 “Melodee groovebox for the Akai MPC Sample”，描述里的 Akai MPC 不是强特征词，名称和话题也没有 `mpc`）。正文不收。昨日搜索是 95。

### C. 领域常青（`pushed:>=2026-11-26 stars:>3`，`sort=stars`，`per_page=5`，`page=2`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-11-26 stars:>3`。HTTP 200。`total_count=1371`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=2`、`per_page=5`，本页是总结果里按总 star 排序后的第 6 到第 10 条。本查询正文：`wled/WLED`（19157）、`tinygo-org/tinygo`（18150）、`espressif/arduino-esp32`（17842）、`MarlinFirmware/Marlin`（17693）、`zephyrproject-rtos/zephyr`（17243）。`WLED` 的 README 全文没有 ESP8266，话题仍含 esp8266，文件名是 `readme.md`。`zephyr` 的文件名是 `README.rst`。另有 1 条一行来自电力电子常青检索：`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（726，话题含 modbus）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-11-26 stars:>3`。HTTP 200。`total_count=9743`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 26。正文保留 `earendil-works/pi`（125297）、`Leonxlnx/taste-skill`（124696）、`thedotmack/claude-mem`（121393）。按总 star，本页顺序是 pi、taste-skill、claude-mem、impeccable、open-design。`page=2` 是总结果里的第 6 到第 10 条。`pi` 靠描述里的 LLM，话题为空。`taste-skill` 与 `claude-mem` 靠话题 `ai-agents`。`claude-mem` 话题里的 rag 不另计。
  - 未命中：`pbakaus/impeccable`（总 star 120962；描述是 “coding agent” 与 “AI slop”，不等于 `ai-agents`，也没有 `llm`）。它排在 claude-mem（121393）和 open-design 之间。`nexu-io/open-design`（总 star 110757；描述是 “AI agents”，空格写法不等于 `ai-agents`，也没有 `llm`）。它排在本页最后。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-11-26 stars:>3`。HTTP 200。`total_count=35`，返回 5，规则保留 1，排除清单 0，未命中 4。剩余配额 24。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。`total_count=35`，本页 5 条不是失败。按总 star，本页顺序是 `scarlet763/fake-sick-script-hub`（171）、`hexlet-volunteers/hexlet-sicp`（114）、`urbanogilson/SICAR`（104）、`sicap-pro/SICAP.ai`（96）、`OpenVVVF/Hardware`（27）。规则留下的只有最后一条。它同时命中电力电子的 inverter 和自动控制的 motor-control，最贴近的是电力电子，完整条目写在那里，这里一行；控制不单列。
  - 名称词边界未命中：`fake-sick-script-hub`（171；名称 `fake-sick` 不等于 `sic`）、`hexlet-sicp`（114；名称 `sicp` 不等于 `sic`，描述是 SICP 教材的进度服务）、`SICAR`（104；名称 `SICAR` 不等于 `sic`，描述是获取 SICAR 文件的工具）、`SICAP.ai`（96；名称 `SICAP` 不等于 `sic`，描述是公共采购检索）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-11-26 stars:>3`。HTTP 200。`total_count=408`，返回 5，规则保留 1，未命中 4。剩余配额 22。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。本查询的完整条目是 `mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（726）。另有 1 条完整条目来自功率器件常青检索：`OpenVVVF/Hardware`（27，话题 `traction-inverter` 计入 inverter）。它不在本查询本页。按总 star，本查询本页顺序是 huawei_solar、dcmtk、dcs_liberation、dcrd、Sungrow。
  - 名称、话题和搜索描述未命中电力电子：`wlcrs/huawei_solar`（957；搜索描述写 “Huawei Solar inverters”，复数不等于 `inverter`。话题含 `modbus`，但不在嵌入式常青前 5，不跨节）、`DCMTK/dcmtk`（921；名称里的 dcmtk 不等于 `dc-dc`，描述是 DCMTK 的镜像）、`dcs-liberation/dcs_liberation`（806；名称里的 dcs 不等于 `dc-dc`，描述是 DCS World 的动态战役）、`decred/dcrd`（777；名称里的 dcrd 不等于 `dc-dc`，描述是 Decred 的守护进程）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-11-26 stars:>3`。HTTP 200。`total_count=258`，返回 5，规则保留 4，排除清单 0，未命中 1。剩余配额 29。正文保留 `MichaelGrupp/evo`（4377）、`introlab/rtabmap`（4139）、`luigifreda/pyslam`（3444）。按总 star，本页顺序是 MPC-BE、evo、rtabmap、bldc、pyslam。`page=2` 是总结果里的第 6 到第 10 条。`pyslam` 的 README 标题是 v2.14.0。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 撞名剔除：`Aleksoid1978/MPC-BE`（总 star 4785）。名称命中 `mpc`。说明文件是 `docs/README.md`，写明这是 Windows 上的音视频播放器，不是模型预测控制，正文不收。
  - 名称和搜索描述未命中：`vedderb/bldc`（总 star 3600；描述是 “The VESC motor control firmware”，空格写法不等于 `motor-control`）。名称 `bldc` 不在控制关键词表。它夹在 rtabmap（4139）和 pyslam（3444）之间。正文不收。

# GitHub 领域日报 · 2026-12-07

生成时间：2026-12-07 07:35（北京时间）。数据拉取开始于 2026-12-07 07:35:26（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-07（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-11-30 及之后有推送、总 star > 3。轮换页 `page = (当年第 341 天 mod 4) + 1 = 2`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [jundot/omlx](https://github.com/jundot/omlx) 在 Apple Silicon 的 Mac 上跑大模型，把上下文缓存分成内存里的热层和固态硬盘上的冷层，并从菜单栏管理常驻模型；总 star 24745，24 小时新增 star 307。这是今日热度里唯一命中领域的仓库。
2. [wrong-nebula/forma](https://github.com/wrong-nebula/forma) 用一个纯 Rust 的小程序替代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender；总 star 11172，没有 24 小时新增数据。它是近 30 天新项目里星数最高的命中仓库。
3. [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware) 公开一套大功率三相电压源逆变器的硬件设计，控制板上有独立的安全协处理器；总 star 29，没有 24 小时新增数据。它出现在功率器件常青第 2 页，完整条目放在电力电子。

## A. 今日热度

Trending 页面解析到 13 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 1 条，在 AI。

### AI

- [jundot/omlx](https://github.com/jundot/omlx)
  - 说明：在 Apple Silicon 的 Mac 上跑大模型推理，并从菜单栏管理常驻模型和上下文长度。页面描述写连续批处理和固态缓存。README 副标题写连续批处理和分层 KV 缓存；正文写把 KV 缓存分成热的内存层和冷的固态层，换上下文时已有缓存仍可复用。徽章写 Python 3.11–3.13、Apache 2.0。安装命令不写入正文。
  - 领域：AI
  - 总 star：24745
  - 24 小时新增 star：307

嵌入式、功率器件、电力电子电源、自动控制在这 13 条里没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言有英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语。依赖列表写明 STM32CubeH7 与 LVGL 9.6.0，并写有可选的 ESP32-C3 或 ESP32-S3 配套，用来做 Wi-Fi 和蓝牙 SCPI；搜索话题没有 esp32。烧录步骤不写入正文。话题含 embedded、stm32 与 firmware。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1069
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；v2.0.0 一节写 Play 菜单里有三款游戏，正文点到的是靠敲桌子操作的 21，以及灯塔看守。VirusTotal 徽章写的是 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 esp32 与 esp32-s3。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：266
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；上传失败时录音留在卡上，队列每 30 秒再试一条，三次失败后改名为 `failedNNN`、不再占队列，音频不删。空闲三分钟进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 esp32 与 esp32-s3；话题里的 ai 不是本次关键词。README 里出现的模型名不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：207
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机。README 写固件是 ESP-IDF 加 LVGL，安装说明让人选 ESP-IDF v5.5、目标 ESP32-S3；屏是 4.3 英寸 B 款、800×480 电容触摸。Windows 上的配套程序负责把电脑数据送过来，时钟和天气在电脑关机后仍由板子自己显示。README 的目录里还有 Codex、Antigravity、GitHub 贡献图，以及 Plex 或 Jellyfin。描述里的 Claude Code 不是 llm，不跨到 AI。话题为空，靠描述里的 ESP32 计入。烧录步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：203
- [elitehomeznoida20-blip/dma-firmware-customization](https://github.com/elitehomeznoida20-blip/dma-firmware-customization)
  - 说明：仓库自称是一份给安全研究用的硬件混淆指南，对象是 PCIe DMA 固件。搜索描述是 “Hardware Obfuscation Guide: PCIe DMA Firmware Customization for Security Research”，README 标题是 “DMA Firmware Customization Framework for Windows”。正文不写配置、构建和改写步骤。话题含 embedded 与 esp32，仓库名含 firmware，因此归入嵌入式；README 全文没有 ESP32，不把话题里的 esp32 写成这块板的主控。话题里同时有 adc、battery-monitor、hub75、oled 等和这份说明对不上的标签，也有 xilinx-vivado。`created_at` 为 `2026-11-26T21:01:17Z`。
  - 领域：嵌入式 Embedded
  - 总 star：165
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：6381。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/forma](https://github.com/wrong-nebula/forma)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述写 “A 1.2 MB pure-Rust rewrite of headless Blender built for AI agents — 3D B-rep modeling engine, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token 和内存数字都是 README 的说法，不是本次实测。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：11172
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s，显存仍是 22,398 / 24,576 MiB。这些是 README 的说法，不是本次实测。同一页的表格还列出较小的 CPU 部分：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。表里另外三行不展开。话题含 llm 与 transformer，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：6381
- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，对话不必按次送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡上跑。图注写这个模型的 2-bit 文件是 39 GB；常用专家留在 12 GB 显卡上，有时用到的放在 64 GB 内存，很少用到的放在固态硬盘。速度表的列是笔记本 RTX 4070（8 GB）、RTX 3060（12 GB）和 RTX 5090（32 GB）。Qwen3.8-Flash-Next 这一行，RTX 3060 是 45.5，RTX 5090 是 179，单位是表头写的每秒 token。2026 年 12 月的更新写 PolyStrata v0.2.20-poly.10 加上 Qwen4-35B-A3B。同一张表里：8 GB NVIDIA 显存上限、8K 到 128K 是 82–94 token/s；笔记本 RTX 5060 8 GB 上 8K 到 256K 是 50.0 到 33.6 token/s；RTX 4090 D 24 GB 上 8K 到 256K 是 131–191 token/s，括注短上下文 MTP 为 207–225；Apple M5 Ultra 上 8K 到 256K 是 121 到 105 token/s，括注短上下文 MTP 为 124–148。新闻条目只写了 M5 Ultra 在 256K 的 105 token/s。2026 年 11 月的更新仍写 Inkling 2 Mini，8 GB 笔记本显卡是 53 token/s，12 GB 的 RTX 3060 是 68 token/s，RTX 5090 是 196 token/s。这些数字是 README 的说法，不是本次实测。README 还写 PolyStrata 建在 Strata 推理引擎上；Strata 今天在 Trending 上，描述没有 llm，A 块不收。话题 `local-llm` 按词边界计入 llm。话题里的 mcp 不是本次 AI 关键词，不另计。`created_at` 为 `2026-11-10T03:50:38Z`。
  - 领域：AI
  - 总 star：6292
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、8 个游戏平台，广告网络仍是 9 个。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：5814
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个 Claude Code 代理在 GitHub 免费运行器上的 iOS 模拟器和 Android 模拟器里同时试用手机应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个代理、20 部手机。README 的演示说明写那一次 LocalSend 录屏用了 14 种语言、一共报了 103 个问题，并写每次大约每个手机 0.15 到 0.55 美元。这些是 README 对那次演示和那些运行的说法，不是本次实测。话题含 llm 与 ai-agents。安装和启动命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：3856
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：697。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：在线、可边走边重建的三维重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 的表 2 仍写 KITTI 17.56、VBR 17.01、Oxford Spires 6.17，单位是米，并注明是序列平均、Sim(3) 对齐的绝对轨迹误差；许可证是 CC BY-NC 4.0，arXiv 编号 2611.36099。这些是 README 的数字，不是本次实测。话题含 slam，所以完整条目放在自动控制；话题含 computer-vision，AI 一节一行带过。话题里的 3d-vision 不等于 computer-vision，不另计。运行命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：697
- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、很长的户外轨迹做 SLAM，把相机标定随时间的漂移和陀螺仪内参放进离线光束法平差。搜索描述是 “SLAM Dunk: A recipe for long horizon egocentric SLAM in the wild”。README 写训练集上的控制点分数从 69.1 提到 82.4，测试集与 Aria 的 SLAM 打平，并在五类里有三类超过它，UZH-FPV 排行榜上排第二。这些是 README 的说法，不是本次实测。话题为空，靠仓库名 slam 计入。运行命令不写入正文。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：170
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：用规则给宇树 Go2 做室内和室外的巡检导航，路线来自测过的地图，而不是临时搜索。搜索描述是 “Rule-based navigation for indoor and outdoor quadruped inspection”。README 徽章写现场栈是 ROS 2 Humble，仿真是 MuJoCo 3.10.0，路线审计标成 Python 3.11。另写一次 1040 秒的室内回放里，估计轨迹的垂直跨度从 5.97 m 降到 0.89 m，这是 README 的数字。话题含 slam，没有 ros2。坐标变换和调参步骤不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

本页是轮换的第 2 页，也就是总结果里按总 star 排序后的第 6 到第 10 条。

### 嵌入式 Embedded

- [wled/WLED](https://github.com/wled/WLED)
  - 说明：用 ESP32 经 Wi-Fi 控制可寻址的彩色灯带、二维灯阵和 HUB75 面板。搜索描述写控制 WS2812B 等数字 RGB 灯。README 写有 200 多种内置效果，并写社区在维护。文件名是 `readme.md`，全文没有 ESP8266，话题仍含 esp8266。话题含 esp32。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：19175
- [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo)
  - 说明：把 Go 程序编译到单片机、WebAssembly 和体积更小的命令行工具上。搜索描述写基于 LLVM。话题含 esp32 与 stm32。示例代码不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：18193
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)
  - 说明：让 Arduino 的写法和库能用在乐鑫 ESP32 系列芯片上。搜索描述是 “Arduino core for the ESP32 family of SoCs”。README 的芯片表把 ESP32、ESP32-C3、ESP32-C5、ESP32-C6、ESP32-H2、ESP32-P4、ESP32-S2、ESP32-S3、ESP32-S31 标成稳定支持；ESP32-C2 和 ESP32-C61 也支持，但要换成另一种构建方式。构建步骤不写入正文。话题含 esp32。
  - 领域：嵌入式 Embedded
  - 总 star：17867
- [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)
  - 说明：给 RepRap 一类的 3D 打印机提供固件，同一套代码兼顾 8 位和 32 位控制板。搜索描述写很多商品打印机出厂就带 Marlin。README 写 2.1 支持 32 位 ARM 和 8 位 AVR，最多 9 个联动轴、8 个挤出机，并写明当前这个分支是 2.1.x 的补丁分支，不用于生产。话题含 esp32 与 firmware。配置步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17704
- [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr)
  - 说明：面向资源受限设备的实时操作系统，从简单传感器做到物联网网关。搜索描述写它是可扩展、面向安全的 RTOS。README 写内核覆盖 ARM Cortex-A、Cortex-R、Cortex-M，以及 Intel x86、ARC、Xtensa、RISC-V、SPARC 和 MIPS。文件名是 `README.rst`。话题含 embedded、rtos、zephyr 与 mcu。构建步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17265

### AI

- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
  - 说明：给编程代理一套做公司网站的技能，用同一套版式、真实照片和浏览器检查，避免交上一页看不出行业的通用落地页。搜索描述写的是艺术方向、参考图和浏览器检查。README 写版本是 tasteskill 2.5.1，并在页首放了 TasteCode：把这项技能做成带设计代理的桌面程序。检查步骤写桌面宽度 1440，并在 1440、1024、768、390 上渲染；检查器表还多了 820。这些宽度是 README 的说法。话题含 ai-agents。
  - 领域：AI
  - 总 star：126402
- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行。搜索描述是 “AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI”。README 写它默认不带子代理和计划模式，要这些能力就自己加或装包；并写需要 Node.js 22.19 或更新。话题为空，靠描述里的 LLM 计入。安装命令不写入正文。
  - 领域：AI
  - 总 star：125899

### 功率器件 Power Devices

- [wagiminator/ATmega-Transistor-Tester](https://github.com/wagiminator/ATmega-Transistor-Tester)
  - 说明：做一个能放进口袋的元件测试仪，插上零件、按一次按键，就辨认它是什么并读出参数。搜索描述写它是 mikrocontroller.net 上那款元件测试仪的小版本。README 写硬件是 ATmega328P、8 MHz 晶振和 128×64 的 SSD1306 屏，固件用 C 重写过。辨认清单里有 N 沟道和 P 沟道 MOSFET，也有 IGBT；搜索描述和话题没有 igbt，不另开一节。话题含 mosfet，所以放在功率器件。烧录步骤不写入正文。
  - 领域：功率器件 Power Devices
  - 总 star：178
- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware) — 见下方「电力电子电源」完整条目。话题含 igbt，此处不展开。领域：功率器件 Power Devices。总 star：29。

### 电力电子电源 Power Supply

- [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms)
  - 说明：在 ESPHome 里读取极空电池管理系统（JK-BMS）的状态，走串口或蓝牙。搜索描述写的是监测并控制。README 开头只写监测，并写软件版本不低于 6.0 的机型走这套协议；`JK02_24S` 和 `JK02_32S` 选的是帧格式，不是电芯串数。接线示例里有 ESP32 和 ESP8266，搜索话题没有 esp32，不跨到嵌入式。话题含 bms；`jikong-bms` 按词边界也计入 bms。引脚和配置不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：1065
- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware)
  - 说明：公开一套大功率三相电压源逆变器的硬件，用来驱动三相交流电机。搜索描述写独立的安全协处理器、全隔离的门极驱动，以及用节点图生成配置；固件、实时检查工具和遥测在另一个仓库 OpenVVVF/RTE。README 写 Size 2 是 200–450 V 等级，连续 465 A、60 秒峰值 600 A，并写名称里的 VVVF 指的是输出电压和频率可变，平台支持矢量控制（FOC），不限于标量 V/Hz。这些额定值是 README 的说法，不是本次实测。话题含 traction-inverter，完整条目放在电力电子；话题含 igbt，功率器件一节一行带过；话题含 motor-control，控制不单列。装配步骤和器件清单不写入正文。总 star 29 来自功率器件常青第 2 页，不在电力电子本页的前 5 条里。
  - 领域：电力电子电源 Power Supply
  - 总 star：29

### 自动控制 Control

- [MichaelGrupp/evo](https://github.com/MichaelGrupp/evo)
  - 说明：用一套 Python 工具比较里程计和 SLAM 算出来的轨迹，看谁更接近真值。搜索描述写的就是轨迹评估。README 写支持 TUM、KITTI、EuRoC，以及 ROS 和 ROS 2 的 bag，并写当前版本需要 Python 3.11 及以上。话题含 ros2 与 slam。示例命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：4380
- [introlab/rtabmap](https://github.com/introlab/rtabmap)
  - 说明：做同时定位与建图的库，也可以当成独立程序跑。搜索描述是 “RTAB-Map library and standalone application”。README 写 ROS 的用法在另一个仓库 rtabmap_ros：ROS 2 的文档和演示在 `ros2` 分支，ROS 1（Noetic）在 `master` 分支。发行表里列了 Humble、Jazzy、Kilted、Lyrical 和 Rolling。话题含 ros2 与 slam。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：4147
- [SteveMacenski/slam_toolbox](https://github.com/SteveMacenski/slam_toolbox)
  - 说明：在可能很大、而且会变化的环境里持续建图和定位，并把位姿图存下来，下一次接着用。搜索描述写的是 lifelong mapping，对象是 ROS。README 写它是目前受支持的 ROS 2 SLAM 库，并指向 Nav2 的教程；文中提到的使用场景有零售、仓库、图书馆和科研。话题为空，靠仓库名 slam 计入。配置步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2750

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、lingbot-map-v2（自动控制完整，AI 一行）和 OpenVVVF/Hardware（电力电子完整，功率器件一行）。OpenVVVF 还命中 motor-control，控制不单列。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。除 `wled/WLED` 的文件名是 `readme.md`、`zephyrproject-rtos/zephyr` 的文件名是 `README.rst` 外，文件名都是 `README.md`：`jundot/omlx`、`bve/OpenOSC`、`melihkoray/phosphor`、`sunsky007007-tech/sky-memo`、`zacharyinserra/deskhub`、`elitehomeznoida20-blip/dma-firmware-customization`、`wrong-nebula/forma`、`alesha-pro/llm.asm`、`simplexai-labs/linger`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`tinygo-org/tinygo`、`espressif/arduino-esp32`、`MarlinFirmware/Marlin`、`Leonxlnx/taste-skill`、`earendil-works/pi`、`wagiminator/ATmega-Transistor-Tester`、`OpenVVVF/Hardware`、`syssi/esphome-jk-bms`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`walmfml88886666/go2-rule-based-inspection-navigation`、`MichaelGrupp/evo`、`introlab/rtabmap`、`SteveMacenski/slam_toolbox`、`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`、`saltyfireball/bad-llc`、`darkfibr/artex-forensics`、`Shubhamsaboo/awesome-llm-apps`。`dma-firmware-customization` 的 README 没有 ESP32，身份改写的配置、构建和步骤未写入正文。`artex-forensics` 的漏洞细节未写入正文。`OpenOSC`、`phosphor`、`deskhub`、`sky-memo`、`slam-dunk`、`go2`、`lingbot-map-v2`、`mobile-agent-testers`、`opengame`、`forma`、`esphome-jk-bms`、`OpenVVVF/Hardware` 的烧录、安装、装配或运行步骤未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 13 条，规则命中 1 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 13 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 13 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`Niko1221/Strata` 53738→53742，`bitcoin/bitcoin` 91676→91678，`andrewyng/openworker` 21327→21330，`jesdga95/basalt` 3388→3389，`Infisical/infisical` 32558→32559，`RinDig/icm-architect` 7239→7240，`thesysdev/openui` 19243→19244，`BitterSecurity/Decepticon` 7773→7776。`jundot/omlx`（24745，307）两次一致。`ChromeDevTools/chrome-devtools-mcp`、`debpalash/VoiceStudio`、`unslothai/unsloth`、`ArnasDon/wacrm` 的总 star 也两次一致。正文用第一次解析的数字。今日页面本身有 13 条，不是解析丢条。
- 命中：`jundot/omlx`（24745，307；描述 “LLM inference server with continuous batching & SSD caching for Apple Silicon”）。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`RinDig/icm-architect`（7239，2810；“Agent skill” 不等于 `ai-agents`，没有 `llm`。这是今日页面新增最高的一条，A 不收）、`Niko1221/Strata`（53738，1171；“Big AI models”，没有 `llm`）、`thesysdev/openui`（19243，1055；“Generative UI” 不是 diffusion，也没有 `llm`）、`debpalash/VoiceStudio`（124488，736；本地语音工具，646 种语言，没有 `llm`）、`Infisical/infisical`（32558，702；“AI Agents” 是空格写法，不等于 `ai-agents`）、`andrewyng/openworker`（21327，498；描述为空，仓库名没有领域词）、`unslothai/unsloth`（81646，476；“LLMs” 不等于 `llm`，“diffusion models” 里的 diffusion 不在强特征描述词里，页面又没有 topics）、`ChromeDevTools/chrome-devtools-mcp`（61324，405；“coding agents”，名称里的 mcp 是裸 mcp）、`ArnasDon/wacrm`（3565，357；WhatsApp CRM）、`jesdga95/basalt`（3388，304；面向 NVIDIA Blackwell 的本地推理，没有 `llm`）、`bitcoin/bitcoin`（91676，276）、`BitterSecurity/Decepticon`（7773，73；页面描述没有 `llm` 和领域关键词）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-07 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-07 stars:>2`。HTTP 200。`total_count=447`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（1069）、`melihkoray/phosphor`（266）、`sunsky007007-tech/sky-memo`（207）、`zacharyinserra/deskhub`（203）、`elitehomeznoida20-blip/dma-firmware-customization`（165）。窗口起点从 2026-11-06 移到 2026-11-07。这 5 个仓库的 `created_at` 都落在新窗口内，没有因窗口前移掉出前 5。`sky-memo` 的总 star 超过 `deskhub`，排到第 3。昨日搜索总 star 是 OpenOSC 1009、phosphor 264、deskhub 199、sky-memo 183、dma 165。今日是 OpenOSC 1069、phosphor 266、sky-memo 207、deskhub 203、dma 165。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`dma-firmware-customization` 的话题含 `esp32`，README 全文没有 ESP32。`phosphor` 与 `sky-memo` 的话题 `esp32-s3` 按词边界计入 esp32。`deskhub` 话题为空，靠描述里的 ESP32。`OpenOSC` 的 README 仍写英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语；配套从只写 ESP32-C3 改为 ESP32-C3 或 ESP32-S3，搜索话题没有 esp32。`sky-memo` 的话题 `ai` 不是关键词，README 点名的模型不在搜索描述和话题里，不跨到 AI。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（6381，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-07 stars:>2`。HTTP 200。`total_count=2714`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/forma`（11172）、`alesha-pro/llm.asm`（6381）、`simplexai-labs/linger`（6292）、`nexu-io/opengame`（5814）、`pierridotite/mobile-agent-testers`（3856）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里，并排到 linger 前面。昨日搜索总 star 是 forma 9698、linger 6190、llm.asm 6104、opengame 5634、mobile-agent-testers 3681。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`llm.asm` 的搜索描述仍写 Tiny C 与热重载；README 表格里 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、8 个游戏平台和 9 个广告网络。`forma` 的搜索描述写 1.2 MB，README 标题写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`linger` 的 M5 Ultra 表行仍是 8K 到 256K 的 121 到 105，新闻条目只写 256K 的 105；RTX 5060 仍是 50.0 到 33.6；3060 的 45.5 与 5090 的 179 仍是 Qwen3.8-Flash-Next 那一行。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（697，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-07 stars:>2`。HTTP 200。`total_count=6`，返回 5，规则保留 2，未命中 3。剩余配额 25。`total_count=6`，接口只给了前 5 条，第 6 条未猜测。规则留下的两条经人工剔除后，正文无新项目。未命中按脚本丢弃列表的顺序是 `SicTerm/sicterm`（4）、`EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP`（4）、`SicoKaleb/SicoAutoTerms`（3）。`slashsci-library`、`SIC-Ecommerce-MVK`、`sicterm` 与 `SICIP` 同为 4 星。脚本把命中和未命中分成两份列表，没有保存这五条在接口里的先后，本次不补查、不猜测。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；搜索描述为空，名称 `SIC-Ecommerce` 按词边界命中 `sic`，`created_at` 为 `2026-12-03T06:07:33Z`）。README 标题是电商销售分析和推荐仪表板，写大约 23 万条订单行、550 个产品和 22 个类目，不是碳化硅器件。正文不收。
  - 名称词边界未命中：`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）、`DOKKHO-E_Commerce-Porject-SICIP`（4；名称 `SICIP` 不等于 `sic`。README 写的是 Django 电商库存管理，与碳化硅无关）、`SicoAutoTerms`（3；`Sico` 不等于 `sic`，描述与碳化硅无关，原文不引用）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-07 stars:>2`。HTTP 200。`total_count=84`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 23。规则留下的 `bad-llc` 和 `artex-forensics` 经人工剔除后，正文无新项目。`saltyfireball/bad-llc` 与 `gibletto/mvc2-naomi-dc` 同为 113 star。脚本把命中和未命中分成两份，没有保存这两条在接口里的先后，本次不补查、不猜测。其余三条按总 star 是 `Lucas-Qh-Lai/lumix-s5-all-in-one`（95）、`Statecraft-Labs/isometric-cities`（93）、`darkfibr/artex-forensics`（81）。`bad-llc` 昨日搜索是 113，本次仍是 113。`artex-forensics` 昨日搜索是 81，本次仍是 81。`mvc2-naomi-dc` 昨日是 111，本次是 113。`lumix-s5-all-in-one` 昨日是 88，本次是 95。`isometric-cities` 昨日是 93，本次仍是 93。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`saltyfireball/bad-llc`（总 star 113）。仓库名里的 `llc` 和描述里的 `bad.llc` 是网站域名，README 写这是 Bad Omen 的落地页，托管在 Cloudflare Pages，不是谐振变换器 LLC。正文不收。`darkfibr/artex-forensics`（总 star 81）。搜索描述末尾是 “Blackfish Security LLC”，README 标题是 “ARTEX Forensics — Blackfish Security LLC”，不是谐振变换器。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不因 README 里出现的字样跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`gibletto/mvc2-naomi-dc`（113）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（93；描述里的 DC 是城市示例，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（95；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证和刷写步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-07 stars:>2`。HTTP 200。`total_count=115`，返回 5，规则保留 3，未命中 2。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（697）、`jacobvm04/slam-dunk`（170）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）。`lingbot-map-v2` 昨日搜索是 688，本次是 697。`slam-dunk` 昨日搜索是 169，本次是 170。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（697）、`slam-dunk`（170）、`pulsar-echorec`（148）、`melodee-sample`（101）、`go2-rule-based-inspection-navigation`（69）。窗口起点从 2026-11-06 移到 2026-11-07，这三条的 `created_at` 都仍在新窗口内。
  - 名称和 topics 未命中：`keremimo/melodee-sample`（总 star 101；搜索描述写 “Melodee groovebox for the Akai MPC Sample”，描述里的 Akai MPC 不是强特征词，名称和话题也没有 `mpc`）。正文不收。昨日搜索是 101。`HighOnline46/pulsar-echorec`（总 star 148；描述是磁鼓回声插件，写了 motor speed wobble，空格写法不等于 `motor-control`）。正文不收。昨日搜索是 59，本次是 148，这是两次搜索的总 star，没有 24 小时新增字段。

### C. 领域常青（`pushed:>=2026-11-30 stars:>3`，`sort=stars`，`per_page=5`，`page=2`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-11-30 stars:>3`。HTTP 200。`total_count=1393`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=2`、`per_page=5`，本页是总结果里按总 star 排序后的第 6 到第 10 条。本查询正文：`wled/WLED`（19175）、`tinygo-org/tinygo`（18193）、`espressif/arduino-esp32`（17867）、`MarlinFirmware/Marlin`（17704）、`zephyrproject-rtos/zephyr`（17265）。`WLED` 的文件名是 `readme.md`，全文没有 ESP8266，话题仍含 esp8266。`zephyr` 的文件名是 `README.rst`。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-11-30 stars:>3`。HTTP 200。`total_count=10168`，返回 5，规则保留 2，未命中 2，排除清单 1。剩余配额 26。正文保留 `Leonxlnx/taste-skill`（126402）、`earendil-works/pi`（125899）。按总 star，本页顺序是 awesome-llm-apps、taste-skill、pi、agent-skills、impeccable。`page=2` 是总结果里的第 6 到第 10 条。`taste-skill` 靠话题 `ai-agents`。`pi` 话题为空，靠描述里的 LLM。`taste-skill` 仍是 2.5.1，页首新增 TasteCode 桌面程序的说明；检查宽度仍包括 1440、1024、768、390，检查器表还有 820。
  - 清单类排除：`Shubhamsaboo/awesome-llm-apps`（总 star 147083；名称含 awesome，描述是一份 AI 代理和示例应用合集）。脚本已排除，正文不收。它的总 star 高于 taste-skill。
  - 未命中：`addyosmani/agent-skills`（总 star 123063；描述是 “skills for AI coding agents”，空格写法不等于 `ai-agents`）。它的总 star 夹在 pi 和 impeccable 之间。`pbakaus/impeccable`（总 star 123010；描述是 “coding agent”，不等于 `ai-agents`）。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-11-30 stars:>3`。HTTP 200。`total_count=34`，返回 5，规则保留 2，排除清单 0，未命中 3。剩余配额 24。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。按总 star，本页顺序是 `wagiminator/ATmega-Transistor-Tester`（178）、`hexlet-volunteers/hexlet-sicp`（114）、`urbanogilson/SICAR`（104）、`sicap-pro/SICAP.ai`（96）、`OpenVVVF/Hardware`（29）。正文完整条目是元件测试仪（178）。OpenVVVF 的完整条目在电力电子，这里一行。
  - 名称词边界未命中：`hexlet-sicp`（114；名称 `sicp` 不等于 `sic`，描述是 SICP 的学习进度服务）、`SICAR`（104；名称 `SICAR` 不等于 `sic`，描述是获取 SICAR 文件的工具）、`SICAP.ai`（96；名称 `SICAP` 不等于 `sic`，描述是公共采购检索）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-11-30 stars:>3`。HTTP 200。`total_count=418`，返回 5，规则保留 1，未命中 4。剩余配额 22。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。本查询完整条目是 `syssi/esphome-jk-bms`（1065）。另有 1 条完整条目来自功率器件常青第 2 页：`OpenVVVF/Hardware`（29，话题含 traction-inverter）。它不在本查询本页。按总 star，本查询本页顺序是 `pnoker/iot-dc3`（1268）、`rordenlab/dcm2niix`（1213）、`syssi/esphome-jk-bms`（1065）、`DCMTK/dcmtk`（921）、`NVIDIA/DCGM`（827）。
  - 名称、话题和搜索描述未命中电力电子：`iot-dc3`（1268；名称 `dc3` 不等于 `dc-dc`。话题含 `modbus` 与 `ai-agents`，不在嵌入式和 AI 常青本页前 5，不跨节。README 里有微电网演示页，搜索描述和话题没有 `microgrid`，不按 README 改归类）。`dcm2niix`（1213；名称里的 dcm 不等于 `dc-dc`）。`dcmtk`（921；名称不等于 `dc-dc`）。`DCGM`（827；名称不等于 `dc-dc`）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-11-30 stars:>3`。HTTP 200。`total_count=271`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。正文保留 `MichaelGrupp/evo`（4380）、`introlab/rtabmap`（4147）、`SteveMacenski/slam_toolbox`（2750）。按总 star，本页顺序是 evo、rtabmap、bldc、awesome-robotics-libraries、slam_toolbox。`page=2` 是总结果里的第 6 到第 10 条。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`vedderb/bldc`（总 star 3602；描述是 “The VESC motor control firmware”，空格写法不等于 `motor-control`。名称 `bldc` 不在控制关键词表）。正文不收。`jslee02/awesome-robotics-libraries`（总 star 3133；名称含 awesome，话题含 slam）。脚本已按清单排除，正文不收。

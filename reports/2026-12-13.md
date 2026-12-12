# GitHub 领域日报 · 2026-12-13

生成时间：2026-12-13 07:32（北京时间）。数据拉取开始于 2026-12-13 07:32:35（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-13（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-06 及之后有推送、总 star > 3。轮换页 `page = (当年第 347 天 mod 4) + 1 = 4`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替编程代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender。领域：AI。总 star 19522，没有 24 小时新增数据。它仍是近 30 天新项目里星数最高的命中仓库。
2. [bve/OpenOSC](https://github.com/bve/OpenOSC) 给 ZT703S 和 ZT706S 手持示波表换上开源固件，让同一台仪器做示波器、万用表和信号发生器。领域：嵌入式 Embedded。总 star 1273，没有 24 小时新增数据。界面语言这次多了斯洛伐克语和意大利语。
3. [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com) 把拍下来的原理图变成可以一步步在面包板上搭出来的布局，并在通电前标出接反、缺电阻这类错误。领域：嵌入式 Embedded。总 star 274，没有 24 小时新增数据。它排到了语音笔记 `sky-memo` 的前面。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)，stars today 1638，是跨平台成人内容客户端，名称和描述都没有领域关键词，内容分类不展开。[Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) 仍是自动控制新项目里星数最高的仓库，总 star 765。昨日在自动控制新项目前 5 的 [schan-lab/Mobile-SLAM](https://github.com/schan-lab/Mobile-SLAM) 创建于 2026-11-12，落在本次窗口外，不猜它现在的总 star。

## A. 今日热度

Trending 页面解析到 12 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 12 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言这次是英语、德语、简体中文、俄语、西班牙语、乌克兰语、法语、斯洛伐克语和意大利语。构建要求写的是 PlatformIO，并写 ST 平台和 ARM 工具链钉在 `platformio.ini` 里、会自动装上。组件清单这次仍写 STM32CubeH7（CMSIS、HAL 和 USB Device 库）和 LVGL 9.6.0。话题含 `lvgl`、`stm32`、`stm32h7`、`embedded` 与 `firmware`。可选的 ESP32-C3 或 ESP32-S3 配套仍写在功能列表里，用来给 ZT703S 做 Wi-Fi 和蓝牙 SCPI，并写它按 ESP-IDF 构建；搜索话题没有 `esp32`。烧录步骤不写入正文。`created_at` 为 `2026-11-13T14:02:01Z`，落在窗口起点当天。
  - 领域：嵌入式 Embedded
  - 总 star：1273
- [MehaanM/Operation-Phantom32](https://github.com/MehaanM/Operation-Phantom32)
  - 说明：给 ESP32 做一套可在浏览器里烧录的无线安全研究固件，用持续集成覆盖多块板，而不是只留一份单文件示例。搜索描述写了网页仪表、浏览器烧录、13 块板，以及 1400 多个工具；其中点名的攻击手法不写入正文。README 把模块数写成 1465，测试徽章是 2113 项通过，覆盖率门槛是行 85%、分支 80%，许可证是 MIT，徽章写 PlatformIO 6.2.0。搜索接口的语言字段是 C。话题含 `esp32`、`esp32-c3`、`esp32-s3`、`embedded` 与 `firmware`。模块清单和烧录步骤不写入正文。`created_at` 为 `2026-11-14T22:05:21Z`。
  - 领域：嵌入式 Embedded
  - 总 star：353
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏。VirusTotal 徽章仍写 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。设置里的语言是英语或土耳其语。话题含 `esp32` 与 `esp32-s3`。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：294
- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 写 2026 年 12 月在读者没见过的图上量过：手绘大约 96%，计算机绘图大约 98%。这些是 README 的数字，不是本次实测。Hacker News 徽章写 2026 年 12 月 11 日上了首页。许可证是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：274
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；没有网络时录音留在卡上，队列每 30 秒再试一条，三次尝试后改名为 `failedNNN`、不再占队列，音频不删。三分钟没有按键、也没有翻页，就进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 `esp32` 与 `esp32-s3`；话题里的 `ai` 不是本次关键词。README 里出现的模型名不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：266
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：7147。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token 和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：19522
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s，显存仍是 22,398 / 24,576 MiB。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行这次表格里写了体积，正文不展开这三行。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：7147
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：6773
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个 Claude Code 代理在 GitHub 免费运行器上的 iOS 模拟器和 Android 模拟器里同时试用手机应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个代理、20 部手机。README 页首视频说明写那一次 LocalSend 录屏用了 14 种语言、一共报了 103 个问题；正文表格把同一次 LocalSend 写成 20 部手机、14 种语言、46 个不同缺陷、69 分钟、4.62 美元。另写每次大约每个手机 0.15 到 0.55 美元。这些是 README 对那次演示和那些运行的说法，不是本次实测。话题含 `llm` 与 `ai-agents`。许可证是 MIT。安装和启动命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：4412
- [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron)
  - 说明：在 AWS Trainium 上做生产用的大模型推理，让并发升高之后每个用户还能分到 token，而不是只在单用户基准上看起来快。搜索描述是 “Performance-engineered production LLM inference engine and NKI kernel stack for AWS Trainium, built on vLLM.” README 写目前服务的是 Amazon Ergo，1.1T 参数的混合专家模型，512K 上下文，放在一台 `trn2.48xlarge`（16 块 Trainium2）上。表里 12 月 5–6 日基线的 P90 token/秒/用户是：C1 14.0、C4 11.5、C8 4.34、C16 0.97、C24 0.57、C32 0.46。12 月 10 日标成初步结果的 decode buckets 写 C1 19.9、C4 12.8，并写这是另一台机器、C1 和 C4 各有 1 次 profiling 错误，还没有做同机对照。这些是 README 的数字，不是本次实测。话题含 `llm-inference`（按词边界计入 `llm`）与 `pytorch`。话题里的 `vllm` 不等于 `llm`。安装和启动命令不写入正文。`created_at` 为 `2026-12-05T14:06:06Z`。
  - 领域：AI
  - 总 star：3476
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：765。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：把流式三维重建做成可以边走边更新的模型，用来在长轨迹上维持一张几何一致的地图，而不是每来一帧就从头重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 表 2 仍写序列平均、Sim(3) 对齐后的绝对轨迹误差：KITTI 17.56 米、VBR 17.01 米、Oxford Spires 6.17 米，并写这是在线流式设定。这些是 README 引用技术报告的数字，不是本次实测。许可证是 CC BY-NC 4.0，arXiv 编号 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。话题里的 `3d-vision` 不等于 `computer-vision`。安装和数据准备步骤不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：765
- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、走得很长的视觉惯性里程计补上相机标定漂移和陀螺仪内参，让离线光束法平差在野外长轨迹上不再停在公开提交的那一档。搜索描述是 “SLAM Dunk: A recipe for long horizon egocentric SLAM in the wild”。README 写在 LaMAria 训练集上，把这两项放进平差后，控制点分数从 69.1 升到 82.4，并写测试集上与 Aria 的 SLAM 打平，五个类里有三个超过它，UZH-FPV 排行榜排第二。这些是 README 的说法，不是本次实测。许可证写的是 AGPL-3.0-only。话题为空，靠仓库名里的 slam 计入。运行命令不写入正文。`created_at` 为 `2026-11-13T01:47:26Z`，落在窗口起点当天。
  - 领域：自动控制 Control
  - 总 star：171
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：让 Unitree Go2 四足机器人按事先量好的地图和规则巡检，在室内和室外沿规划好的观察点走，而不是每次都现场重新搜一条路。搜索描述是 “Rule-based navigation for indoor and outdoor quadruped inspection”。README 徽章写现场栈是 ROS 2 Humble，仿真是 MuJoCo 3.10.0，路线审计是 Python 3.11；搜索话题没有 `ros2`。同一页写一段 1,040 秒的室内重放，把 IMU 轴旋转和横滚俯仰融合权重一起改掉之后，估计轨迹的垂直跨度从 5.97 米降到 0.89 米。室内实测任务标成 22/22 次采集，室外仿真标成 8/8 个巡检点并返回；另一段室内仿真写在记录到的接触处停下，当时是 4/22 个观测点、193.258 秒。这些是 README 的说法，不是本次实测。许可证写明不授予一般的修改和再分发权利。话题含 `slam`。路线计算和部署步骤不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 4 页，本页是各查询按总 star 排序后的第 16 到第 20 条。

### 嵌入式 Embedded

- [platformio/platformio-core](https://github.com/platformio/platformio-core)
  - 说明：给嵌入式软件准备一套跨平台的构建和调试环境，用同一套工程描述去编不同架构的固件，而不必为每块板另维护一条工具链。搜索描述是 “Your Gateway to Embedded Software Development Excellence”。README 写许可证是 Apache 2.0，并写它包含跨平台 IDE、统一调试器、静态分析和远程单元测试。话题含 `embedded`、`rtos`、`esp32`、`firmware` 与 `risc-v`；话题 `zephyr-rtos` 按词边界计入 `zephyr`。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9682
- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader)
  - 说明：给几款墨水屏阅读器换上可以自己改的固件，用来读 EPUB 和做书架，而不被原厂功能卡住。搜索描述是 “Open-source e-reader firmware”。README 写目前跑在基于 ESP32-C3 的 Xteink X4 和 X3、基于 ESP32-S3 的若干阅读器和开发板，以及基于 ESP32-C61 的 OnePage Reader。阅读引擎写了 EPUB 2/3。话题含 `esp32` 与 `firmware`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9223
- [meshtastic/firmware](https://github.com/meshtastic/firmware)
  - 说明：给 Meshtastic 提供设备固件，用 LoRa 组一个不靠蜂窝和互联网的远距离网格，用来在户外或应急时传文字、位置和遥测。搜索描述写的就是这个开源、离网的网格通信系统。README 概述写支持 ESP32、nRF52、RP2040/RP2350 和 Linux。话题含 `esp32` 与 `stm32`，仓库名含 `firmware`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：8727
- [BruceDevices/firmware](https://github.com/BruceDevices/firmware)
  - 说明：给 ESP32 准备一套便携的安全测试固件，搜索描述是 “Predatory ESP32 Firmware”。README 写它面向 M5Stack、LILYGO 等板子。话题含 `embedded`；话题 `esp32-s3` 与 `esp32-c5` 按词边界计入 `esp32`。功能清单和烧录命令不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：7638
- [FastLED/FastLED](https://github.com/FastLED/FastLED)
  - 说明：用一个库驱动可寻址彩灯，让 Arduino、ESP32 和其他小板子不必为每种灯珠各写一套时序。搜索描述写的是 Arduino 上的彩色 LED 动画库，并请把求助转到 Reddit。README 标题写它覆盖嵌入式和 Arduino，并写高端设备上可以带 30,000 颗以上的灯、自己排在 Arduino 库的第二名。这些是 README 的说法，不是本次实测。话题含 `embedded` 与 `esp32`。示例代码不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：7544

### AI

- [pytorch/pytorch](https://github.com/pytorch/pytorch)
  - 说明：用 Python 做张量计算和动态神经网络，把 GPU 加速和基于磁带的自动微分放在同一套库里，让研究和训练不用先手写求导。搜索描述是 “Tensors and Dynamic neural networks in Python with strong GPU acceleration”。README 把这两点写成它的两个高层能力，并写可以接着用 NumPy、SciPy 和 Cython 扩展。仓库名 pytorch 计入。话题里没有单独的 pytorch 标签。安装步骤不写入正文。
  - 领域：AI
  - 总 star：105947
- [vllm-project/vllm](https://github.com/vllm-project/vllm)
  - 说明：把大模型推理服务做成高吞吐、省显存的在线系统，让进来的请求可以连续组批，注意力的键值缓存按页管理，而不必为每条请求预留一整块显存。搜索描述是 “A high-throughput and memory-efficient inference and serving engine for LLMs”。README 副标题写 “Easy, fast, and cheap LLM serving for everyone”，并点名 PagedAttention、连续组批、分块预填充和前缀缓存。名称 `vllm` 不等于 `llm`，描述里的 LLMs 也不等于 `llm`；话题含 `llm`、`pytorch` 与 `transformer`，因此计入。论文链接是 arXiv 2309.06180。安装步骤不写入正文。
  - 领域：AI
  - 总 star：98739
- [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)
  - 说明：让编程助手按一条流水线把选题、素材、配音和成片接起来，用来做完整的视频，而不是只生成一段镜头。搜索描述写 12 条生产流水线、100 多个工具、700 多个代理技能和制作知识文件。README 正文写 10 条以上流水线，表格从 Animated Explainer 到 Talking Head 列出 11 行，技能文件仍写 700 个以上。话题 `stable-diffusion` 按词边界计入 `diffusion`。运行步骤不写入正文。
  - 领域：AI
  - 总 star：87211
- [ruvnet/ruflo](https://github.com/ruvnet/ruflo)
  - 说明：给 Claude Code 和 Codex 做一层代理编排，用来把多个代理组成可以记住上下文的工作流，而不必每次从零接工具。搜索描述写的是多智能体编排、自适应记忆，以及和 Claude Code、Codex、Hermes 的集成。README 标题写它是给 Claude Code 和 Codex 的代理元框架，许可证徽章是 MIT。下载徽章写自 2025-10-01 起、在 429 个包上观察到 1.2095 亿次 npm 下载事件，核对日期写 2026-11-16，并写这是下界、不是独立用户。这是徽章上的说法，不是本次实测。话题含 `ai-agents`。描述里的 RAG 不是本次关键词，不另计。话题里的 mcp 也不是。接入步骤不写入正文。
  - 领域：AI
  - 总 star：84181

### 功率器件 Power Devices

本日这一页没有以功率器件为最贴近领域的完整条目。

### 电力电子电源 Power Supply

- [springfall2008/batpred](https://github.com/springfall2008/batpred)
  - 说明：在 Home Assistant 里预测家用电池该何时充放电，并按电价去调度，免得逆变器各自为政。搜索描述是 “Home battery prediction and charging automation for Home Assistant, supporting many inverter types”。README 点名的品牌包括 GivEnergy、Solis、Huawei、SolarEdge、SigEnergy、FoxESS、Sofar 和 Tesla Powerwall，并写个人使用仍是开源，另外有一个付费的云端版本。话题 `solax-inverter` 按词边界计入 `inverter`；话题 `solis-pv-inverters` 是复数，不等于 `inverter`。描述里的 “inverter types” 也计入 `inverter`。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：393
- [patman15/BMS_BLE-HA](https://github.com/patman15/BMS_BLE-HA)
  - 说明：在 Home Assistant 里读取蓝牙电池管理系统的单体电压和状态，用来看远程电池健不健康，而不必为每一种表再写一套集成。搜索描述写的就是从 Home Assistant 监测低功耗蓝牙 BMS。README 写装好后不用再配置，可以用 ESPHome 蓝牙代理把覆盖范围拉远，并写测试覆盖率 100%。这些是 README 的说法。话题含 `jikong-bms`，按词边界计入 `bms`。搜索话题没有 `esp32`，不跨到嵌入式。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：385

### 自动控制 Control

- [ROBOTIS-GIT/turtlebot3](https://github.com/ROBOTIS-GIT/turtlebot3)
  - 说明：给 TurtleBot3 这台小型移动机器人提供 ROS 软件包，用来做移动、导航和 SLAM 实验。搜索描述是 “ROS packages for Turtlebot3”。README 没有写 ROS 2，正文不把它写成 ROS 2。话题含 `ros` 与 `slam`，没有 `ros2`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2115
- [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
  - 说明：用一套 Python 仿真和一本放在仓库里的开放教材，把定位、建图、路径和感知接成同一辆自动驾驶的例子，用来换算法而不是只看孤立的演示。搜索描述是 “Learn autonomous driving by building it: Python simulations and an open textbook where one self-driving system grows chapter by chapter.” README 写定位一章里 EKF、UKF 和粒子滤波跑同一条路线，DOI 是 10.5281/zenodo.24722072。这是仓库自己的教材和仿真，不是外部公开课清单，正文保留。话题含 `slam` 与 `kalman-filter`。话题 `model-predictive-control` 不等于 `mpc`。运行步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1983
- [google-deepmind/mujoco_mpc](https://github.com/google-deepmind/mujoco_mpc)
  - 说明：在 MuJoCo 里做实时预测控制，用来交互式地编写和求解机器人任务，而不必先手写一套最优控制求解器。搜索描述是 “Real-time behaviour synthesis with MuJoCo, using Predictive Control”。README 写它由 Google DeepMind 开发，基于打靶的规划器里包括 iLQG、梯度下降，以及不用导数的 Predictive Sampling。论文链接是 arXiv 2212.00541。话题含 `mpc` 与 `motor-control`。`motor-control` 不等于 `motor-drive`，不跨到电力电子。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1794

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）和 lingbot-map-v2（自动控制完整，AI 一行）。常青本页没有再跨节的仓库。visual-slam-roadmap 同时有 slam 与 computer-vision，剔除后不在 AI 留一行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200，文件名都是 `README.md`：`bve/OpenOSC`、`MehaanM/Operation-Phantom32`、`melihkoray/phosphor`、`boraiks/circuitplan.com`、`sunsky007007-tech/sky-memo`、`platformio/platformio-core`、`crosspoint-reader/crosspoint-reader`、`meshtastic/firmware`、`BruceDevices/firmware`、`FastLED/FastLED`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`Covex-Code/covex-neuron`、`pytorch/pytorch`、`vllm-project/vllm`、`OpenMontageInc/OpenMontage`、`ruvnet/ruflo`、`springfall2008/batpred`、`patman15/BMS_BLE-HA`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`walmfml88886666/go2-rule-based-inspection-navigation`、`ROBOTIS-GIT/turtlebot3`、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`、`google-deepmind/mujoco_mpc`、`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`、`sadhub10/SIC-2026-Aulas-Pa-C-y-Pa-D`、`changh95/visual-slam-roadmap`、`SICKAG/sick_safevisionary_base`、`ufoptg/MuSicX`、`career-ops-hq/career-ops`。`platformio-core` 这次返回的文件名是 `README.md`。`Operation-Phantom32` 与 `BruceDevices/firmware` 的攻击手法、功能清单和烧录命令未写入正文。`artex-forensics` 未读取 README，漏洞细节未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`Luminol`、`lumix-s5-all-in-one`、`cvs2-naomi-dc`、`3DCodeFactory`、`Afterfield`、`OrthoSLAM`、`fake-sick-script-portable`、`sicterm`、`sich-firmware`、`kbv-it-sicherheit-template`、`3dcitydb`、`dcs-bios`、`dcmjs` 与 awesome 技能镜像未读取 README，按搜索描述和名称词边界判断。`OpenOSC`、`phosphor`、`sky-memo`、`circuitplan`、`platformio`、`crosspoint`、`meshtastic`、`FastLED`、`sculta`、`opengame`、`mobile-agent-testers`、`covex-neuron`、`pytorch`、`vllm`、`OpenMontage`、`ruflo`、`lingbot-map-v2`、`slam-dunk`、`go2`、`batpred`、`BMS_BLE-HA`、`turtlebot3`、`AutonomousVehicleControlBeginnersGuide`、`mujoco_mpc` 的烧录、安装、装配或运行步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 12 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 12 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 12 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`mksglu/context-mode` 37876→37877，`zed-industries/gpui` 5984→5985，`BaaRai/ARTEX` 39156→39158，`cloudflare/security-audit-skill` 86273→86274，`koala73/worldmonitor` 93502→93503，`CopilotKit/OpenBot` 15515→15516，`DietrichGebert/ponytail` 210571→210573，`twobirdsfly/Hentai-Park` 9779→9781。`langbot-app/LangBot`（23885，926）、`PathOfBuildingCommunity/PathOfBuilding-PoE2`（2190，108）、`NousResearch/hermes-agent`（271113，336）、`weave-os/router`（6284，293）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 12 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`twobirdsfly/Hentai-Park`（9779，1638；跨平台成人内容客户端，内容分类不展开）、`cloudflare/security-audit-skill`（86273，1418；“coding-agent skill” 不等于 `ai-agents`，没有 `llm`；审计步骤不写入正文）、`mksglu/context-mode`（37876，1273；“coding agent's” 不等于 `ai-agents`，描述末尾的 Zero telemetry 不是 zephyr）、`DietrichGebert/ponytail`（210571，1110；“your AI agent” 是空格写法，不等于 `ai-agents`，没有 `llm`）、`BaaRai/ARTEX`（39156，1068；描述是自主渗透测试系统，没有 `llm`，“AI autonomous” 不等于 `ai-agents`；测试手法不写入正文）、`langbot-app/LangBot`（23885，926；“AI agents” 是空格写法，不等于 `ai-agents`；描述里的 ChatGPT、DeepSeek、Claude、Gemini 不是 `llm`）、`zed-industries/gpui`（5984，648；Rust 的界面框架）、`koala73/worldmonitor`（93502，608；实时地缘看板，描述里的 MCP 是裸 mcp，不是本次关键词）、`NousResearch/hermes-agent`（271113，336；“The agent that grows with you” 没有 `llm`，也不等于 `ai-agents`）、`weave-os/router`（6284，293；给代理系统做模型路由，描述没有 `llm`）、`CopilotKit/OpenBot`（15515，223；“AI bots” 不等于 `ai-agents`，没有 `llm`）、`PathOfBuildingCommunity/PathOfBuilding-PoE2`（2190，108；描述为空）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-13 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-13 stars:>2`。HTTP 200。`total_count=470`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（1273）、`MehaanM/Operation-Phantom32`（353）、`melihkoray/phosphor`（294）、`boraiks/circuitplan.com`（274）、`sunsky007007-tech/sky-memo`（266）。窗口起点从 2026-11-12 移到 2026-11-13。昨日嵌入式前 5 的 `created_at` 都不早于 2026-11-13，没有因为窗口左移被排除。昨日搜索总 star 是 OpenOSC 1244、Phantom32 298、phosphor 290、sky-memo 256、circuitplan 236。今日同一批仓库是 1273、353、294、274、266，circuitplan 排到 sky-memo 前面。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`OpenOSC` 的 `created_at` 为 `2026-11-13T14:02:01Z`，落在窗口起点当天。界面语言比昨日报告多了斯洛伐克语和意大利语。组件清单仍写 STM32CubeH7 与 LVGL 9.6.0；配套仍写 ESP32-C3 或 ESP32-S3，搜索话题没有 esp32。`phosphor` 与 `sky-memo` 的话题 `esp32-s3` 按词边界计入 esp32。`Operation-Phantom32` 的话题 `esp32-c3`、`esp32-s3` 同样计入。搜索描述这次写 1400 多个工具，README 写 1465 个模块；手法未写入正文。`circuitplan` 靠话题 `esp32`。`sky-memo` 的话题 `ai` 不是关键词。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（7147，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-13 stars:>2`。HTTP 200。`total_count=2910`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（19522）、`alesha-pro/llm.asm`（7147）、`nexu-io/opengame`（6773）、`pierridotite/mobile-agent-testers`（4412）、`Covex-Code/covex-neuron`（3476）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。窗口起点从 2026-11-12 移到 2026-11-13。昨日前 5 的 `created_at` 都晚于 2026-11-12，没有因为窗口左移被排除。昨日搜索总 star 是 sculta 18447、llm.asm 7055、opengame 6705、mobile-agent-testers 4358、covex-neuron 3372。今日是 19522、7147、6773、4412、3476。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的搜索描述仍写 Tiny C 与热重载；01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6。00 行的体积列这次没有写出字节数。04 到 06 行表格里写了体积，正文不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。`covex-neuron` 靠话题 `llm-inference` 计入 `llm`，话题里的 `vllm` 不等于 `llm`。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（765，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-13 stars:>2`。HTTP 200。`total_count=8`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 25。`total_count=8`，接口只给了前 5 条，第 6 到第 8 条未猜测。昨日 `total_count=9`。规则留下的两条经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 排在这 5 条的最前。其余四条都是 4 星：`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`。脚本把命中和未命中分成两份列表，没有保存这四条在接口里的先后，本次不补查、不猜测。昨日搜索里 fake-sick 是 19，本次仍是 19。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；搜索描述为空，名称 `SIC-Ecommerce` 按词边界命中 `sic`，`created_at` 为 `2026-12-03T06:07:33Z`）。README 标题是电商销售分析和推荐仪表板，写大约 23 万条订单行、550 个产品和 22 个类目，不是碳化硅器件。正文不收。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，与碳化硅无关）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-13 stars:>2`。HTTP 200。`total_count=94`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 23。规则留下的 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（306）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（117）、`darkfibr/artex-forensics`（81）、`gibletto/cvs2-naomi-dc`（76）、`3DCodeFactory/3DCodeFactory`（73）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-12 移到 2026-11-13。昨日搜索总 star 是 Luminol 301、lumix 117、isometric-cities 92、artex 81、cvs2-naomi-dc 75。今日是 306、117、81、76、73。这是两次搜索的总 star，没有 24 小时新增字段。昨日在前 5 的 `Statecraft-Labs/isometric-cities` 本次不在，不猜它现在的总 star。`3DCodeFactory` 新进入返回的 5 条。
  - 人工剔除：`darkfibr/artex-forensics`（总 star 81）。搜索描述末尾是 “Blackfish Security LLC”，不是谐振变换器。本次没有读取它的 README。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（306）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。刷写和解锁步骤不写入正文。`gibletto/cvs2-naomi-dc`（76）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`3DCodeFactory/3DCodeFactory`（73；描述是 “3D Code Agents”，不等于 `ai-agents`，名称里也没有 `dc-dc`）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（117；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证和刷写步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-13 stars:>2`。HTTP 200。`total_count=105`，返回 5，规则保留 3，未命中 2。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（765）、`jacobvm04/slam-dunk`（171）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）。`lingbot-map-v2` 昨日搜索是 759，本次是 765。`slam-dunk` 昨日搜索是 170，本次是 171。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（765）、`slam-dunk`（171）、`go2-rule-based-inspection-navigation`（69）、`Sixxxb/Afterfield`（53）、`tum-vision/OrthoSLAM`（49）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-12 移到 2026-11-13。`slam-dunk` 的 `created_at` 为 `2026-11-13T01:47:26Z`，落在窗口起点当天，仍在结果里。昨日在前 5 的 `schan-lab/Mobile-SLAM` 创建于 `2026-11-12T01:28:36Z`，落在窗口外，昨日搜索总 star 是 53，不猜它现在的总 star。`Afterfield` 昨日搜索是 50，本次是 53。`OrthoSLAM` 昨日不在前 5、当时记录 49，本次返回的就是 49。
  - 名称和 topics 未命中：`Sixxxb/Afterfield`（总 star 53；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 49；名称 `OrthoSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述以 OrthoSLAM 开头，没有单独的 slam）。正文不收。

### C. 领域常青（`pushed:>=2026-12-06 stars:>3`，`sort=stars`，`per_page=5`，`page=4`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-06 stars:>3`。HTTP 200。`total_count=1381`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=4`、`per_page=5`，本页是总结果里按总 star 排序后的第 16 到第 20 条。本查询正文：`platformio/platformio-core`（9682）、`crosspoint-reader/crosspoint-reader`（9223）、`meshtastic/firmware`（8727）、`BruceDevices/firmware`（7638）、`FastLED/FastLED`（7544）。上次第 4 页写在 2026-12-09 的报告里，当时是 espectre 9950、platformio-core 9660、crosspoint-reader 9162、meshtastic/firmware 8708、BruceDevices/firmware 7584。`francescopace/espectre` 这次不在本页，不猜它现在的总 star。`FastLED` 新进入本页。两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`platformio` 的话题 `zephyr-rtos` 按词边界计入 zephyr。`BruceDevices/firmware` 的话题 `esp32-c5`、`esp32-s3` 按词边界计入 esp32，功能清单和烧录命令不写入正文。`platformio-core` 这次 README API 返回的文件名是 `README.md`。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-06 stars:>3`。HTTP 200。`total_count=10494`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `pytorch/pytorch`（105947）、`vllm-project/vllm`（98739）、`OpenMontageInc/OpenMontage`（87211）、`ruvnet/ruflo`（84181）。按总 star，本页顺序是 pytorch、vllm、career-ops、OpenMontage、ruflo。`page=4` 是总结果里的第 16 到第 20 条。`pytorch` 靠仓库名。`vllm` 的名称不等于 `llm`，描述里的 LLMs 也不等于 `llm`，靠话题 `llm`、`pytorch` 与 `transformer`。`OpenMontage` 靠话题 `stable-diffusion`。`ruflo` 靠话题 `ai-agents`。上次第 4 页（2026-12-09）的正文是 LLMs-from-scratch 109729、pytorch 106051、vllm 98511、OpenMontage 86397，未命中的 career-ops 是 87416。`rasbt/LLMs-from-scratch` 这次不在本页，不猜它现在的总 star。`ruflo` 新进入本页。两处都是总 star，没有 24 小时字段。昨日第 3 页的 pytorch 是 105928，今日第 4 页是 105947，正文用本次搜索数字。`OpenMontage` 搜索描述写 12 条流水线，README 写 10 条以上，表格 11 行。
  - 未命中：`career-ops-hq/career-ops`（总 star 88118；描述是 “Open-source AI job search agent”，空格写法 “AI job search agent” 不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 vllm 和 OpenMontage 之间。上次第 4 页它是 87416。两处都是总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-06 stars:>3`。HTTP 200。`total_count=33`，返回 5，规则保留 1，排除清单 1，未命中 3。剩余配额 24。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条，不是失败。返回的 5 条里，星数最高的是 11 星的 `satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`，其次是 9 星的 `ufoptg/MuSicX`，然后是两条 7 星：`carhensi/kbv-it-sicherheit-template` 与 `sadhub10/SIC-2026-Aulas-Pa-C-y-Pa-D`，再是 6 星的 `SICKAG/sick_safevisionary_base`。两条 7 星的接口先后没有另存，未补查。规则留下的课堂笔记本经人工剔除后，本页没有以功率器件为最贴近领域的完整条目。上次第 4 页（2026-12-09）是 SickGear.Docker 13、linuxserver/docker-sickgear 12、同一只技能镜像 11、MuSicX 8、SIC-2026 7。`SickGear/SickGear.Docker` 与 `linuxserver/docker-sickgear` 这次不在返回的 5 条里，不猜它们现在的总 star。技能镜像两次都是 11，SIC-2026 两次都是 7，MuSicX 从 8 到 9。这是总 star，没有 24 小时字段。`total_count` 上次第 4 页是 35，本次是 33。
  - 人工剔除：`sadhub10/SIC-2026-Aulas-Pa-C-y-Pa-D`（总 star 7；搜索描述为空，名称含 `SIC`）。README 标题是 Samsung Innovation Campus 2026 的课堂材料，并仍有一处写 SIC 2025。这是课堂笔记本，不是碳化硅器件。正文不收。
  - 清单类排除：`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（总 star 11；名称含 awesome，搜索描述为空）。脚本已排除，正文不收。名称里的 sickn33 不等于 `sic`。
  - 名称词边界未命中：`MuSicX`（9；名称 `MuSicX` 不等于 `sic`。搜索描述是带 Spotify 集成的 YouTube Music 客户端）。`kbv-it-sicherheit-template`（7；名称没有 `sic`。搜索描述是给诊所用的 IT 安全文档模板，未读 README）。`sick_safevisionary_base`（6；名称 `SICK` 不等于 `sic`。搜索描述是 SICK safeVisionary 三维相机的 C++ 驱动。README 写支持的是 safeVisionary2，配置步骤不写入正文）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-06 stars:>3`。HTTP 200。`total_count=430`，返回 5，规则保留 2，未命中 3。剩余配额 22。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条。本查询完整条目是 `springfall2008/batpred`（393）和 `patman15/BMS_BLE-HA`（385）。按总 star，本查询本页顺序是 `3dcitydb/3dcitydb`（491）、`DCS-Skunkworks/dcs-bios`（444）、batpred（393）、BMS_BLE-HA（385）、`dcmjs-org/dcmjs`（359）。星数各不相同，顺序由总 star 决定。上次第 4 页（2026-12-09）是 dcm4chee-arc-light 509、3dcitydb 492、dcs-bios 444、batpred 391、BMS_BLE-HA 385。`dcm4che/dcm4chee-arc-light` 这次不在本页，不猜它现在的总 star。`dcmjs` 新进入本页。两处都是总 star，没有 24 小时字段。dcs-bios 两次都是 444，BMS_BLE-HA 两次都是 385。
  - 名称、话题和搜索描述未命中电力电子：`3dcitydb`（491；名称里的 3dc 不等于 `dc-dc`，描述是 CityGML 数据库）、`dcs-bios`（444；名称里的 dcs 不等于 `dc-dc`，描述是 DCS 的数据导出工具）、`dcmjs`（359；名称里的 dcm 不等于 `dc-dc`，描述是用 JavaScript 处理 DICOM）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-06 stars:>3`。HTTP 200。`total_count=289`，返回 5，规则保留 4，排除清单 0，未命中 1。剩余配额 29。正文保留 `ROBOTIS-GIT/turtlebot3`（2115）、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`（1983）、`google-deepmind/mujoco_mpc`（1794）。按总 star，本查询本页顺序是 turtlebot3、AutonomousVehicleControlBeginnersGuide、cuVSLAM、visual-slam-roadmap、mujoco_mpc。`page=4` 是总结果里的第 16 到第 20 条。上次第 4 页（2026-12-09）的正文是 mujoco_mpc 1785、symforce 1660、pypose 1628，未命中的 cuVSLAM 是 1944，人工剔除的 visual-slam-roadmap 是 1840。`symforce-org/symforce` 与 `pypose/pypose` 这次不在本页，不猜它们现在的总 star。turtlebot3 与那本教材新进入本页。昨日第 3 页的 turtlebot3 也是 2115，正文用本次搜索数字。两处都是总 star，没有 24 小时字段。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`changh95/visual-slam-roadmap`（总 star 1842；话题含 awesome 与 awesome-list，也含 slam 与 computer-vision）。README 标题是 “Visual-SLAM Developer Roadmap - 2026”，写的是从入门到能做视觉 SLAM 的学习路线，不是可运行的建图程序。脚本只检查仓库名里的 awesome，这次没有排除，人工按 awesome 合集和学习路线剔除。剔除后不在 AI 留一行。上次第 4 页它是 1840。
  - 名称未命中：`nvidia-isaac/cuVSLAM`（总 star 1948；名称 `cuVSLAM` 按词边界不等于 `slam`。描述里的 “SLAM” 不在强特征描述词里）。正文不收。上次第 4 页它是 1944。

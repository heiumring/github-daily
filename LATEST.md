# GitHub 领域日报 · 2026-12-05

生成时间：2026-12-05 07:33（北京时间）。数据拉取开始于 2026-12-05 07:33:40（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-05（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-11-28 及之后有推送、总 star > 3。轮换页 `page = (当年第 339 天 mod 4) + 1 = 4`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [wrong-nebula/forma](https://github.com/wrong-nebula/forma) 用一个纯 Rust 的小程序替代理做三维建模，免得为了布尔运算和预览去拉起无界面的 Blender；总 star 7671，没有 24 小时新增数据。它是近 30 天新项目里星数最高的命中仓库。
2. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 搜索描述改成从 UEFI 直接在单张 RTX 3090 上跑 Qwen4，不经过 Linux 和 CUDA；总 star 5831，没有 24 小时新增数据。今日热度没有命中领域，这条是新项目里说明变化最大的仓库。
3. [bve/OpenOSC](https://github.com/bve/OpenOSC) 给 ZT703S 和 ZT706S 手持示波表换开源固件，同一台仪器做示波器、万用表和信号发生器；总 star 917，没有 24 小时新增数据。这是近 30 天嵌入式新项目里星数最高的命中仓库。

## A. 今日热度

Trending 页面解析到 10 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 10 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言有英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语。`vendor/` 里写明 STM32CubeH7 与 LVGL 9.6.0，并写有一个可选的 ESP32-C3 配套，用来做 Wi-Fi 和蓝牙 SCPI；搜索话题没有 esp32。烧录步骤不写入正文。话题含 embedded、stm32 与 firmware。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：917
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；v2.0.0 一节写 Play 菜单里有三款游戏，正文点到的是靠敲桌子操作的 21，以及灯塔看守。VirusTotal 徽章写的是 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 esp32 与 esp32-s3。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：261
- [PopaSpinka/PopkaStudio](https://github.com/PopaSpinka/PopkaStudio)
  - 说明：在浏览器里给 ESP32 的表和屏设计界面，预览用的是板子自己的代码编译成的 WebAssembly，按下 Load 才会把刚好包含这些界面的固件写到板子上。搜索描述写的就是在浏览器里设计表盘，并在真表上一次看到结果。README 列出的板子包括 1.75 英寸圆表、7 英寸 ESP32-P4 屏、4 英寸方屏、2.06 英寸矩形表和 1.47 英寸 ESP32-C6 屏；社区板有 3.5 英寸 WT32-SC01 Plus、GUITION 的 4 英寸方屏（标成 2.9 新增）和 1.8 英寸矩形 AMOLED。Windows 支持标成 2.8 新增。标成 3.0 新增的有 iPhone 配套应用、自己摆的快捷设置、扫地机界面、点阵变形表盘，以及 2.06 英寸表上不插线的 Load 和 Live。同一段写按下 Load 之后，板子上的固件以每秒 60 帧运行。话题含 embedded、esp32 与 esp32-s3；`embedded-ui` 按词边界计入 embedded。烧录步骤不写入正文。`created_at` 为 `2026-11-05T20:36:25Z`，落在窗口起点当天。
  - 领域：嵌入式 Embedded
  - 总 star：208
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机。README 写固件是 ESP-IDF 加 LVGL，手刷示例路径里写的是 `esp-idf-v5.5.1`；屏是 4.3 英寸 B 款、800×480 电容触摸，只连 2.4 GHz Wi-Fi。Windows 上的配套程序负责把电脑数据送过来，时钟和天气在电脑关机后仍由板子自己显示。README 的目录里还有 Codex、Antigravity、GitHub 贡献图，以及 Plex 或 Jellyfin。描述里的 Claude Code 不是 llm，不跨到 AI。话题为空，靠描述里的 ESP32 计入。烧录步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：198
- [elitehomeznoida20-blip/dma-firmware-customization](https://github.com/elitehomeznoida20-blip/dma-firmware-customization)
  - 说明：仓库自称是一份给安全研究用的硬件混淆指南，对象是 PCIe DMA 固件。搜索描述是 “Hardware Obfuscation Guide: PCIe DMA Firmware Customization for Security Research”，README 标题是 “DMA Firmware Customization Framework for Windows”。正文不写配置、构建和改写步骤。话题含 embedded 与 esp32，仓库名含 firmware，因此归入嵌入式；README 全文没有 ESP32，不把话题里的 esp32 写成这块板的主控。话题里同时有 adc、battery-monitor、hub75、oled 等和这份说明对不上的标签，也有 xilinx-vivado。`created_at` 为 `2026-11-26T21:01:17Z`。
  - 领域：嵌入式 Embedded
  - 总 star：165
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：5831。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/forma](https://github.com/wrong-nebula/forma)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述写 “A 1.2 MB pure-Rust rewrite of headless Blender”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token 和内存数字都是 README 的说法，不是本次实测。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：7671
- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，对话不必按次送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡上跑。图注写这个模型的 2-bit 文件是 39 GB；常用专家留在 12 GB 显卡上，有时用到的放在 64 GB 内存，很少用到的放在固态硬盘。速度表的列是笔记本 RTX 4070（8 GB）、RTX 3060（12 GB）和 RTX 5090（32 GB）。Qwen3.8-Flash-Next 这一行，RTX 3060 是 45.5，RTX 5090 是 179，单位是表头写的每秒 token。2026 年 12 月的更新写 PolyStrata v0.2.20-poly.10 加上 Qwen4-35B-A3B：8 GB NVIDIA 显存上限下，128K 上下文是 82–94 token/s；RTX 4090 D 24 GB 上到 256K 是 131–191 token/s；Apple M5 Ultra 上 256K 是 105 token/s。2026 年 11 月的更新仍写 Inkling 2 Mini，8 GB 笔记本显卡最高 53 token/s，12 GB 的 RTX 3060 是 68 token/s，RTX 5090 是 196 token/s。这些数字是 README 的说法，不是本次实测。话题 `local-llm` 按词边界计入 llm。话题里的 mcp 不是本次 AI 关键词，不另计。`created_at` 为 `2026-11-10T03:50:38Z`。
  - 领域：AI
  - 总 star：6109
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；64K 上下文的显存占用写成 22,398 / 24,576 MiB。这些是 README 的说法，不是本次实测。同一页的表格还列出较小的 CPU 部分：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。表里另外三行不展开。话题含 llm 与 transformer，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：5831
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把已经在用的编程代理接成一个做游戏的工作室，从一个想法走到能玩的小游戏，并带一批可以改的模板。搜索描述写 100 个以上可 remix 的游戏、20 个以上编程代理。README 写的是 25 个内置可玩模板、22 个本地代理，英雄图的替代文字也是这两个数；本次读到的 README 里没有 “100+”。徽章要求 Node.js 22.18 及以上，正文写 CI 钉在 Node.js 26.11.1。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。安装命令不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：5453
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个编程代理在 GitHub 的免费运行器上各管一台手机模拟器，并行点开同一个应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个测试员、20 台不同的手机。README 写每个测试员是一个 Claude Code 代理，配一台 iOS 模拟器或 Android 模拟器，并按人设使用应用；公开仓库的运行器不另收费，模型费用在它列出的那些运行里大约是每台手机 0.15 到 0.55 美元。演示应用故意放了 11 个问题，README 写其中一次 4 个测试员找出 9 个，这 4 个的模型费用是 0.87 美元。这些是 README 的数字，不是本次实测。话题含 llm 与 ai-agents。运行命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：3517

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：做可以边走边建、之后还能再压实的三维重建，用来减轻长轨迹在线建图的漂移。搜索描述写的是 LingBot-Map 2.0。README 表 2 的在线流式结果是 KITTI 17.56、VBR 17.01、Oxford Spires 6.17，单位是米，越低越好；许可证徽章是 CC BY-NC 4.0，arXiv 编号是 2611.36099。话题含 slam。话题 `3d-vision` 不等于 computer-vision，不跨到 AI。运行步骤不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：679
- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称的长轨迹视觉惯导补上相机标定漂移和陀螺仪内参，让野外长时间的位姿估计不再只停在常规离线光束法平差的水平上。搜索描述写的是野外长时程的第一人称 SLAM。README 写在 LaMAria 训练集上，把控制点分数从 69.1 提到 82.4，并写测试集上与 Aria 的 SLAM 打平。仓库名含 slam。话题为空。运行命令不写入正文。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：169
- [Leonhart999/slam-autonav-console](https://github.com/Leonhart999/slam-autonav-console)
  - 说明：在浏览器里看激光雷达建图、回放和导航评估，把 FAST-LIO2、GLIM、Nav2 和轨迹对比收进同一个控制台，少开几扇终端。搜索描述写的是 Gazebo 里的激光雷达建图、Nav2 导航和 evo 评估，平台是 ROS 2 Humble。README 写界面有中文和英文，在线演示走的是一段 230 米的仓库回放。话题含 ros2 与 slam。安装步骤不写入正文。`created_at` 为 `2026-11-05T19:36:17Z`，落在窗口起点当天。
  - 领域：自动控制 Control
  - 总 star：88
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：让 Unitree Go2 四足机器人按事先量好的地图和规则路线做室内外巡检，把观察点、路线和现场照片对上。搜索描述写的是室内外四足巡检的规则导航。README 写一次 1040 秒的室内回放里，改了 IMU 轴向和横滚俯仰融合权重之后，估计轨迹的垂直跨度从 5.97 米降到 0.89 米。徽章写现场栈是 ROS 2 Humble、仿真是 MuJoCo 3.10.0；搜索话题只有 slam，没有 ros2，不因此多算一个关键词。话题含 slam。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

`page = 4`，每页 5 条，本页是总结果里的第 16 到第 20 条。

### 嵌入式 Embedded

- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader)
  - 说明：给几款墨水屏阅读器换上可以自己改的开源固件，用来读 EPUB、做划线和查词典，而不必停在出厂软件上。搜索描述写的就是开源电子书固件。README 写已经跑在基于 ESP32-C3 的 Xteink X4 和 X3、基于 ESP32-S3 的 X4Pro 等板子，以及基于 ESP32-C61 的 OnePage Reader 上。话题含 esp32 与 firmware。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9111
- [meshtastic/firmware](https://github.com/meshtastic/firmware)
  - 说明：Meshtastic 的正式设备固件，用来在没有互联网和蜂窝网的地方，靠 LoRa 组网传文字、位置和遥测。搜索描述写的就是这套离网网状通信。README 概述列出的平台是 ESP32、nRF52、RP2040/RP2350 和 Linux；话题里还有 stm32。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：8683
- [FreeRTOS/FreeRTOS](https://github.com/FreeRTOS/FreeRTOS)
  - 说明：FreeRTOS 的经典发行仓库，把内核和一批配套库、示例放在一起，给单片机项目提供一个可抢占的实时内核。搜索描述写它从 SourceForge 的 SVN 克隆而来，并用子模块带上内核。README 开头写的 202411.00 发行把内核和一批库更新到 202406-LTS，并把 Mbed TLS 写到 v3.5.1、wolfSSL 写到 v5.6.4。话题为空，靠仓库名和描述里的 freertos 计入。
  - 领域：嵌入式 Embedded
  - 总 star：8034
- [FastLED/FastLED](https://github.com/FastLED/FastLED)
  - 说明：给 Arduino 和同类板子驱动可寻址彩灯，让动画不必为每款灯芯片各写一套时序。搜索描述写的就是这块彩色 LED 动画库。README 写高端器件上可以驱动 3 万颗以上的灯，并写它能用在 Arduino、ESP32、Teensy 和另外 50 多种平台上。话题含 embedded 与 esp32。
  - 领域：嵌入式 Embedded
  - 总 star：7541
- [BruceDevices/firmware](https://github.com/BruceDevices/firmware)
  - 说明：一套跑在 ESP32 上的固件，面向 M5Stack、LILYGO 等便携板卡。搜索描述是 “Predatory ESP32 Firmware”。具体功能和烧录命令不写入正文。话题含 embedded；`esp32-c5` 与 `esp32-s3` 按词边界计入 esp32。
  - 领域：嵌入式 Embedded
  - 总 star：7531
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见上方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：5831。这条来自 AI 新项目检索，不在嵌入式常青本页。

### AI

- [pytorch/pytorch](https://github.com/pytorch/pytorch)
  - 说明：用 Python 做张量计算和动态神经网络，把 GPU 加速和自动求导放进同一套库，让训练代码不必先换成另一门语言。搜索描述写的就是带 GPU 加速的张量和动态神经网络。README 把这两点写成类似 NumPy 的张量运算，以及基于磁带的自动求导。仓库名含 pytorch。话题里没有 llm。
  - 领域：AI
  - 总 star：105972
- [vllm-project/vllm](https://github.com/vllm-project/vllm)
  - 说明：把大模型的推理服务做成高吞吐、省显存的引擎，让同一张卡能同时接住更多请求。搜索描述写的是面向 LLM 的推理和服务引擎。README 标题写的是让大模型服务变得容易、快、便宜。名称 `vllm` 和描述里的 LLMs 不等于 llm；话题含 llm、pytorch 与 transformer，因此计入 AI。
  - 领域：AI
  - 总 star：98215
- [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)
  - 说明：把网页抓成适合代理使用的 Markdown 或结构化结果，既可以走托管接口，也可以自己把同一套爬虫跑起来。搜索描述写托管接口每月 1000 点额度、不需要信用卡，并写本仓库是 Apache-2.0 的爬虫本体。README 同样写每月 1000 点、不需要信用卡，托管接口的基址写成 `https://api.crawl4ai.com`。话题含 llm 与 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。
  - 领域：AI
  - 总 star：88495
- [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)
  - 说明：让编程代理按一条完整的制作流程去做视频，而不是只从一句话吐出一段镜头。搜索描述写 12 条制作流水线、100 个以上工具、700 个以上代理技能文件。README 正文写的是 10 条以上制作流水线，表格从 Animated Explainer 列到 Talking Head，一共 11 行；同一页也写 100 个以上工具和 700 个以上技能文件。话题 `stable-diffusion` 按词边界计入 diffusion。
  - 领域：AI
  - 总 star：85557
- [pypose/pypose](https://github.com/pypose/pypose) — 见下方「自动控制」完整条目。话题含 pytorch，此处不展开。领域：AI。总 star：1627。这条来自自动控制常青检索，不在 AI 常青本页。

### 功率器件 Power Devices

本日无新项目。本页按总 star 能排进来的条目，经词边界和人工核对后都不是功率器件。

### 电力电子电源 Power Supply

- [AndyShaman/BYDMate](https://github.com/AndyShaman/BYDMate)
  - 说明：在比亚迪 DiLink 车上读电池管理系统自己的能耗，用来看行程、充电和停车时的真实消耗，而不是只看仪表上被压低的数字。搜索描述写了真实的 BMS 消耗，以及分屏、仪表导航和语音助手。README 写原厂行车电脑把消耗低估 10% 到 30%，BYDMate 直接读 BMS 的 energydata；并写主要功能在车上本地运行。描述里的 “voice AI agent” 是空格写法，不等于 ai-agents，不跨到 AI。话题没有 esp32。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：569
- [fl4p/batmon-ha](https://github.com/fl4p/batmon-ha)
  - 说明：把 JK、JBD、Daly 等电池管理系统的蓝牙数据送进 Home Assistant，用来看电量、电流和单节电压。搜索描述写的就是这个连接多款 BMS 的加载项。README 开头写它用主机自己的蓝牙，不另加 USB、串口、RS485 或 ESP32；后文另有可选的 ESPHome 蓝牙代理。搜索话题没有 esp32，不跨到嵌入式。话题里的 `jikong-bms` 等按词边界计入 bms。
  - 领域：电力电子电源 Power Supply
  - 总 star：537

### 自动控制 Control

- [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
  - 说明：用一套会长大的自动驾驶仿真，把定位、建图、规划和跟踪放进同一个系统里换着试，而不是每个算法各看一个孤立例子。搜索描述写的是 Python 仿真加一本公开教材。README 写定位一章里 EKF、UKF 和粒子滤波走同一条路线、同一套运动模型和 GNSS 噪声。它是仓库自带的教材和仿真，不是外部公开课清单，正文保留。话题含 slam 与 kalman-filter。
  - 领域：自动控制 Control
  - 总 star：1975
- [google-deepmind/mujoco_mpc](https://github.com/google-deepmind/mujoco_mpc)
  - 说明：在 MuJoCo 里做实时预测控制，用来编写和求解机器人任务，而不必先把规划器接到另一套物理引擎上。搜索描述写的就是用预测控制做实时行为综合。README 写目前有基于导数的 iLQG 和梯度下降，以及不依赖导数的 Predictive Sampling。话题含 mpc 与 motor-control。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1784
- [pypose/pypose](https://github.com/pypose/pypose)
  - 说明：把李群上的姿态、滤波和基于物理的优化放进一套面向机器人的库，让感知网络和几何优化能写在同一次计算里。搜索描述写的是流形上的可微机器人库。README 写它基于 PyTorch，并列出 EKF、UKF 和粒子滤波。话题含 slam 与 kalman-filter，所以完整条目放在自动控制；话题含 pytorch，AI 一节一行带过。
  - 领域：自动控制 Control
  - 总 star：1627

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）和 pypose（自动控制完整，AI 一行）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200，文件名都是 `README.md`：`bve/OpenOSC`、`melihkoray/phosphor`、`PopaSpinka/PopkaStudio`、`zacharyinserra/deskhub`、`elitehomeznoida20-blip/dma-firmware-customization`、`crosspoint-reader/crosspoint-reader`、`meshtastic/firmware`、`FreeRTOS/FreeRTOS`、`FastLED/FastLED`、`BruceDevices/firmware`、`wrong-nebula/forma`、`simplexai-labs/linger`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`pytorch/pytorch`、`vllm-project/vllm`、`unclecode/crawl4ai`、`OpenMontageInc/OpenMontage`、`SlashSci/slashsci-library`、`jurem/SicDemos`、`SemanticMediaWiki/SemanticImageCaption`、`sadhub10/SIC-2026-Aulas-Pa-C-y-Pa-D`、`saltyfireball/bad-llc`、`darkfibr/artex-forensics`、`AndyShaman/BYDMate`、`fl4p/batmon-ha`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`Leonhart999/slam-autonav-console`、`walmfml88886666/go2-rule-based-inspection-navigation`、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`、`google-deepmind/mujoco_mpc`、`pypose/pypose`、`Vincentqyw/cv-arxiv-daily`、`keremimo/melodee-sample`、`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`、`ufoptg/MuSicX`、`Sichmesh/sich-firmware`、`career-ops-hq/career-ops`、`nvidia-isaac/cuVSLAM`、`Lucas-Qh-Lai/lumix-s5-all-in-one`。`dma-firmware-customization` 的 README 没有 ESP32，身份改写的配置、构建和步骤未写入正文。`artex-forensics` 的漏洞细节未写入正文。`BruceDevices/firmware` 的具体功能和烧录命令未写入正文。`OpenOSC`、`PopkaStudio`、`deskhub`、`phosphor`、`slam-dunk`、`slam-autonav-console`、`lingbot-map-v2`、`mobile-agent-testers`、`opengame`、`forma`、`go2` 的烧录、安装或运行步骤未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 10 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 10 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 10 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`mattpocock/skills` 339503→339505，`bitcoin/bitcoin` 91012→91013，`thesysdev/openui` 17153→17154，`andrewyng/openworker` 20392→20393，`Universidade-Livre/ciencia-da-computacao` 21300→21302，`ravindu644/Droidspaces-OSS` 3059→3061，`Infisical/infisical` 31331→31333，`cursor/plugins` 21644→21643，`ChromeDevTools/chrome-devtools-mcp` 60589→60590，`TauricResearch/TradingAgents` 125073→125074。正文用第一次解析的数字。今日页面本身有 10 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`mattpocock/skills`（339503，946；“Skills for Real Engineers”，没有 `llm`）、`andrewyng/openworker`（20392，291；描述为空）、`cursor/plugins`（21644，279；Cursor 插件规范）、`thesysdev/openui`（17153，222；“Generative UI” 不是 diffusion，也没有 `llm`）、`TauricResearch/TradingAgents`（125073，212；描述是 “TradingAgents: Towards Agentic Finance Research”，没有 `llm`）、`ChromeDevTools/chrome-devtools-mcp`（60589，156；“coding agents”，名称里的 mcp 是裸 mcp）、`ravindu644/Droidspaces-OSS`（3059，134；Android 上的容器运行时）、`Infisical/infisical`（31331，102；“AI Agents” 是空格写法，不等于 `ai-agents`）、`Universidade-Livre/ciencia-da-computacao`（21300，58；描述是自学计算机科学的一条路径，没有领域词）、`bitcoin/bitcoin`（91012，47）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-05 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-05 stars:>2`。HTTP 200。`total_count=443`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（917）、`melihkoray/phosphor`（261）、`PopaSpinka/PopkaStudio`（208）、`zacharyinserra/deskhub`（198）、`elitehomeznoida20-blip/dma-firmware-customization`（165）。窗口起点从 2026-11-04 移到 2026-11-05。`PopkaStudio` 的 `created_at` 为 `2026-11-05T20:36:25Z`，落在窗口起点当天。这 5 个仓库的 `created_at` 都落在新窗口内。昨日搜索总 star 是 OpenOSC 857、phosphor 261、PopkaStudio 201、deskhub 196、dma 165。今日是 OpenOSC 917、phosphor 261、PopkaStudio 208、deskhub 198、dma 165。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`dma-firmware-customization` 的话题含 `esp32`，README 全文没有 ESP32。`phosphor` 与 `PopkaStudio` 的话题 `esp32-s3` 按词边界计入 esp32。`deskhub` 话题为空，靠描述里的 ESP32。`OpenOSC` 的 README 现写英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语，并仍写可选 ESP32-C3，搜索话题没有 esp32。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（5831，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-05 stars:>2`。HTTP 200。`total_count=2702`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/forma`（7671）、`simplexai-labs/linger`（6109）、`alesha-pro/llm.asm`（5831）、`nexu-io/opengame`（5453）、`pierridotite/mobile-agent-testers`（3517）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。`forma` 昨日搜索总 star 是 4929，排在 opengame 和 mobile-agent-testers 之间；本次是 7671，排到本页最前。昨日 linger 是 6000，本次是 6109；昨日 llm.asm 是 5534，本次是 5831；昨日 opengame 是 5207，本次是 5453；昨日 mobile-agent-testers 是 3428，本次是 3517。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`llm.asm` 的搜索描述不再写 12 KB、22 KB、32 KB，改成 UEFI 上的 Qwen4-35B-A3B；README 表格里 01、02、03 行现是 33,248 B、50,668 B、33,872 B。`opengame` 的搜索描述写 100 个以上游戏和 20 个以上代理，README 写 25 个模板和 22 个代理。`forma` 的搜索描述写 1.2 MB，README 标题写大约 1.7 MB 本机和大约 0.8 MB WASM。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-05 stars:>2`。HTTP 200。`total_count=6`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 25。`total_count=6`，接口只给了前 5 条，第 6 条未猜测。规则留下的 `SlashSci/slashsci-library`（4）经人工剔除后，正文无新项目。未命中按脚本丢弃列表的顺序是 `SicTerm/sicterm`（4）、`EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP`（4）、`SicoKaleb/SicoAutoTerms`（3）。只命中嵌入式的是 `Sichmesh/sich-firmware`（3）。`slashsci-library`、`sicterm` 与 `SICIP` 同为 4 星。脚本把命中和未命中分成两份列表，没有保存这五条在接口里的先后，本次不补查、不猜测。`sich-firmware` 不在嵌入式新项目前 5，不跨节。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。
  - 名称词边界未命中：`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）、`DOKKHO-E_Commerce-Porject-SICIP`（4；名称 `SICIP` 不等于 `sic`，搜索描述为空）、`SicoAutoTerms`（3；`Sico` 不等于 `sic`，描述与碳化硅无关，原文不引用）、`sich-firmware`（3；名称 `sich` 不等于 `sic`。搜索描述写 SICH-S3 与 Heltec V4 的 LoRa 固件，并写了 ESP32-S3，因此只命中嵌入式）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-05 stars:>2`。HTTP 200。`total_count=88`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 23。规则留下的 `bad-llc` 和 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页是 `saltyfireball/bad-llc`（113）、`gibletto/mvc2-naomi-dc`（107）、`Statecraft-Labs/isometric-cities`（93）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（83）、`darkfibr/artex-forensics`（80）。`bad-llc` 昨日搜索是 113，本次仍是 113。`artex-forensics` 昨日搜索是 80，本次仍是 80。`mvc2-naomi-dc` 昨日是 106，本次是 107。`lumix-s5-all-in-one` 昨日是 83，本次仍是 83。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`saltyfireball/bad-llc`（总 star 113）。仓库名里的 `llc` 和描述里的 `bad.llc` 是网站域名，README 写这是 Bad Omen 的落地页，托管在 Cloudflare Pages，不是谐振变换器 LLC。正文不收。`darkfibr/artex-forensics`（总 star 80）。搜索描述末尾是 “Blackfish Security LLC”，README 标题是 “ARTEX Forensics — Blackfish Security LLC”，不是谐振变换器。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不因 README 里出现的字样跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`gibletto/mvc2-naomi-dc`（107）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（93；描述里的 DC 是城市示例，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（83；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证和刷写步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-05 stars:>2`。HTTP 200。`total_count=118`，返回 5，规则保留 4，未命中 1。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（679）、`jacobvm04/slam-dunk`（169）、`Leonhart999/slam-autonav-console`（88）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）。`lingbot-map-v2` 昨日搜索是 663，本次是 679。`slam-dunk` 昨日搜索是 169，本次仍是 169。`slam-autonav-console` 昨日搜索是 88，本次仍是 88。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（679）、`slam-dunk`（169）、`melodee-sample`（101）、`slam-autonav-console`（88）、`go2-rule-based-inspection-navigation`（69）。窗口起点从 2026-11-04 移到 2026-11-05。`slam-autonav-console` 的 `created_at` 为 `2026-11-05T19:36:17Z`，落在窗口起点当天。昨日同页的 `be2rlab/ACCORD` 创建于 2026-11-04，落在新窗口外，本次不返回，不猜 star。`go2-rule-based-inspection-navigation` 本次新进入前 5。
  - 名称和 topics 未命中：`keremimo/melodee-sample`（总 star 101；搜索描述写 “Melodee groovebox for the Akai MPC Sample”，描述里的 Akai MPC 不是强特征词，名称和话题也没有 `mpc`）。正文不收。昨日搜索是 98。

### C. 领域常青（`pushed:>=2026-11-28 stars:>3`，`sort=stars`，`per_page=5`，`page=4`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-11-28 stars:>3`。HTTP 200。`total_count=1393`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=4`、`per_page=5`，本页是总结果里按总 star 排序后的第 16 到第 20 条。本查询正文：`crosspoint-reader/crosspoint-reader`（9111）、`meshtastic/firmware`（8683）、`FreeRTOS/FreeRTOS`（8034）、`FastLED/FastLED`（7541）、`BruceDevices/firmware`（7531）。另有 1 条一行来自 AI 新项目检索：`alesha-pro/llm.asm`（5831，话题含 bare-metal）。它不在本查询本页。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-11-28 stars:>3`。HTTP 200。`total_count=9939`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `pytorch/pytorch`（105972）、`vllm-project/vllm`（98215）、`unclecode/crawl4ai`（88495）、`OpenMontageInc/OpenMontage`（85557）。按总 star，本页顺序是 pytorch、vllm、crawl4ai、career-ops、OpenMontage。`page=4` 是总结果里的第 16 到第 20 条。`pytorch` 靠仓库名。`vllm` 靠话题 `llm`，名称和描述里的 LLMs 不等于 llm。`crawl4ai` 靠话题 `llm` 与 `ai-agents`。`OpenMontage` 靠话题 `stable-diffusion`，搜索描述写 12 条流水线，README 表格是 11 行、正文写 10 条以上。另有 1 条一行来自自动控制常青检索：`pypose/pypose`（1627，话题含 pytorch）。它不在本查询本页。
  - 未命中：`career-ops-hq/career-ops`（总 star 86509；描述是 “The open-source AI job search agent.”，空格写法不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 crawl4ai 和 OpenMontage 之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-11-28 stars:>3`。HTTP 200。`total_count=31`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 24。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条。`total_count=31`，本页 5 条不是失败。按总 star，本页顺序是 `jurem/SicDemos`（11）、`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（10）、`ufoptg/MuSicX`（8）、`SemanticMediaWiki/SemanticImageCaption`（7）、`sadhub10/SIC-2026-Aulas-Pa-C-y-Pa-D`（7）。两个 7 星都在规则保留列表里，接口返回顺序是 SemanticImageCaption 在前、SIC-2026 在后。规则留下的三条经人工剔除后，正文无完整条目。
  - 人工剔除：`jurem/SicDemos`（总 star 11；搜索描述是 “Demo programs for SicTools (SIC/XE hypothetical computer)”）。README 写的是 SIC/XE 假想机的汇编示例，不是碳化硅器件。正文不收。`SemanticMediaWiki/SemanticImageCaption`（总 star 7；话题含 `sic`，搜索描述是从标注生成图片说明）。README 写 SIC 在这里是 Semantic Image Caption，要求 PHP 8.1、MediaWiki 1.43 和 Semantic MediaWiki 7.0，不是碳化硅。正文不收。`sadhub10/SIC-2026-Aulas-Pa-C-y-Pa-D`（总 star 7；搜索描述为空，名称 `SIC-2026` 按词边界命中 `sic`）。README 标题是 Samsung Innovation Campus 2026 的课堂笔记本，项目一节仍写 SIC 2025。这是课程材料，不是碳化硅器件。正文不收。
  - 清单类排除：`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（总 star 10；名称含 awesome）。脚本已按 awesome 合集排除。README 指向 `sickn33/antigravity-awesome-skills`。正文不收。
  - 名称词边界未命中：`ufoptg/MuSicX`（8；名称 `MuSic` 不等于 `sic`，描述是 YouTube Music 客户端）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-11-28 stars:>3`。HTTP 200。`total_count=427`，返回 5，规则保留 2，未命中 3。剩余配额 22。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条。本查询的完整条目是 `AndyShaman/BYDMate`（569）和 `fl4p/batmon-ha`（537）。按总 star，本页顺序是 `hackthedev/dcts-shipping`（645）、`AAFOptimus/AAFFamilyDCHAudio`（600）、`AndyShaman/BYDMate`（569）、`ciribob/DCS-SimpleRadioStandalone`（568）、`fl4p/batmon-ha`（537）。
  - 名称、话题和搜索描述未命中电力电子：`hackthedev/dcts-shipping`（645；名称里的 dcts 不等于 `dc-dc`，描述是一个自托管软件项目）、`AAFOptimus/AAFFamilyDCHAudio`（600；名称里的 DCH 不等于 `dc-dc`，描述是 Realtek 声卡驱动）、`ciribob/DCS-SimpleRadioStandalone`（568；名称里的 DCS 不等于 `dc-dc`，描述是 DCS 的独立电台）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-11-28 stars:>3`。HTTP 200。`total_count=260`，返回 5，规则保留 4，排除清单 0，未命中 1。剩余配额 29。正文保留 `ShisatoYano/AutonomousVehicleControlBeginnersGuide`（1975）、`google-deepmind/mujoco_mpc`（1784）、`pypose/pypose`（1627）。按总 star，本页顺序是 AutonomousVehicleControlBeginnersGuide、cuVSLAM、mujoco_mpc、pypose、cv-arxiv-daily。`page=4` 是总结果里的第 16 到第 20 条。`pypose` 在 AI 一行。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Vincentqyw/cv-arxiv-daily`（总 star 1523；话题含 slam，搜索描述是 “Automatically Update CV Papers Daily using Github Actions”）。README 首行是 “Updated on 2026.12.01”，下面是 SLAM、SFM、NeRF 等论文分类。这是每日论文清单，脚本的清单规则没有命中名称，正文不收。
  - 名称词边界未命中：`nvidia-isaac/cuVSLAM`（总 star 1941；名称 `cuVSLAM` 不等于 `slam`，搜索描述里的 “SLAM” 是空格写法，不在强特征词里）。README 标题写的是 CUDA 加速的视觉里程计和建图，不按 README 重归类。

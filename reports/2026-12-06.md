# GitHub 领域日报 · 2026-12-06

生成时间：2026-12-06 07:35（北京时间）。数据拉取开始于 2026-12-06 07:35:20（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-06（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-11-29 及之后有推送、总 star > 3。轮换页 `page = (当年第 340 天 mod 4) + 1 = 1`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) 用一份 C/C++ 程序在本机或服务器上跑大模型，少装一整套 Python 和深度学习框架；总 star 137617，24 小时新增 star 169。这是今日热度里新增最高的命中仓库。
2. [wrong-nebula/forma](https://github.com/wrong-nebula/forma) 用一个纯 Rust 的小程序替代理做三维建模，免得为了布尔运算和预览去拉起无界面的 Blender；总 star 9698，没有 24 小时新增数据。它是近 30 天新项目里星数最高的命中仓库。
3. [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo) 用一块 1.54 英寸电子纸把口述收成日历、待办和笔记，断网先把录音留在卡上；总 star 183，没有 24 小时新增数据。窗口前移后，它新进入嵌入式新项目前 5。

## A. 今日热度

Trending 页面解析到 14 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 2 条，都在 AI。

### AI

- [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)
  - 说明：在尽量少的安装步骤下，于本机和云端跑大语言模型以及多模态模型。页面描述是 “LLM inference in C/C++”。README 写它建在 ggml 上，目标是在多种硬件上做推理。安装命令不写入正文。
  - 领域：AI
  - 总 star：137617
  - 24 小时新增 star：169
- [jundot/omlx](https://github.com/jundot/omlx)
  - 说明：在 Apple Silicon 的 Mac 上跑大模型推理，并从菜单栏管理常驻模型和上下文。页面描述写连续批处理和固态缓存。README 副标题写连续批处理和分层 KV 缓存；正文写把 KV 缓存分成热的内存层和冷的固态层，换上下文时已有缓存仍可复用。徽章写 Python 3.11–3.13、Apache 2.0。安装命令不写入正文。
  - 领域：AI
  - 总 star：24466
  - 24 小时新增 star：75

嵌入式、功率器件、电力电子电源、自动控制在这 14 条里没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言有英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语。依赖列表写明 STM32CubeH7 与 LVGL 9.6.0，并写有一个可选的 ESP32-C3 配套，用来做 Wi-Fi 和蓝牙 SCPI；搜索话题没有 esp32。烧录步骤不写入正文。话题含 embedded、stm32 与 firmware。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1009
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；v2.0.0 一节写 Play 菜单里有三款游戏，正文点到的是靠敲桌子操作的 21，以及灯塔看守。VirusTotal 徽章写的是 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 esp32 与 esp32-s3。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：264
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机。README 写固件是 ESP-IDF 加 LVGL，安装说明让人选 ESP-IDF v5.5、目标 ESP32-S3；屏是 4.3 英寸 B 款、800×480 电容触摸。Windows 上的配套程序负责把电脑数据送过来，时钟和天气在电脑关机后仍由板子自己显示。README 的目录里还有 Codex、Antigravity、GitHub 贡献图，以及 Plex 或 Jellyfin。描述里的 Claude Code 不是 llm，不跨到 AI。话题为空，靠描述里的 ESP32 计入。烧录步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：199
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；上传失败时录音留在卡上，队列稍后重试，三次失败后改名保留、不删音频。空闲三分钟进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 esp32 与 esp32-s3；话题里的 ai 不是本次关键词。README 里出现的 LLM 不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：183
- [elitehomeznoida20-blip/dma-firmware-customization](https://github.com/elitehomeznoida20-blip/dma-firmware-customization)
  - 说明：仓库自称是一份给安全研究用的硬件混淆指南，对象是 PCIe DMA 固件。搜索描述是 “Hardware Obfuscation Guide: PCIe DMA Firmware Customization for Security Research”，README 标题是 “DMA Firmware Customization Framework for Windows”。正文不写配置、构建和改写步骤。话题含 embedded 与 esp32，仓库名含 firmware，因此归入嵌入式；README 全文没有 ESP32，不把话题里的 esp32 写成这块板的主控。话题里同时有 adc、battery-monitor、hub75、oled 等和这份说明对不上的标签，也有 xilinx-vivado。`created_at` 为 `2026-11-26T21:01:17Z`。
  - 领域：嵌入式 Embedded
  - 总 star：165
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：6104。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/forma](https://github.com/wrong-nebula/forma)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述写 “A 1.2 MB pure-Rust rewrite of headless Blender built for AI agents — 3D B-rep modeling engine, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token 和内存数字都是 README 的说法，不是本次实测。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：9698
- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，对话不必按次送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡上跑。图注写这个模型的 2-bit 文件是 39 GB；常用专家留在 12 GB 显卡上，有时用到的放在 64 GB 内存，很少用到的放在固态硬盘。速度表的列是笔记本 RTX 4070（8 GB）、RTX 3060（12 GB）和 RTX 5090（32 GB）。Qwen3.8-Flash-Next 这一行，RTX 3060 是 45.5，RTX 5090 是 179，单位是表头写的每秒 token。2026 年 12 月的更新写 PolyStrata v0.2.20-poly.10 加上 Qwen4-35B-A3B：8 GB NVIDIA 显存上限下，8K 到 128K 是 82–94 token/s；笔记本 RTX 5060 8 GB 上 8K 到 256K 是 50.0 到 33.6 token/s；RTX 4090 D 24 GB 上 8K 到 256K 是 131–191 token/s；Apple M5 Ultra 上 8K 到 256K 是 121 到 105 token/s。2026 年 11 月的更新仍写 Inkling 2 Mini，8 GB 笔记本显卡是 53 token/s，12 GB 的 RTX 3060 是 68 token/s，RTX 5090 是 196 token/s。这些数字是 README 的说法，不是本次实测。话题 `local-llm` 按词边界计入 llm。话题里的 mcp 不是本次 AI 关键词，不另计。`created_at` 为 `2026-11-10T03:50:38Z`。
  - 领域：AI
  - 总 star：6190
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；64K 上下文的显存占用写成 22,398 / 24,576 MiB。这些是 README 的说法，不是本次实测。同一页的表格还列出较小的 CPU 部分：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。表里另外三行不展开。话题含 llm 与 transformer，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：6104
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把已经在用的编程代理接成一个做游戏的工作室，从一个想法走到能玩的小游戏，并带一批可以改的模板。搜索描述写 100 个以上可 remix 的游戏、20 个以上编程代理，以及 9 个广告网络。README 写的是 25 个内置可玩模板、22 个本地代理，英雄图的替代文字也是这两个数；同一页又写发布到 8 个游戏平台。本次读到的 README 里没有 “100+”。徽章要求 Node.js 22.18 及以上，正文写 CI 钉在 Node.js 26.11.1。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。安装命令不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：5634
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个编程代理在 GitHub 的免费运行器上各管一台手机模拟器，并行点开同一个应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个测试员、20 台不同的手机。README 写每个测试员是一个 Claude Code 代理，配一台 iOS 模拟器或 Android 模拟器，并按人设使用应用；公开仓库的运行器不另收费，模型费用在它列出的那些运行里大约是每台手机 0.15 到 0.55 美元。演示应用故意放了 11 个问题，README 写其中一次 4 个测试员找出 9 个，这 4 个的模型费用是 0.87 美元。这些是 README 的数字，不是本次实测。话题含 llm 与 ai-agents。运行命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：3681

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：边走边重建三维场景，并允许后到的画面回头修正已经建好的地图，用来处理长轨迹，而不是只对一小段离线图片做一次重建。搜索描述写的是可再巩固的流式三维重建。README 标题是 Reconsolidatable Streaming 3D Reconstruction，许可证徽章是 CC BY-NC 4.0，arXiv 编号是 2611.36099。表 2 里在线流式一行写 KITTI 17.56、VBR 17.01、Oxford Spires 6.17，单位是米，越低越好。话题含 slam。话题 `3d-vision` 不等于 computer-vision，不跨到 AI。运行步骤不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：688
- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、拉得很长的室外轨迹做视觉惯性定位，用来缩小实验室系统和实际系统在 LaMAria 这类数据上的差距。搜索描述写的就是野外长时程的自我中心 SLAM。README 的许可证是 AGPL-3.0-only，论文链接指向 alphaxiv 上的一页。运行命令不写入正文。名称含 slam。话题为空。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：169
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：让 Unitree Go2 四足机器人按已经测好的地图和预定规则做室内外巡检，路线由几何约束和最短路决定，而不是每次临时学一条。搜索描述写的就是室内外四足巡检的规则导航。README 徽章写现场栈是 ROS 2 Humble，仿真是 MuJoCo 3.10.0，路线审计是 Python 3.11。同一页写一次 1040 秒的室内重放里，改了 IMU 轴旋转和横滚俯仰融合权重之后，估计轨迹的垂直跨度从 5.97 米降到 0.89 米。这是 README 的说法，不是本次实测。话题含 slam。搜索描述和话题没有 ros2，不另开一节。运行步骤不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

`page = 1`，每页 5 条，本页是各查询按总 star 排序后的第 1 到第 5 条。

### 嵌入式 Embedded

- [ruvnet/RuView](https://github.com/ruvnet/RuView)
  - 说明：用普通 Wi-Fi 的信道状态看房间里有没有人、人怎么动，并估计呼吸和姿态，不靠摄像头。搜索描述写的就是把 Wi-Fi 变成实时空间感知和存在检测。README 写一块 9 美元的 ESP32 读取房间里的无线电反射；存在检测那一格写留出时间三元组准确率 82.3%。另写已提交的设备端 17 点姿态模型是第一版，PCK@20 为 3.0%；单独发布的 MM-Fi 姿态模型写单模型躯干 PCK@20 为 82.69%、三模型集成 83.59%。这些是 README 的数字，不是本次实测。话题含 esp32 与 firmware。话题里的 mcp 不是本次 AI 关键词，不跨到 AI。本次话题没有 awesome。
  - 领域：嵌入式 Embedded
  - 总 star：106220
- [raysan5/raylib](https://github.com/raysan5/raylib)
  - 说明：给写游戏和图形小工具的人准备一套直接调用的 C 库，从原型、嵌入式到教学都能用，不必先搭一套带界面的引擎。搜索描述写的就是便于做游戏编程的库。README 写它适合原型、工具、图形应用、嵌入式系统和教学。话题含 embedded 与 esp32。话题 `riscv` 不等于 risc-v。
  - 领域：嵌入式 Embedded
  - 总 star：35895
- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
  - 说明：在 ESP32 上做一个能对话的语音终端，把唤醒、听写和播报放在板子侧，再通过 MCP 去控制别的设备。搜索描述写的是一个基于 MCP 的聊天机器人。README 写它使用 Qwen、DeepSeek 这类大模型，并要求 ESP-IDF v6.0.1 或更新；推荐 `release/v6.1`，ESP-IDF 5.x 不再支持。同一页写支持 138 个板级目录和 171 个发布变体，ESP32-P4 的 Rev1 与 Rev3 在 IDF 6 上配合 ESP-SR 2.4.7。搜索描述和话题没有 llm，话题里的 mcp 不是本次 AI 关键词，不跨到 AI。接线步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：34233
- [lvgl/lvgl](https://github.com/lvgl/lvgl)
  - 说明：给小单片机和带显示的处理器做图形界面，这样屏幕小的设备不必各自从零画一套控件。搜索描述写它是面向小 MCU 和能做三维的 MPU 的嵌入式界面库。README 写典型界面大约要 100 kB RAM、200–300 kB 闪存，以及屏幕十分之一大小的缓冲。话题含 embedded、esp32、stm32 与 zephyr；`embedded-ui` 按词边界计入 embedded。
  - 领域：嵌入式 Embedded
  - 总 star：25332
- [arendst/Tasmota](https://github.com/arendst/Tasmota)
  - 说明：给基于 ESP8266 和 ESP32 的插座、开关和传感器换一套可在本地配置的固件，用网页、定时和规则做自动化，不必把控制交给外部云。搜索描述写的就是这个替代固件，并列出 MQTT、HTTP、串口和 KNX。话题含 esp32 与 firmware。README 写了 Modbus，搜索话题没有 modbus，不另开一节。
  - 领域：嵌入式 Embedded
  - 总 star：25061
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13323。这条来自自动控制常青检索，不在嵌入式本页。

### AI

- [huggingface/transformers](https://github.com/huggingface/transformers)
  - 说明：把文本、视觉、音频和多模态模型的结构定义一次，训练和推理共用这一份定义，免得每来一个新模型就重写加载代码。搜索描述写的就是这个模型定义框架。README 写定义写在 PyTorch 里，训练框架和推理引擎都接这份定义。话题含 llm、pytorch 与 transformer。
  - 领域：AI
  - 总 star：169662
- [langgenius/dify](https://github.com/langgenius/dify)
  - 说明：把代理工作流和检索流水线放在同一个工作区里搭，从原型接到云上、专有网络或自托管，不必为了上线再换一套栈。搜索描述写的就是这件事。话题含 llm。话题里的 mcp 不是本次 AI 关键词，不另计。
  - 领域：AI
  - 总 star：162475
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)
  - 说明：用一张节点图把图像、视频、三维和音频的生成拆开，每一步用哪个模型、哪个参数都可以改，而不是只面对一个整包按钮。搜索描述写它是模块化的扩散模型界面和本地推理后端。README 写节点图用来生成图像、视频、三维和音频。话题含 pytorch；`stable-diffusion` 按词边界计入 diffusion。
  - 领域：AI
  - 总 star：150100
- [Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：19538。这条来自自动控制常青检索，不在 AI 常青本页。

### 功率器件 Power Devices

本日无新项目。本页按总 star 能排进来的条目，经词边界和人工核对后都不是功率器件。

### 电力电子电源 Power Supply

本页按总 star 能排进来的条目，经词边界和人工核对后都不是电力电子电源。

### 自动控制 Control

- [AtsushiSakai/PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics)
  - 说明：用一套 Python 示例把定位、建图、路径规划这些机器人算法放在同一本教材旁边，方便换着看，而不是每个算法各找一个仓库。搜索描述写的是机器人算法的示例代码和教材。README 写代码配一本在线教材，目录里有扩展卡尔曼滤波和粒子滤波。它是仓库自带的示例和教材，不是外部公开课清单，正文保留。话题含 slam。
  - 领域：自动控制 Control
  - 总 star：31027
- [Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map)
  - 说明：用几何上下文做流式三维重建，让相机一边移动一边出地图，而不是等整段轨迹拍完再一次性重建。搜索描述写它是 ECCV 2026 最佳论文候选。README 指向 2.0 仓库，许可证是 Apache-2.0，技术报告的 arXiv 编号是 2604.14141。话题含 slam，所以完整条目放在自动控制；话题含 computer-vision，AI 一节一行带过。
  - 领域：自动控制 Control
  - 总 star：19538
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己打印、自己装的扫地机器人，用二维激光建图并在本地导航，常规功能不依赖云。搜索描述写的就是开源扫地机器人。README 仍写明现在不能装出来，今天只能跑仿真；组装说明要等第一份物料单在真机上核对之后，清单里已有一份粗略物料单。话题含 ros2 与 slam，所以完整条目放在自动控制；话题含 esp32，嵌入式一节一行带过。
  - 领域：自动控制 Control
  - 总 star：13323
- [betaflight/betaflight](https://github.com/betaflight/betaflight)
  - 说明：给穿越机、自由式、长航时和固定翼提供一套开源飞控固件，让不同飞控板跑同一套飞行控制。搜索描述写的就是开源飞控固件。README 写本仓库是跑在飞控上的固件，并列出 STM32、实验性 ESP32 等目标；搜索话题没有这些词，不跨到嵌入式。话题含 flight-controller。构建命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：11863

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、oomwoo（自动控制完整，嵌入式一行）和 lingbot-map（自动控制完整，AI 一行）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。除 `Aleksoid1978/MPC-BE` 的路径是 `docs/README.md` 外，文件名都是 `README.md`：`ggml-org/llama.cpp`、`jundot/omlx`、`bve/OpenOSC`、`melihkoray/phosphor`、`zacharyinserra/deskhub`、`sunsky007007-tech/sky-memo`、`elitehomeznoida20-blip/dma-firmware-customization`、`wrong-nebula/forma`、`simplexai-labs/linger`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`huggingface/transformers`、`langgenius/dify`、`Comfy-Org/ComfyUI`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`walmfml88886666/go2-rule-based-inspection-navigation`、`AtsushiSakai/PythonRobotics`、`Robbyant/lingbot-map`、`makerspet/oomwoo`、`betaflight/betaflight`、`ruvnet/RuView`、`raysan5/raylib`、`78/xiaozhi-esp32`、`lvgl/lvgl`、`arendst/Tasmota`、`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`、`saltyfireball/bad-llc`、`darkfibr/artex-forensics`、`Finbuckle/Finbuckle.MultiTenant`。`dma-firmware-customization` 的 README 没有 ESP32，身份改写的配置、构建和步骤未写入正文。`artex-forensics` 的漏洞细节未写入正文。`OpenOSC`、`phosphor`、`deskhub`、`sky-memo`、`slam-dunk`、`go2`、`lingbot-map-v2`、`mobile-agent-testers`、`opengame`、`forma`、`betaflight` 的烧录、安装或运行步骤未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 14 条，规则命中 2 条，清单类排除 1 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 14 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 14 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`Niko1221/Strata` 51957→51961，`thesysdev/openui` 18176→18177，`Alishahryar1/free-claude-code` 77234→77235，`VoltAgent/awesome-design-md` 134752→134754，`ArnasDon/wacrm` 3252→3253。`ggml-org/llama.cpp`（137617，169）与 `jundot/omlx`（24466，75）两次一致。正文用第一次解析的数字。今日页面本身有 14 条，不是解析丢条。
- 命中：`ggml-org/llama.cpp`（137617，169；描述 “LLM inference in C/C++”）、`jundot/omlx`（24466，75；描述里的 LLM）。
- 清单类排除：`VoltAgent/awesome-design-md`（134752，1682；名称含 awesome，描述是一份 DESIGN.md 合集）。正文不收。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`mattpocock/skills`（340450，1117；“Skills for Real Engineers”，没有 `llm`）、`thesysdev/openui`（18176，969；“Generative UI” 不是 diffusion，也没有 `llm`）、`Niko1221/Strata`（51957，787；“Big AI models”，没有 `llm`）、`Infisical/infisical`（31942，513；“AI Agents” 是空格写法，不等于 `ai-agents`）、`Alishahryar1/free-claude-code`（77234，388；描述里没有 `llm`）、`ChromeDevTools/chrome-devtools-mcp`（60965，346；“coding agents”，名称里的 mcp 是裸 mcp）、`bitcoin/bitcoin`（91298，309）、`cursor/plugins`（21889，276；Cursor 插件规范）、`unslothai/unsloth`（81190，175；“LLMs” 不等于 `llm`，“diffusion models” 里的 diffusion 不在强特征描述词里，页面又没有 topics）、`ArnasDon/wacrm`（3252，156；WhatsApp CRM）、`figma/mcp-server-guide`（2386，36；名称里的 mcp 是裸 mcp）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-06 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-06 stars:>2`。HTTP 200。`total_count=451`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（1009）、`melihkoray/phosphor`（264）、`zacharyinserra/deskhub`（199）、`sunsky007007-tech/sky-memo`（183）、`elitehomeznoida20-blip/dma-firmware-customization`（165）。窗口起点从 2026-11-05 移到 2026-11-06。昨日同页的 `PopaSpinka/PopkaStudio` 创建于 `2026-11-05T20:36:25Z`，落在新窗口外，本次不返回，不猜 star。`sky-memo` 新进入前 5。这 5 个仓库的 `created_at` 都落在新窗口内。昨日搜索总 star 是 OpenOSC 917、phosphor 261、deskhub 198、dma 165。今日是 OpenOSC 1009、phosphor 264、deskhub 199、dma 165。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`dma-firmware-customization` 的话题含 `esp32`，README 全文没有 ESP32。`phosphor` 与 `sky-memo` 的话题 `esp32-s3` 按词边界计入 esp32。`deskhub` 话题为空，靠描述里的 ESP32。`OpenOSC` 的 README 仍写英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语，并仍写可选 ESP32-C3，搜索话题没有 esp32。`sky-memo` 的话题 `ai` 不是关键词，README 点名的模型不在搜索描述和话题里，不跨到 AI。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（6104，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-06 stars:>2`。HTTP 200。`total_count=2716`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/forma`（9698）、`simplexai-labs/linger`（6190）、`alesha-pro/llm.asm`（6104）、`nexu-io/opengame`（5634）、`pierridotite/mobile-agent-testers`（3681）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 forma 7671、linger 6109、llm.asm 5831、opengame 5453、mobile-agent-testers 3517。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`llm.asm` 的搜索描述现写 Tiny C 与热重载；README 表格里 01、02、03 行仍是 33,248 B、50,668 B、33,872 B。`opengame` 的搜索描述写 100 个以上游戏、20 个以上代理和 9 个广告网络，README 写 25 个模板、22 个代理和 8 个游戏平台。`forma` 的搜索描述写 1.2 MB，README 标题写大约 1.7 MB 本机和大约 0.8 MB WASM。`linger` 的 Apple M5 Ultra 一行现写 8K 到 256K 是 121 到 105 token/s，并多了笔记本 RTX 5060 的 50.0 到 33.6。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-06 stars:>2`。HTTP 200。`total_count=6`，返回 5，规则保留 2，未命中 3。剩余配额 25。`total_count=6`，接口只给了前 5 条，第 6 条未猜测。规则留下的两条经人工剔除后，正文无新项目。未命中按脚本丢弃列表的顺序是 `SicTerm/sicterm`（4）、`EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP`（4）、`SicoKaleb/SicoAutoTerms`（3）。`slashsci-library`、`SIC-Ecommerce-MVK`、`sicterm` 与 `SICIP` 同为 4 星。脚本把命中和未命中分成两份列表，没有保存这五条在接口里的先后，本次不补查、不猜测。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；搜索描述为空，名称 `SIC-Ecommerce` 按词边界命中 `sic`，`created_at` 为 `2026-12-03T06:07:33Z`）。README 标题是电商销售分析和推荐仪表板，写大约 23 万条订单行、550 个产品和 22 个类目，不是碳化硅器件。正文不收。
  - 名称词边界未命中：`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）、`DOKKHO-E_Commerce-Porject-SICIP`（4；名称 `SICIP` 不等于 `sic`，搜索描述为空）、`SicoAutoTerms`（3；`Sico` 不等于 `sic`，描述与碳化硅无关，原文不引用）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-06 stars:>2`。HTTP 200。`total_count=88`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 23。规则留下的 `bad-llc` 和 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页是 `saltyfireball/bad-llc`（113）、`gibletto/mvc2-naomi-dc`（111）、`Statecraft-Labs/isometric-cities`（93）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（88）、`darkfibr/artex-forensics`（81）。`bad-llc` 昨日搜索是 113，本次仍是 113。`artex-forensics` 昨日搜索是 80，本次是 81。`mvc2-naomi-dc` 昨日是 107，本次是 111。`lumix-s5-all-in-one` 昨日是 83，本次是 88。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`saltyfireball/bad-llc`（总 star 113）。仓库名里的 `llc` 和描述里的 `bad.llc` 是网站域名，README 写这是 Bad Omen 的落地页，托管在 Cloudflare Pages，不是谐振变换器 LLC。正文不收。`darkfibr/artex-forensics`（总 star 81）。搜索描述末尾是 “Blackfish Security LLC”，README 标题是 “ARTEX Forensics — Blackfish Security LLC”，不是谐振变换器。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不因 README 里出现的字样跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`gibletto/mvc2-naomi-dc`（111）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（93；描述里的 DC 是城市示例，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（88；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证和刷写步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-06 stars:>2`。HTTP 200。`total_count=115`，返回 5，规则保留 3，未命中 2。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（688）、`jacobvm04/slam-dunk`（169）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）。`lingbot-map-v2` 昨日搜索是 679，本次是 688。`slam-dunk` 昨日搜索是 169，本次仍是 169。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（688）、`slam-dunk`（169）、`melodee-sample`（101）、`go2-rule-based-inspection-navigation`（69）、`pulsar-echorec`（59）。窗口起点从 2026-11-05 移到 2026-11-06。昨日同页的 `Leonhart999/slam-autonav-console` 创建于 `2026-11-05T19:36:17Z`，落在新窗口外，本次不返回，不猜 star。
  - 名称和 topics 未命中：`keremimo/melodee-sample`（总 star 101；搜索描述写 “Melodee groovebox for the Akai MPC Sample”，描述里的 Akai MPC 不是强特征词，名称和话题也没有 `mpc`）。正文不收。昨日搜索是 101。`HighOnline46/pulsar-echorec`（总 star 59；描述是磁鼓回声插件，写了 motor speed wobble，空格写法不等于 `motor-control`）。正文不收。

### C. 领域常青（`pushed:>=2026-11-29 stars:>3`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-11-29 stars:>3`。HTTP 200。`total_count=1408`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=1`、`per_page=5`，本页是总结果里按总 star 排序后的第 1 到第 5 条。本查询正文：`ruvnet/RuView`（106220）、`raysan5/raylib`（35895）、`78/xiaozhi-esp32`（34233）、`lvgl/lvgl`（25332）、`arendst/Tasmota`（25061）。另有 1 条一行来自自动控制常青检索：`makerspet/oomwoo`（13323，话题含 esp32）。它不在本查询本页。`RuView` 的 82.3% 仍是留出时间三元组准确率；设备端姿态模型的 3.0% 和 MM-Fi 的 82.69% / 83.59% 都是 README 数字。`raylib` 的话题 `riscv` 不等于 `risc-v`。`xiaozhi` 搜索没有 `llm`。`Tasmota` 的 README 写了 Modbus，搜索话题没有 `modbus`。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-11-29 stars:>3`。HTTP 200。`total_count=10029`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 26。正文保留 `huggingface/transformers`（169662）、`langgenius/dify`（162475）、`Comfy-Org/ComfyUI`（150100）。按总 star，本页顺序是 agency-agents、transformers、dify、langflow、ComfyUI。`page=1` 是总结果里的第 1 到第 5 条。`transformers` 靠话题 `llm`、`pytorch` 与 `transformer`。`dify` 靠话题 `llm`。`ComfyUI` 靠话题 `pytorch`；话题 `stable-diffusion` 按词边界计入 diffusion。另有 1 条一行来自自动控制常青检索：`Robbyant/lingbot-map`（19538，话题含 computer-vision）。它不在本查询本页。
  - 未命中：`msitarzewski/agency-agents`（总 star 173261；名称 `agency-agents` 不等于 `ai-agents`，描述没有 `llm`）。它的总 star 高于 transformers。`langflow-ai/langflow`（总 star 157112；描述是 “AI-powered agents”，不等于 `ai-agents`）。它的总 star 夹在 dify 和 ComfyUI 之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-11-29 stars:>3`。HTTP 200。`total_count=36`，返回 5，规则保留 0，排除清单 0，未命中 4，另有 1 条只命中 AI。剩余配额 24。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条。按总 star，本页顺序是 `SickChill/sickchill`（2452）、`source-academy/sicp`（1025）、`SickGear/SickGear`（809）、`g0aty/SickoMenu`（332）、`microsoft/Sico`（292）。规则没有留下功率器件条目，正文无完整条目。
  - 名称词边界未命中：`sickchill`（2452；名称 `SickChill` 不等于 `sic`）、`sicp`（1025；名称 `sicp` 不等于 `sic`，描述是 SICP 的排版源）、`SickGear`（809；不等于 `sic`）、`SickoMenu`（332；名称 `Sicko` 不等于 `sic`，描述是 Among Us 的工具）。
  - 只命中 AI、不在 AI 常青前 5：`microsoft/Sico`（292；名称 `Sico` 不等于 `sic`，话题含 `llm`，描述是企业数字员工平台）。不跨节。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-11-29 stars:>3`。HTTP 200。`total_count=420`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 22。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条。规则留下的 `Finbuckle.MultiTenant` 经人工剔除后，正文无完整条目。按总 star，本页顺序是 `dalathegreat/Battery-Emulator`（3063）、`tbnobody/OpenDTU`（2219）、`NVIDIA/dcgm-exporter`（1949）、`Finbuckle/Finbuckle.MultiTenant`（1636）、`mjbots/moteus`（1412）。
  - 人工剔除：`Finbuckle/Finbuckle.MultiTenant`（总 star 1636）。搜索描述写 “created and maintained by Finbuckle LLC”，README 标题旁的版本标记是 11.0.0，并写本发行支持 .NET 11。这里的 LLC 是公司后缀，不是谐振变换器。正文不收。
  - 名称、话题和搜索描述未命中电力电子：`Battery-Emulator`（3063；描述里的 inverters 是复数，不等于 `inverter`）。`OpenDTU`（2219；描述里的 Inverters 是复数，不等于 `inverter`。话题含 `esp32`，不在嵌入式常青前 5，不跨节）。`dcgm-exporter`（1949；名称 `dcgm` 不等于 `dc-dc`）。`moteus`（1412；描述是 “Brushless DC motor controller”，空格写法不等于 `motor-control`）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-11-29 stars:>3`。HTTP 200。`total_count=269`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。正文保留 `AtsushiSakai/PythonRobotics`（31027）、`Robbyant/lingbot-map`（19538）、`makerspet/oomwoo`（13323）、`betaflight/betaflight`（11863）。按总 star，本页顺序是 PythonRobotics、lingbot-map、oomwoo、betaflight、MPC-BE。`page=1` 是总结果里的第 1 到第 5 条。`lingbot-map` 在 AI 一行，`oomwoo` 在嵌入式一行。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Aleksoid1978/MPC-BE`（总 star 4793；名称 `MPC-BE` 按词边界命中 `mpc`）。README 路径是 `docs/README.md`，标题是 Media Player Classic - Black Edition，写的是 Windows 上的音视频播放器，不是模型预测控制。正文不收。

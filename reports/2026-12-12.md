# GitHub 领域日报 · 2026-12-12

生成时间：2026-12-12 07:32（北京时间）。数据拉取开始于 2026-12-12 07:32:21（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-12（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-05 及之后有推送、总 star > 3。轮换页 `page = (当年第 346 天 mod 4) + 1 = 3`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替编程代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender；总 star 18447，没有 24 小时新增数据。它仍是近 30 天新项目里星数最高的命中仓库。
2. [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron) 在 AWS Trainium 上做生产用的大模型推理，让并发升高之后每个用户还能分到 token；总 star 3372，没有 24 小时新增数据。它新进入 AI 新项目前 5，创建于 2026-12-05。
3. [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com) 把拍下来的原理图变成可以一步步在面包板上搭出来的布局，并在通电前标出接反、缺电阻这类错误；总 star 236，没有 24 小时新增数据。它新进入嵌入式新项目前 5。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [langbot-app/LangBot](https://github.com/langbot-app/LangBot)，stars today 1555，描述里的 “AI agents” 是空格写法，不等于 `ai-agents`。[bve/OpenOSC](https://github.com/bve/OpenOSC) 仍是嵌入式新项目里星数最高的仓库，总 star 1244。昨日在 AI 新项目前 5 的 [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) 这次不在前 5，不猜它现在的总 star。

## A. 今日热度

Trending 页面解析到 15 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 15 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言有英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语。构建要求写的是 PlatformIO，并写 ST 平台和 ARM 工具链钉在 `platformio.ini` 里、会自动装上。组件清单这次仍写 STM32CubeH7（CMSIS、HAL 和 USB Device 库）和 LVGL 9.6.0。话题含 `lvgl`、`stm32`、`stm32h7`、`embedded` 与 `firmware`。可选的 ESP32-C3 或 ESP32-S3 配套仍写在功能列表里，用来给 ZT703S 做 Wi-Fi 和蓝牙 SCPI，并写它按 ESP-IDF 构建；搜索话题没有 `esp32`。烧录步骤不写入正文。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1244
- [MehaanM/Operation-Phantom32](https://github.com/MehaanM/Operation-Phantom32)
  - 说明：给 ESP32 做一套可在浏览器里烧录的无线安全研究固件，用持续集成覆盖多块板，而不是只留一份单文件示例。搜索描述写 13 块板的持续集成、浏览器烧录、测试覆盖率 85%，并写不必另装驱动。README 写 13 个构建环境、2113 项自动测试、行覆盖率门槛 85%，许可证是 MIT，徽章写 PlatformIO 6.2.0。搜索接口的语言字段是 C，README 徽章写 C++14。话题含 `esp32`、`esp32-c3`、`esp32-s3`、`embedded` 与 `firmware`。攻击手法和模块清单不写入正文。`created_at` 为 `2026-11-14T22:05:21Z`。
  - 领域：嵌入式 Embedded
  - 总 star：298
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏，正文点到的是靠敲桌子操作的 21、灯塔看守和电台页。VirusTotal 徽章仍写 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 `esp32` 与 `esp32-s3`。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：290
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；没有网络时录音留在卡上，队列每 30 秒再试一条，三次尝试后改名为 `failedNNN`、不再占队列，音频不删。三分钟没有按键、也没有翻页，就进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 `esp32` 与 `esp32-s3`；话题里的 `ai` 不是本次关键词。README 里出现的模型名不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：256
- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻、电解电容装反这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 Claude 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种，从电阻和 555 到逻辑芯片和运放。微控制器写了放在面包板旁边的 Arduino Uno 和两块 ESP32，以及坐在板上的 Arduino Nano 和 Raspberry Pi Pico。Hacker News 徽章写 2026 年 12 月 11 日上了首页。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。README 里 MOSFET 的复数写法不在搜索描述和话题里，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：236
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：7055。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token 和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：18447
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s，显存仍是 22,398 / 24,576 MiB。这些是 README 的说法，不是本次实测。同一页的表格还列出较小的 CPU 部分：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行不展开。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：7055
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：6705
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个 Claude Code 代理在 GitHub 免费运行器上的 iOS 模拟器和 Android 模拟器里同时试用手机应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个代理、20 部手机。README 页首视频说明写那一次 LocalSend 录屏用了 14 种语言、一共报了 103 个问题；正文表格把同一次 LocalSend 写成 20 部手机、14 种语言、46 个不同缺陷、69 分钟、4.62 美元。另写每次大约每个手机 0.15 到 0.55 美元。这些是 README 对那次演示和那些运行的说法，不是本次实测。话题含 `llm` 与 `ai-agents`。许可证是 MIT。安装和启动命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：4358
- [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron)
  - 说明：在 AWS Trainium 上做生产用的大模型推理，让并发升高之后每个用户还能分到 token，而不是只在单用户基准上看起来快。搜索描述是 “Performance-engineered production LLM inference engine and NKI kernel stack for AWS Trainium, built on vLLM.” README 写目前服务的是 Amazon Ergo，1.1T 参数的混合专家模型，512K 上下文，放在一台 `trn2.48xlarge`（16 块 Trainium2）上。表里 12 月 5–6 日基线的 P90 token/秒/用户是：C1 14.0、C4 11.5、C8 4.34、C16 0.97、C24 0.57、C32 0.46。12 月 10 日标成初步结果的 decode buckets 写 C1 19.9、C4 12.8，并写这是另一台机器、C1 和 C4 各有 1 次 profiling 错误，还没有做同机对照。这些是 README 的数字，不是本次实测。话题含 `llm-inference`（按词边界计入 `llm`）与 `pytorch`。话题里的 `vllm` 不等于 `llm`。安装和启动命令不写入正文。`created_at` 为 `2026-12-05T14:06:06Z`。
  - 领域：AI
  - 总 star：3372
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：759。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：把流式三维重建做成可以边走边更新的模型，用来在长轨迹上维持一张几何一致的地图，而不是每来一帧就从头重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 表 2 仍写序列平均、Sim(3) 对齐后的绝对轨迹误差：KITTI 17.56 米、VBR 17.01 米、Oxford Spires 6.17 米，并写这是在线流式设定。这些是 README 引用技术报告的数字，不是本次实测。许可证是 CC BY-NC 4.0，arXiv 编号 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。话题里的 `3d-vision` 不等于 `computer-vision`。安装和数据准备步骤不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：759
- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、走得很长的视觉惯性里程计补上相机标定漂移和陀螺仪内参，让离线光束法平差在野外长轨迹上不再停在公开提交的那一档。搜索描述是 “SLAM Dunk: A recipe for long horizon egocentric SLAM in the wild”。README 写在 LaMAria 训练集上，把这两项放进平差后，控制点分数从 69.1 升到 82.4，并写测试集上与 Aria 的 SLAM 打平，五个类里有三个超过它，UZH-FPV 排行榜排第二。这些是 README 的说法，不是本次实测。许可证写的是 AGPL-3.0-only。话题为空，靠仓库名里的 slam 计入。运行命令不写入正文。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：170
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：让 Unitree Go2 四足机器人按事先量好的地图和规则巡检，在室内和室外沿规划好的观察点走，而不是每次都现场重新搜一条路。搜索描述是 “Rule-based navigation for indoor and outdoor quadruped inspection”。README 徽章写现场栈是 ROS 2 Humble，仿真是 MuJoCo 3.10.0；搜索话题没有 `ros2`。同一页写一段 1,040 秒的室内重放，把 IMU 轴旋转和横滚俯仰融合权重一起改掉之后，估计轨迹的垂直跨度从 5.97 米降到 0.89 米。这是 README 对那次对照的说法，不是本次实测。话题含 `slam`。路线计算和部署步骤不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69
- [schan-lab/Mobile-SLAM](https://github.com/schan-lab/Mobile-SLAM)
  - 说明：把 Livox Mid-360 直接接到 Android 手机上，走路时在手机里做激光惯性里程计，当场得到三维地图，不必先把点云送到电脑。搜索描述为空，靠仓库名里的 slam 计入。README 写手机要 Android 10 及以上，开发机是一台 Galaxy（Android 17）；没有雷达时可以用演示数据试活显示、建图和保存 PCD。它也可以把同一路数据存成 ROS 2 的 MCAP，搜索话题没有 `ros2`。许可证是 MIT。网络地址、密钥和安装步骤不写入正文。`created_at` 为 `2026-11-12T01:28:36Z`。
  - 领域：自动控制 Control
  - 总 star：53

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 3 页，本页是各查询按总 star 排序后的第 11 到第 15 条。

### 嵌入式 Embedded

- [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder)
  - 说明：ESP32 上的一套 Wi-Fi / 蓝牙工具。搜索描述写的就是这个用途。手法不写入正文。话题含 `esp32`、`esp32-c5`、`esp32-s2` 与 `firmware`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：13392
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13364。这条在嵌入式常青本页，不在自动控制本页。
- [esphome/esphome](https://github.com/esphome/esphome)
  - 说明：用一份配置文件描述 ESP32、ESP8266、BK72xx 和 RP2040 上的传感器与开关，再由 Home Assistant 远程控制，而不必为每块板另写一套固件。搜索描述写的就是这个配置系统。话题含 `esp32`。配置示例不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：12266
- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)
  - 说明：给 xiaozhi-esp32 设备提供后端，用来搭一台能控制这些板子的服务器。搜索描述写的就是这个后端。README 写实现用 Python、Java 和 Vue，并写支持 MQTT+UDP 和 Websocket。话题含 `esp32`。话题里的 `mcp-server` 不是本次 AI 关键词。搜索描述和话题没有 `llm`，不跨到 AI。部署步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：11570
- [francescopace/espectre](https://github.com/francescopace/espectre)
  - 说明：用房间里已有的 Wi-Fi，把一块 ESP32 做成不靠摄像头和麦克风的动作传感器，有人走动就报运动。搜索描述写它是 ESP32 上的 Wi-Fi 动作感知平台，带 C++ SDK、ESPHome、原生和 Matter 前端。话题是 `esp-32`，词边界不等于 `esp32`，靠描述里的 ESP32 计入。README 写支持 ESP32-C6、ESP32-C5、ESP32-C3、ESP32-S3、ESP32-S2 和经典 ESP32，并写一手代码是 GPLv3，符合条件的部分另有商业许可，ESPHome 前端仍只按 GPLv3。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9969
- [okalachev/flix](https://github.com/okalachev/flix) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：2604。这条来自自动控制常青检索，不在嵌入式本查询本页。

### AI

- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
  - 说明：在编程代理旁边再跑一个记笔记的代理，把这次会话里做过的事压成下次还能用的上下文，免得新开会话又从零读文件。搜索描述写它压缩会话并在之后的会话里注入相关上下文，并点了 Claude Code、OpenClaw、Codex、Gemini、Hermes、Copilot 和 OpenCode。README 写版本徽章是 17.3.7，Node.js 徽章是 `^20.19 || >=22.12`；并写选择 claude-mem observer 时，安装程序会打开一个要求支付方式的 30 天试用结账页。这些是 README 的说法。话题含 `ai-agents`。话题里的 `rag` 不是本次关键词。安装命令不写入正文。
  - 领域：AI
  - 总 star：122605
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
  - 说明：把 Gemini 放进终端，当作一个开源的命令行代理来用。搜索描述写的就是把 Gemini 带进终端。README 写免费的个人访问和 Google AI Pro / Ultra 已在 2026-06-18 转到 Antigravity CLI；并写 Gemini 4 Argon 及以上、免费档和 Google AI 账号用 Antigravity CLI，本仓库面向企业版。话题含 `ai-agents`。话题里的 `mcp-client` 与 `mcp-server` 不是本次 AI 关键词。安装命令不写入正文。
  - 领域：AI
  - 总 star：109915
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  - 说明：这本书的配套代码，用 PyTorch 从头实现一个类似 GPT 的模型，并带上预训练和微调。搜索描述写的就是一步步实现。README 写 ISBN 9781633437166。这是一本书自己的代码仓库，不是外部公开课清单，正文保留。话题含 `llm` 与 `pytorch`。
  - 领域：AI
  - 总 star：109851
- [pytorch/pytorch](https://github.com/pytorch/pytorch)
  - 说明：用 Python 做张量计算和动态神经网络，并靠 GPU 把这两件事加速。搜索描述写的就是带 GPU 加速的张量和动态神经网络。README 把这两点写成 NumPy 式的张量计算，以及基于磁带的自动微分。仓库名是 pytorch，话题里没有单独的 `pytorch`。示例代码不写入正文。
  - 领域：AI
  - 总 star：105928
- [MRPT/mrpt](https://github.com/MRPT/mrpt) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：2182。这条来自自动控制常青检索，不在 AI 本查询本页。

### 功率器件 Power Devices

- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware) — 见下方「电力电子电源」完整条目。话题含 igbt，此处不展开。领域：功率器件 Power Devices。总 star：29。这条在功率器件常青本页。同时命中的 motor-control 不再单列自动控制，同一仓库只占两个领域节。
- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS) — 见下方「电力电子电源」完整条目。话题含 mosfet，此处不展开。领域：功率器件 Power Devices。总 star：17。这条在功率器件常青本页。

本页没有以功率器件为最贴近领域的完整条目。

### 电力电子电源 Power Supply

- [AndyShaman/BYDMate](https://github.com/AndyShaman/BYDMate)
  - 说明：在比亚迪 DiLink 车机上直接读电池管理系统的数据，把行车电脑低估的电耗补成实际消耗，并记下行程和充电。搜索描述写分屏、仪表导航、盲区摄像头，以及真实的 BMS 消耗。README 写原厂电脑把消耗低估 10% 到 30%，BYDMate 从 BMS 的 energydata 读数；并写从 3.0.0 起直接走车辆系统服务，不再需要第三方应用 D+。SoH 写明在豹 3 和 DiLink 3.0（元 UP）上确认过，其它车型的健康卡片没有这个字段。支持的系统写了 DiLink 3.0、4.0、5.0、5.1 和 UI7。搜索描述里的 “voice AI agent” 是空格写法，不等于 `ai-agents`。话题里的 `ai` 不是本次关键词，不跨到 AI。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：589
- [fl4p/batmon-ha](https://github.com/fl4p/batmon-ha)
  - 说明：让 Home Assistant 通过蓝牙连上 JK、JBD、Daly、ANT、SOK 等电池管理系统，在家里看电芯和电流，而不必为每一种表再写一个集成。搜索描述写的就是这个蓝牙连接。README 开头写用主机自己的蓝牙，不另加 USB、串口、RS485 或 ESP32；后文又写一部分 BMS 可以改走 USB 转 RS485。搜索话题没有 `esp32`，不跨到嵌入式。接线步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：538
- [OpenVVVF/Hardware](https://github.com/OpenVVVF/Hardware)
  - 说明：做一套开源的大功率三相电压源逆变器，用来驱动三相交流电机，并带一块独立的安全协处理器，而不是只给一份仿真模型。搜索描述写独立的安全协处理器、隔离的门极驱动，以及用节点式代码生成来配置。README 写用户文档和安全分析已经挪到另一个仓库，固件在 OpenVVVF/RTE。话题含 `traction-inverter`（按词边界计入 `inverter`），所以完整条目放在电力电子；话题含 `igbt`，功率器件一节一行带过。话题里的 `motor-control` 不再单列自动控制。装配、器件选型和保护电路不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：29
- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS)
  - 说明：给 Home Assistant 主机和有线调制解调器做一台 12 V 磷酸铁锂不间断电源，停电时撑住设备，并在电池见底前把主机关机。搜索描述仍写第一次完整停电验证是 2026-05-06，送出 4.18 Ah / 53.3 Wh。README 写 2026-09-15 从放电开始到低压断开测得 2.5331 Ah / 31.821 Wh，并写 2026 年 9 月以前的运行时间和容量数字，包括原先引用的约 4.18 Ah，描述的是已经不存在的电池包和负载。主人备注写 2026-12-02 计划拆成两套：12 V 给调制解调器，18 V 给主机；2026-12-06 又写拆分之后，一块新的 XIAO ESP32-C3 加 INA260 的 Rev 3 板去看 12 V 那一路。Rev 3 上理想二极管的位置仍没装芯片，2026-12-02 的主人备注写用跳线代替。话题含 `power-supply`，所以完整条目放在电力电子；话题含 `mosfet`，功率器件一节一行带过。XIAO ESP32-C3 不在搜索话题里，不跨到嵌入式。装配和接线不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：17

### 自动控制 Control

- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己组装的家用扫地机器人，用二维激光雷达建图并自己导航，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能按物料单装出来，今天只能跑仿真，组装说明要等第一份物料单在真机上核对之后。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。它来自嵌入式常青检索，不在自动控制本页。装配步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13364
- [okalachev/flix](https://github.com/okalachev/flix)
  - 说明：用通用零件从零做一台基于 ESP32 的四旋翼，给飞行控制的教学和研究一个能飞的最小系统。搜索描述是 “Making an ESP32-based quadcopter from scratch”。README 写固件大约 2000 行 Arduino，通信用 MAVLink，走 Wi-Fi 或 ESP-NOW；版本 1.1 是 3D 打印机架。话题含 `flight-controller`，所以完整条目放在自动控制；话题含 `esp32` 与 `firmware`，嵌入式一节一行带过。物料表里的 MOSFET 不在搜索描述和话题里，不跨到功率器件。焊接和接线不写入正文。
  - 领域：自动控制 Control
  - 总 star：2604
- [nv-tlabs/vipe](https://github.com/nv-tlabs/vipe)
  - 说明：从一段普通视频里估计相机内参、相机运动和接近真实尺度的稠密深度，用来给几何感知准备标注，而不必先摆一套动作捕捉。搜索描述是 “ViPE: Video Pose Engine for Geometric 3D Perception”。README 的 2026 年 12 月条目写发布了 ViPE4D，用前馈的四维先验和稠密光束法平差同时出相机位姿、内参、深度和点跟踪，并写先验可选 Pi4。2026 年 11 月的速度说明仍写 Depth Pro L 大约 16 FPS、Depth Pro H+ 大约 14 FPS、MoGe-2 大约 12 FPS。这些是 README 的数字，不是本次实测。许可证指向 NVIDIA 的非商业许可。arXiv 编号 2508.10934。话题含 `slam`。运行命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：2242
- [MRPT/mrpt](https://github.com/MRPT/mrpt)
  - 说明：给移动机器人提供一套定位、建图和运动估计的 C++ 库，让研究代码不必从粒子滤波和地图结构写起。搜索描述是 “The Mobile Robot Programming Toolkit (MRPT)”。README 写 MRPT 3 用现代 C++17，平台表里列了 ROS 2 Humble、Jazzy、Kilted、Lyrical 和 Rolling。搜索话题没有 `ros2`。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2182
- [ROBOTIS-GIT/turtlebot3](https://github.com/ROBOTIS-GIT/turtlebot3)
  - 说明：给 TurtleBot3 这台小型移动机器人提供 ROS 软件包，用来做移动、导航和 SLAM 实验。搜索描述是 “ROS packages for Turtlebot3”。README 没有写 ROS 2，正文不把它写成 ROS 2。话题含 `ros` 与 `slam`，没有 `ros2`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2115

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、lingbot-map-v2（自动控制完整，AI 一行）、oomwoo（自动控制完整，嵌入式一行）、flix（自动控制完整，嵌入式一行）、MRPT（自动控制完整，AI 一行）、OpenVVVF（电力电子完整，功率器件一行；motor-control 不单列）、DIY-LiFePO4-UPS（电力电子完整，功率器件一行）。lingbot-map-v2 不在 AI 常青页上再写一行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200，文件名都是 `README.md`：`bve/OpenOSC`、`MehaanM/Operation-Phantom32`、`melihkoray/phosphor`、`sunsky007007-tech/sky-memo`、`boraiks/circuitplan.com`、`justcallmekoko/ESP32Marauder`、`makerspet/oomwoo`、`esphome/esphome`、`xinnan-tech/xiaozhi-esp32-server`、`francescopace/espectre`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`Covex-Code/covex-neuron`、`thedotmack/claude-mem`、`google-gemini/gemini-cli`、`rasbt/LLMs-from-scratch`、`pytorch/pytorch`、`OpenVVVF/Hardware`、`wkcollis1-eng/DIY-LiFePO4-UPS`、`libsidplayfp/libresidfp`、`AndyShaman/BYDMate`、`fl4p/batmon-ha`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`walmfml88886666/go2-rule-based-inspection-navigation`、`schan-lab/Mobile-SLAM`、`okalachev/flix`、`nv-tlabs/vipe`、`MRPT/mrpt`、`ROBOTIS-GIT/turtlebot3`、`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`、`nexu-io/open-design`。`Operation-Phantom32` 与 `ESP32Marauder` 的攻击手法和模块清单未写入正文。`artex-forensics` 未读取 README，漏洞细节未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`OpenVVVF` 的装配、器件选型和保护电路未写入正文。`OpenOSC`、`phosphor`、`sky-memo`、`circuitplan`、`esphome`、`xiaozhi-esp32-server`、`espectre`、`sculta`、`opengame`、`mobile-agent-testers`、`covex-neuron`、`claude-mem`、`gemini-cli`、`pytorch`、`lingbot-map-v2`、`slam-dunk`、`go2`、`Mobile-SLAM`、`oomwoo`、`flix`、`vipe`、`MRPT`、`turtlebot3`、`BYDMate`、`batmon-ha`、`DIY-LiFePO4-UPS` 的烧录、安装、装配或运行步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 15 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 15 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 15 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`mksglu/context-mode` 36753→36755，`cloudflare/security-audit-skill` 85160→85161，`DietrichGebert/ponytail` 209352→209354。`langbot-app/LangBot`（23002，1555）、`XiaomingX/ai-money-maker-handbook`（12095，1312）、`hindsightai/hindsight`（70786，1288）、`zed-industries/gpui`（5376，1078）、`koala73/worldmonitor`（92908，673）、`xtool-org/xtool`（17454，531）、`MiniMax-AI/minimax-code`（3321，413）、`forcedotcom/sf-skills`（1504，213）、`KKKKhazix/khazix-skills`（23447，175）、`weave-os/router`（6009，93）、`PathOfBuildingCommunity/PathOfBuilding-PoE2`（2092，47）、`MervinPraison/PraisonAI`（10038，24）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 15 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`langbot-app/LangBot`（23002，1555；“AI agents” 是空格写法，不等于 `ai-agents`；描述里的 ChatGPT、DeepSeek、Claude 不是 `llm`）、`XiaomingX/ai-money-maker-handbook`（12095，1312；副业项目合集，裸 ai 不计，没有 `llm`；名称不含 awesome，脚本没有把它标成清单）、`hindsightai/hindsight`（70786，1288；“Agent Memory That Learns” 没有 `llm`）、`zed-industries/gpui`（5376，1078；Rust 的界面框架）、`koala73/worldmonitor`（92908，673；实时地缘看板，描述里的 MCP 是裸 mcp，不是本次关键词）、`DietrichGebert/ponytail`（209352，645；“your AI agent” 是空格写法，不等于 `ai-agents`，没有 `llm`）、`xtool-org/xtool`（17454，531；跨平台的 Xcode 替代，用来构建 iOS 应用）、`mksglu/context-mode`（36753，469；“coding agent” 不等于 `ai-agents`，描述末尾的 Zero telemetry 不是 zephyr）、`cloudflare/security-audit-skill`（85160，453；“coding-agent skill” 不等于 `ai-agents`，没有 `llm`；审计步骤不写入正文）、`MiniMax-AI/minimax-code`（3321，413；名称和描述都没有 `llm`）、`forcedotcom/sf-skills`（1504，213；“curated collection of agent skills”，“agent skills” 不等于 `ai-agents`，没有 `llm`；名称不含 awesome，脚本没有把它标成清单）、`KKKKhazix/khazix-skills`（23447，175；AI Skills 合集，裸 ai 不计，没有 `llm`；名称不含 awesome，脚本没有把它标成清单）、`weave-os/router`（6009，93；给代理系统做模型路由，描述没有 `llm`）、`PathOfBuildingCommunity/PathOfBuilding-PoE2`（2092，47；描述为空）、`MervinPraison/PraisonAI`（10038，24；“AI agents” 是空格写法，不等于 `ai-agents`，没有 `llm`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-12 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-12 stars:>2`。HTTP 200。`total_count=464`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（1244）、`MehaanM/Operation-Phantom32`（298）、`melihkoray/phosphor`（290）、`sunsky007007-tech/sky-memo`（256）、`boraiks/circuitplan.com`（236）。窗口起点从 2026-11-11 移到 2026-11-12。昨日嵌入式前 5 的 `created_at` 都晚于 2026-11-11，没有因为窗口左移被排除。昨日搜索总 star 是 OpenOSC 1211、phosphor 283、sky-memo 251、esp32-euicc 228、deskhub 213。今日 `cyyself/esp32-euicc` 与 `zacharyinserra/deskhub` 不在前 5，不猜它们现在的总 star。新进入前 5 的是 `Operation-Phantom32`（298，`created_at` 为 `2026-11-14T22:05:21Z`）和 `circuitplan.com`（236，`created_at` 为 `2026-12-02T18:56:07Z`）。今日 OpenOSC、phosphor、sky-memo 是 1244、290、256。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`phosphor` 与 `sky-memo` 的话题 `esp32-s3` 按词边界计入 esp32。`Operation-Phantom32` 的话题 `esp32-c3`、`esp32-s3` 同样计入。`circuitplan.com` 靠话题 `esp32`。`OpenOSC` 的 README 组件清单仍写 STM32CubeH7 与 LVGL 9.6.0；配套仍写 ESP32-C3 或 ESP32-S3，搜索话题没有 esp32。`Operation-Phantom32` 的攻击手法未写入正文。`sky-memo` 的话题 `ai` 不是关键词。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（7055，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-12 stars:>2`。HTTP 200。`total_count=2909`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（18447）、`alesha-pro/llm.asm`（7055）、`nexu-io/opengame`（6705）、`pierridotite/mobile-agent-testers`（4358）、`Covex-Code/covex-neuron`（3372）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。窗口起点从 2026-11-11 移到 2026-11-12。昨日在前 5 的 `clipy-recorder/clipy` 创建于 2026-11-22，仍落在窗口内，但本次前 5 没有它，不猜它现在的总 star。`covex-neuron` 新进入前 5，`created_at` 为 `2026-12-05T14:06:06Z`。昨日搜索总 star 是 sculta 17425、llm.asm 6990、opengame 6604、mobile-agent-testers 4301、clipy 2303。今日前四名是 18447、7055、6705、4358。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的搜索描述仍写 Tiny C 与热重载；README 表格里 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6。00 行的体积列这次没有写出字节数。04 到 06 行不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。`covex-neuron` 靠话题 `llm-inference` 计入 `llm`，话题里的 `vllm` 不等于 `llm`。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（759，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-12 stars:>2`。HTTP 200。`total_count=9`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 25。`total_count=9`，接口只给了前 5 条，第 6 到第 9 条未猜测。规则留下的两条经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 排在这 5 条的最前。其余四条都是 4 星：`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`。脚本把命中和未命中分成两份列表，没有保存这四条在接口里的先后，本次不补查、不猜测。昨日搜索里 fake-sick 是 19，本次仍是 19。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；搜索描述为空，名称 `SIC-Ecommerce` 按词边界命中 `sic`，`created_at` 为 `2026-12-03T06:07:33Z`）。README 标题是电商销售分析和推荐仪表板，写大约 23 万条订单行、550 个产品和 22 个类目，不是碳化硅器件。正文不收。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，与碳化硅无关）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-12 stars:>2`。HTTP 200。`total_count=94`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 23。规则留下的 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（301）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（117）、`Statecraft-Labs/isometric-cities`（92）、`darkfibr/artex-forensics`（81）、`gibletto/cvs2-naomi-dc`（75）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-11 移到 2026-11-12。昨日搜索总 star 是 Luminol 294、lumix 115、isometric-cities 92、artex 81、cvs2-naomi-dc 75。今日是 301、117、92、81、75。这是两次搜索的总 star，没有 24 小时新增字段。昨日不在前 5 的 `gibletto/mvc2-naomi-dc` 本次仍不在，不猜它现在的总 star。
  - 人工剔除：`darkfibr/artex-forensics`（总 star 81）。搜索描述末尾是 “Blackfish Security LLC”，不是谐振变换器。本次没有读取它的 README。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（301）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。刷写和解锁步骤不写入正文。`gibletto/cvs2-naomi-dc`（75）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（92；描述里的 DC 是城市示例，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（117；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证和刷写步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-12 stars:>2`。HTTP 200。`total_count=104`，返回 5，规则保留 4，未命中 1。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（759）、`jacobvm04/slam-dunk`（170）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）、`schan-lab/Mobile-SLAM`（53）。`lingbot-map-v2` 昨日搜索是 755，本次是 759。`slam-dunk` 昨日搜索是 170，本次仍是 170。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。`Mobile-SLAM` 昨日搜索是 53，本次仍是 53。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（759）、`slam-dunk`（170）、`go2-rule-based-inspection-navigation`（69）、`Mobile-SLAM`（53）、`Sixxxb/Afterfield`（50）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-11 移到 2026-11-12。`Mobile-SLAM` 的 `created_at` 为 `2026-11-12T01:28:36Z`，落在窗口起点当天，仍在结果里。昨日在前 5 末尾的 `tum-vision/OrthoSLAM`（当时 49）本次不在前 5，不猜它现在的总 star。
  - 名称和 topics 未命中：`Sixxxb/Afterfield`（总 star 50；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-05 stars:>3`，`sort=stars`，`per_page=5`，`page=3`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-05 stars:>3`。HTTP 200。`total_count=1369`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=3`、`per_page=5`，本页是总结果里按总 star 排序后的第 11 到第 15 条。本查询正文：`justcallmekoko/ESP32Marauder`（13392）、`makerspet/oomwoo`（13364，一行，完整条目在自动控制）、`esphome/esphome`（12266）、`xinnan-tech/xiaozhi-esp32-server`（11570）、`francescopace/espectre`（9969）。上次第 3 页写在 2026-12-08 的报告里，当时是 flipperzero-firmware 17124、ESP32Marauder 13362、oomwoo 13341、esphome 12252、xiaozhi-esp32-server 11532。`flipperdevices/flipperzero-firmware` 这次不在本页，不猜它现在的总 star。`espectre` 新进入本页。两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`espectre` 的话题是 `esp-32`，不等于 `esp32`，靠描述里的 ESP32 计入。`ESP32Marauder` 只记是 Wi-Fi/蓝牙工具，手法不写入正文。另有 1 条一行来自自动控制常青：`okalachev/flix`（2604，话题含 esp32）。它不在本查询本页。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-05 stars:>3`。HTTP 200。`total_count=10402`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `thedotmack/claude-mem`（122605）、`google-gemini/gemini-cli`（109915）、`rasbt/LLMs-from-scratch`（109851）、`pytorch/pytorch`（105928）。按总 star，本页顺序是 claude-mem、open-design、gemini-cli、LLMs-from-scratch、pytorch。`page=3` 是总结果里的第 11 到第 15 条。`claude-mem` 与 `gemini-cli` 靠话题 `ai-agents`。`LLMs-from-scratch` 靠话题 `llm` 与 `pytorch`。`pytorch` 靠仓库名。上次第 3 页（2026-12-08）的正文是 claude-mem 122145、Agent-Reach 118256、gemini-cli 109747、LLMs-from-scratch 109684。`Panniantong/Agent-Reach` 这次不在本页，不猜它现在的总 star。`pytorch` 新进入本页。两处都是总 star，没有 24 小时字段。`claude-mem` 的版本徽章这次是 17.3.7。另有 1 条一行来自自动控制常青：`MRPT/mrpt`（2182，话题含 computer-vision）。它不在本查询本页。
  - 未命中：`nexu-io/open-design`（总 star 111969；描述是 “The 1st Collaborative AI Design Agent Workspace”，“AI Design Agent” 不等于 `ai-agents`，没有 `llm`）。它的总 star 夹在 claude-mem 与 gemini-cli 之间。上次第 3 页它是 111438。两处都是总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-05 stars:>3`。HTTP 200。`total_count=38`，返回 5，规则保留 3，排除清单 0，未命中 2。剩余配额 24。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条，不是失败。按总 star，本页顺序是 `OpenVVVF/Hardware`（29）、`vfat-io/sickle-public`（19）、`glacierbasil1835/fake-sick-script-portable`（19）、`wkcollis1-eng/DIY-LiFePO4-UPS`（17）、`libsidplayfp/libresidfp`（16）。两个 19 星在接口返回里是 sickle 在前、fake-sick 在后，按这份顺序记录。OpenVVVF 与 DIY 的完整条目在电力电子，这里各一行。剔除 libresidfp 之后，本页没有以功率器件为最贴近领域的完整条目。上次第 3 页（2026-12-08）是 Cogless 28、DIY 17，以及三条名称词边界。`rmingon/Cogless` 这次不在返回的 5 条里，不猜它现在的总 star。DIY 两次都是 17。这是总 star，没有 24 小时字段。
  - 人工剔除：`libsidplayfp/libresidfp`（总 star 16；话题含 `mosfet`，搜索描述是 “Cycle exact SID emulation”）。README 写的是 Commodore 64 的 SID 芯片仿真，覆盖 6581 和 8580，不是功率 MOSFET。正文不收。
  - 名称词边界未命中：`sickle-public`（19；名称 `sickle` 不等于 `sic`，描述是 “Public repo for Sickle contracts”）、`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-05 stars:>3`。HTTP 200。`total_count=410`，返回 5，规则保留 2，未命中 3。剩余配额 22。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。本查询完整条目是 `AndyShaman/BYDMate`（589）和 `fl4p/batmon-ha`（538）。另有两条完整条目来自功率器件常青第 3 页：`OpenVVVF/Hardware`（29，话题含 inverter）和 `wkcollis1-eng/DIY-LiFePO4-UPS`（17，话题含 power-supply）。它们不在本查询本页。按总 star，本查询本页顺序是 `hackthedev/dcts-shipping`（648）、BYDMate（589）、batmon-ha（538）、`dcm4che/dcm4chee-arc-light`（509）、`3dcitydb/3dcitydb`（491）。星数各不相同，顺序由总 star 决定。上次第 3 页（2026-12-08）的完整条目是 Sungrow（729）。`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant` 这次不在本页，不猜它现在的总 star。BYDMate 在 2026-12-09 的第 4 页是 569，batmon-ha 当时是 537。那两处和今天都是总 star，没有 24 小时字段。
  - 名称、话题和搜索描述未命中电力电子：`dcts-shipping`（648；名称里的 dcts 不等于 `dc-dc`，描述是自托管软件项目）、`dcm4chee-arc-light`（509；名称里的 dcm 不等于 `dc-dc`，描述是 DICOM 归档应用）、`3dcitydb`（491；名称里的 3dc 不等于 `dc-dc`，描述是 CityGML 数据库）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-05 stars:>3`。HTTP 200。`total_count=287`，返回 5，规则保留 4，排除清单 1，未命中 0。剩余配额 29。正文保留 `okalachev/flix`（2604）、`nv-tlabs/vipe`（2242）、`MRPT/mrpt`（2182）、`ROBOTIS-GIT/turtlebot3`（2115）。另有 1 条完整条目来自嵌入式常青第 3 页：`makerspet/oomwoo`（13364，话题含 ros2 与 slam）。它不在本查询本页。按总 star，本查询本页顺序是 flix、vipe、mrpt、awesome-NeRF-and-3DGS-SLAM、turtlebot3。`page=3` 是总结果里的第 11 到第 15 条。上次第 3 页（2026-12-08）是 MRPT 2179、turtlebot3 2117、AutonomousVehicleControlBeginnersGuide 1976。`ShisatoYano/AutonomousVehicleControlBeginnersGuide` 这次不在本页，不猜它现在的总 star。flix 与 vipe 新进入本页。两处都是总 star，没有 24 小时字段。turtlebot3 今日搜索是 2115，2026-12-08 是 2117，正文用本次搜索数字。`flix` 物料表里的 MOSFET 不跨到功率器件。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 清单类排除：`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM`（总 star 2171；名称含 awesome，话题含 `slam`，描述是一份论文清单）。脚本已排除，正文不收。它的总 star 夹在 mrpt 与 turtlebot3 之间。

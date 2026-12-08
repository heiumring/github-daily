# GitHub 领域日报 · 2026-12-09

生成时间：2026-12-09 07:32（北京时间）。数据拉取开始于 2026-12-09 07:32:27（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-09（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-02 及之后有推送、总 star > 3。轮换页 `page = (当年第 343 天 mod 4) + 1 = 4`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替编程代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender；总 star 13930，没有 24 小时新增数据。它是近 30 天新项目里星数最高的命中仓库。
2. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 从 UEFI 直接把一块 RTX 3090 跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C；总 star 6737，没有 24 小时新增数据。
3. [bve/OpenOSC](https://github.com/bve/OpenOSC) 给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器；总 star 1145，没有 24 小时新增数据。它是嵌入式新项目里星数最高的仓库。

今日热度页没有命中领域关键词的仓库。

## A. 今日热度

Trending 页面解析到 21 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 21 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言有英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语。依赖列表写明 STM32CubeH7 与 LVGL 9.6.0，并写有可选的 ESP32-C3 或 ESP32-S3 配套，用来做 Wi-Fi 和蓝牙 SCPI；搜索话题没有 esp32。烧录步骤不写入正文。话题含 embedded、stm32 与 firmware。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1145
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏，正文点到的是靠敲桌子操作的 21、灯塔看守和 Runner。VirusTotal 徽章写的是 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 esp32 与 esp32-s3。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：275
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；没有网络时录音留在卡上，队列每 30 秒再试一条，三次尝试后改名为 `failedNNN`、不再占队列，音频不删。三分钟没有按键、也没有翻页，就进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 esp32 与 esp32-s3；话题里的 ai 不是本次关键词。README 里出现的模型名不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：231
- [cyyself/esp32-euicc](https://github.com/cyyself/esp32-euicc)
  - 说明：把一块 ESP32-S3 做成按 GSMA 规范工作的消费级 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上时，对方把它当成 eSIM，由配置文件管理程序下载、启用和删除配置文件，启用后的配置文件按普通 UICC 工作。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 写固件实现的是 SGP.22 v2.2.2，跑在 ESP32-S3 上，并写它带的是公开的 SGP.26 测试证书，只有测试基础设施接受，运营商的生产服务器拒绝，不要把测试密钥用到产品里。构建一节写需要 ESP-IDF v6.1。许可证是 MIT。话题为空，靠仓库名和描述里的 esp32 计入。接线、烧录和身份配置不写入正文。`created_at` 为 `2026-11-29T17:10:29Z`。
  - 领域：嵌入式 Embedded
  - 总 star：222
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机。README 写固件是 ESP-IDF 加 LVGL，安装说明让人选 ESP-IDF v5.5、目标 ESP32-S3；屏是 4.3 英寸 B 款、800×480 电容触摸。Windows 上的配套程序负责把电脑数据送过来，时钟和天气在电脑关机后仍由板子自己显示。README 的目录里还有 Codex、Antigravity、GitHub 贡献图，以及 Plex 或 Jellyfin。描述里的 Claude Code 不是 llm，不跨到 AI。话题为空，靠描述里的 ESP32 计入。烧录步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：212
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：6737。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述现为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token 和内存数字都是 README 的说法，不是本次实测。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：13930
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s，显存仍是 22,398 / 24,576 MiB。这些是 README 的说法，不是本次实测。同一页的表格还列出较小的 CPU 部分：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行不展开。话题含 llm 与 transformer，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：6737
- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，对话不必按次送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡上跑。图注写这个模型的 2-bit 文件是 39 GB；常用专家留在 12 GB 显卡上，有时用到的放在 64 GB 内存，很少用到的放在固态硬盘。速度表的列是笔记本 RTX 4070（8 GB）、RTX 3060（12 GB）和 RTX 5090（32 GB）。Qwen3.8-Flash-Next 这一行，RTX 3060 是 45.5，RTX 5090 是 179，单位是表头写的每秒 token。2026 年 12 月的更新写 PolyStrata v0.2.20-poly.10 加上 Qwen4-35B-A3B。同一张表里：8 GB NVIDIA 显存上限、8K 到 128K 是 82–94 token/s；笔记本 RTX 5060 8 GB 上 8K 到 256K 是 50.0 到 33.6 token/s；RTX 4090 D 24 GB 上 8K 到 256K 是 131–191 token/s，括注短上下文 MTP 为 207–225；Apple M5 Ultra 上 8K 到 256K 是 121 到 105 token/s，括注短上下文 MTP 为 124–148。新闻条目写了 128K 的 82–94、4090 D 上直到 256K 的 131–191，以及 M5 Ultra 在 256K 的 105。同一节还写 DFlash2 推测解码在 RTX 4090 D 上峰值 399 tok/s（`UD-IQ2_XS`），在 RTX PRO 6000 上 305 tok/s（`UD-Q4_K_XL`）。2026 年 11 月的更新仍写 Inkling 2 Mini，8 GB 笔记本显卡是 53 token/s，12 GB 的 RTX 3060 是 68 token/s，RTX 5090 是 196 token/s。这些数字是 README 的说法，不是本次实测。README 还写 PolyStrata 建在 Strata 推理引擎上；Strata 今天不在 Trending 前 21 条里。话题 `local-llm` 按词边界计入 llm。话题里的 mcp 不是本次 AI 关键词，不另计。`created_at` 为 `2026-11-10T03:50:38Z`。
  - 领域：AI
  - 总 star：6425
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：6250
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个 Claude Code 代理在 GitHub 免费运行器上的 iOS 模拟器和 Android 模拟器里同时试用手机应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个代理、20 部手机。README 页首视频说明写那一次 LocalSend 录屏用了 14 种语言、一共报了 103 个问题；正文表格把同一次 LocalSend 写成 20 部手机、14 种语言、46 个不同缺陷、69 分钟、4.62 美元。另写每次大约每个手机 0.15 到 0.55 美元。这些是 README 对那次演示和那些运行的说法，不是本次实测。话题含 llm 与 ai-agents。安装和启动命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：4091
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：734。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：一边走一边把相机序列收成可以事后再合并的三维重建，用来做长轨迹上的在线建图。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 表 2 写在线流式设置下，序列平均的 Sim(3) 对齐绝对轨迹误差是 KITTI 17.56 米、VBR 17.01 米、Oxford Spires 6.17 米，并写这张表覆盖全部 11 条 KITTI、7 条 VBR 和 10 条 Oxford Spires 全时长轨迹。许可证徽章是 CC BY-NC 4.0。arXiv 徽章是 2611.36099。这些是 README 对那份技术报告的转述，不是本次实测。话题含 slam，所以完整条目放在自动控制；话题含 computer-vision，AI 一节一行带过。话题里的 3d-vision 不等于 computer-vision。运行步骤不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：734
- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、走得很长的视觉惯性里程计补上相机标定漂移和陀螺仪内参，让离线光束法平差在野外长轨迹上不再停在公开方案那一档。搜索描述是 “SLAM Dunk: A recipe for long horizon egocentric SLAM in the wild”。README 写在 LaMAria 训练集上，把这两项放进流水线后，控制点分数从 69.1 升到 82.4；测试集上与 Aria 的 SLAM 持平，并在五类里的三类上第一个超过它，UZH-FPV 排行榜上排第二。这些是 README 的说法，不是本次实测。论文链接写成 alphaxiv 的 `2611.slam-dunk`，README 没有另给 arXiv 编号。话题为空，靠仓库名 slam 计入。运行命令不写入正文。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：170
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：让 Unitree Go2 四足机器人按已经测好的地图，在室内和室外沿规则路线停下来做巡检，而不是临时在未知环境里探索。搜索描述是 “Rule-based navigation for indoor and outdoor quadruped inspection”。README 写现场栈的徽章是 ROS 2 Humble，仿真徽章是 MuJoCo 3.10.0，路线审计徽章是 Python 3.11；地图来自 LIO-SAM。同一页写一次 1,040 秒的室内回放里，改了 IMU 轴向旋转和横滚俯仰融合权重之后，估计轨迹的垂直跨度从 5.97 米降到 0.89 米。这是 README 的说法，不是本次实测。话题含 slam。搜索话题没有 ros2，不另开节。标定步骤不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69
- [schan-lab/Mobile-SLAM](https://github.com/schan-lab/Mobile-SLAM)
  - 说明：把 Livox Mid-360 直接接到 Android 手机上，边走边做三维地图，现场不需要电脑，也不需要先装一套 ROS。搜索描述为空，靠仓库名 slam 计入。README 写手机要 Android 10 及以上的 arm64，并通过 USB 以太网收点云；没有雷达时可以用演示模式看直播、建图和保存 PCD。它也可以把数据存成 ROS 2 的 MCAP，搜索话题没有 ros2，不另开节。网络配置和传输步骤不写入正文。`created_at` 为 `2026-11-12T01:28:36Z`。
  - 领域：自动控制 Control
  - 总 star：53

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是 4，本页是各查询按总 star 排序后的第 16 到第 20 条。

### 嵌入式 Embedded

- [francescopace/espectre](https://github.com/francescopace/espectre)
  - 说明：用房间里已经有的 Wi-Fi，把一块 ESP32 变成只在本地判断有没有人走动的传感器，不装摄像头、麦克风或专用雷达。搜索描述写的是面向 ESP32 的 Wi-Fi 运动感知平台，并带 C++ SDK、ESPHome、原生和 Matter 前端。README 写它读的是信道状态信息，人一动，信号传播就变；一块板覆盖一个区域。支持 ESP32-C6、ESP32-C5、ESP32-C3、ESP32-S3、ESP32-S2 和经典 ESP32，网络是 2.4 GHz 的 Wi-Fi 4。它不识别人、不数人数，也不代替安全认证过的安防或医疗系统。一手代码是 GPLv3，符合条件的部分可以另签商业许可；ESPHome 前端只按 GPLv3。话题含 embedded。话题里的 `esp-32` 不等于 esp32，描述里的 ESP32 计入。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9950
- [platformio/platformio-core](https://github.com/platformio/platformio-core)
  - 说明：给嵌入式软件准备一套跨平台的构建和调试入口，把声明式工程、库管理、静态分析和远程单元测试放在同一套工具里，而不是为每块板子另维持一套脚本。搜索描述是 “Your Gateway to Embedded Software Development Excellence”。README 写它是跨平台 IDE 和统一调试器，也是多平台、多架构的构建系统，许可证 Apache 2.0。文件名是 `README.rst`。话题含 embedded、esp32、firmware、risc-v、rtos，话题 `zephyr-rtos` 按词边界计入 zephyr。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9660
- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader)
  - 说明：给几款基于 ESP32 的电子纸阅读器换上社区维护的固件，让同一台机器按自己的方式读 EPUB、做划线，而不被原厂功能表卡住。搜索描述是 “Open-source e-reader firmware”。README 写目前跑在 ESP32-C3 的 Xteink X4 和 X3、ESP32-S3 的 X4Pro、X4Classic、Seeed reTerminal Sticky、M5PaperMono、Metalio E-Ink 4、EEGOREAD A4 和 Boox Picco，以及 ESP32-C61 的 OnePage Reader。阅读引擎写了 EPUB 2/3、连字符、中日韩注音、脚注和 StarDict 查词。话题含 esp32 与 firmware。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9162
- [meshtastic/firmware](https://github.com/meshtastic/firmware)
  - 说明：给 Meshtastic 的节点提供正式固件，让手持设备靠 LoRa 组一张不依赖互联网和蜂窝网的网，用来传文字、位置和遥测。搜索描述写的就是这套开源、离网的网状通信。README 写固件支持 ESP32、nRF52、RP2040/RP2350 和基于 Linux 的设备。话题含 esp32 与 stm32，仓库名含 firmware。编译和烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：8708
- [BruceDevices/firmware](https://github.com/BruceDevices/firmware)
  - 说明：面向 Cardputer、M5Stack、LilyGO 等掌机的 ESP32 固件。搜索描述是 “Predatory ESP32 Firmware”。功能清单和烧录命令不写入正文。话题含 esp32-c5 与 esp32-s3，按词边界计入 esp32；仓库名含 firmware，描述里的 ESP32 也计入。
  - 领域：嵌入式 Embedded
  - 总 star：7584

### AI

- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  - 说明：伴随一本书，用 PyTorch 从零搭出一个类似 ChatGPT 的小模型，把预训练和微调的步骤写成可以跟着改的代码，用来看清大模型里面在做什么。搜索描述是 “Implement a ChatGPT-like LLM in PyTorch from scratch, step by step”。README 写这是《Build a Large Language Model (From Scratch)》的官方代码仓库，ISBN 9781633437166，并写书里的训练方法对应的是做小型可用模型，另外也有加载更大预训练权重再微调的代码。这是一本书的配套代码，不是公开课清单，正文保留。话题含 llm 与 pytorch。
  - 领域：AI
  - 总 star：109729
- [pytorch/pytorch](https://github.com/pytorch/pytorch)
  - 说明：用 Python 做张量计算和动态神经网络，把 GPU 加速和基于磁带的自动微分放在同一套库里，让研究和训练不用先手写求导。搜索描述是 “Tensors and Dynamic neural networks in Python with strong GPU acceleration”。README 把这两点写成它的两个高层能力，并写可以接着用 NumPy、SciPy 和 Cython 扩展。仓库名 pytorch 计入。话题里没有单独的 pytorch 标签。安装步骤不写入正文。
  - 领域：AI
  - 总 star：106051
- [vllm-project/vllm](https://github.com/vllm-project/vllm)
  - 说明：把大模型推理服务做成高吞吐、省显存的在线系统，让进来的请求可以连续组批，注意力的键值缓存按页管理，而不必为每条请求预留一整块显存。搜索描述是 “A high-throughput and memory-efficient inference and serving engine for LLMs”。README 副标题写 “Easy, fast, and cheap LLM serving for everyone”，并点名 PagedAttention、连续组批、分块预填充和前缀缓存。名称 `vllm` 不等于 llm，描述里的 LLMs 也不等于 llm；话题含 llm、pytorch 与 transformer，因此计入。安装步骤不写入正文。
  - 领域：AI
  - 总 star：98511
- [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)
  - 说明：让编程代理按一条完整的制作流水线出片，从选题、脚本、素材到剪辑和合成，而不是只根据一句提示生成一段镜头。搜索描述写 12 条制作流水线、100 个以上工具、700 个以上代理技能和制作知识文件。README 写 “10+ production pipelines”，同一页的流水线表列出 11 行；后文 “10+” 的列举里还出现 character-animation，没有单独成行。工具数和技能文件数与搜索描述一致，都是 100+ 和 700+。许可证徽章是 AGPLv3，要求 Python 3.10 及以上。话题含 stable-diffusion，按词边界计入 diffusion。安装步骤不写入正文。
  - 领域：AI
  - 总 star：86397
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见上方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：734。这条来自自动控制新项目检索，不在 AI 常青本页。
- [symforce-org/symforce](https://github.com/symforce-org/symforce) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：1660。这条来自自动控制常青本页。
- [pypose/pypose](https://github.com/pypose/pypose) — 见下方「自动控制」完整条目。话题含 pytorch，此处不展开。领域：AI。总 star：1628。这条来自自动控制常青本页。

### 功率器件 Power Devices

本页剔除后没有以该领域为最贴近的完整条目。

### 电力电子电源 Power Supply

- [springfall2008/batpred](https://github.com/springfall2008/batpred)
  - 说明：在 Home Assistant 里预测家里电池什么时候该充、什么时候该放，并按预测去驱动逆变器，而不是只看当前电价手动切换。搜索描述写它支持多种逆变器。README 点名的品牌有 GivEnergy、Solis、Huawei、SolarEdge、SigEnergy、FoxESS、Sofar 和 Tesla Powerwall。许可证正文写个人使用免费。话题含 `solax-inverter`，按词边界计入 inverter；话题 `solis-pv-inverters` 是复数，不另计。描述里的 inverter 也计入。配置步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：391
- [patman15/BMS_BLE-HA](https://github.com/patman15/BMS_BLE-HA)
  - 说明：在 Home Assistant 里通过蓝牙低能耗读取电池管理系统，看整包状态，也看单节电压，用来判断电池是不是还均衡。搜索描述写的就是在 Home Assistant 里监视这类 BLE 电池管理系统。README 写装好之后不用再填配置，可以用 ESPHome 的蓝牙代理把覆盖范围拉远，并写能读单节电压。支持列表里有 JK BMS / Jikong，并写硬件版本要大于等于 6。话题含 `jikong-bms`，按词边界计入 bms。搜索话题没有 esp32，不跨到嵌入式。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：385

### 自动控制 Control

- [google-deepmind/mujoco_mpc](https://github.com/google-deepmind/mujoco_mpc)
  - 说明：在 MuJoCo 里做实时预测控制，让人可以交互着编写并求解机器人任务，而不是只回放一段已经算好的轨迹。搜索描述是 “Real-time behaviour synthesis with MuJoCo, using Predictive Control”。README 写它由 Google DeepMind 开发，基于打靶的规划器里，要导数的方法包括 iLQG 和梯度下降，不要导数的方法包括 Predictive Sampling。话题含 mpc 与 motor-control。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1785
- [symforce-org/symforce](https://github.com/symforce-org/symforce)
  - 说明：用符号计算给机器人自动生成优化代码，把 SLAM、光束法平差、标定和稀疏非线性预测控制里的雅可比交给生成器，而不是手写导数。搜索描述是 “Fast symbolic computation, code generation, and nonlinear optimization for robotics”。README 写它由三块组成：符号工具箱、代码生成器和基于因子图的优化库，并写生产环境里用它加速自主机器人上的 SLAM 和稀疏非线性 MPC。徽章写 Python 3.10、3.11、3.12 和 C++17。话题含 slam，所以完整条目放在自动控制；话题含 computer-vision，AI 一节一行带过。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1660
- [pypose/pypose](https://github.com/pypose/pypose)
  - 说明：在 PyTorch 上把深度感知和基于物理的优化接在一起，让机器人学习能用李群、卡尔曼滤波和调节器，而不必为每一种几何自己再包一层。搜索描述是 “A library for differentiable robotics on manifolds.”。README 写滤波器包括 EKF、UKF 和粒子滤波，并写了 LQR 和 IMU 预积分。话题含 slam 与 kalman-filter，所以完整条目放在自动控制；话题含 pytorch，AI 一节一行带过。话题里单独的 control 不等于 control-systems。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1628

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、lingbot-map-v2（自动控制完整，AI 一行）、symforce（自动控制完整，AI 一行）、pypose（自动控制完整，AI 一行）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。除 `platformio/platformio-core` 的文件名是 `README.rst` 外，文件名都是 `README.md`：`bve/OpenOSC`、`melihkoray/phosphor`、`sunsky007007-tech/sky-memo`、`cyyself/esp32-euicc`、`zacharyinserra/deskhub`、`francescopace/espectre`、`crosspoint-reader/crosspoint-reader`、`meshtastic/firmware`、`BruceDevices/firmware`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`simplexai-labs/linger`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`rasbt/LLMs-from-scratch`、`pytorch/pytorch`、`vllm-project/vllm`、`OpenMontageInc/OpenMontage`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`walmfml88886666/go2-rule-based-inspection-navigation`、`schan-lab/Mobile-SLAM`、`google-deepmind/mujoco_mpc`、`symforce-org/symforce`、`pypose/pypose`、`springfall2008/batpred`、`patman15/BMS_BLE-HA`、`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`、`sadhub10/SIC-2026-Aulas-Pa-C-y-Pa-D`、`changh95/visual-slam-roadmap`、`darkfibr/artex-forensics`、`LumiMod/Luminol`。`esp32-euicc` 的接线、烧录和身份配置未写入正文。`BruceDevices/firmware` 的功能清单和烧录命令未写入正文。`artex-forensics` 的漏洞细节未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`OpenOSC`、`phosphor`、`deskhub`、`sky-memo`、`espectre`、`platformio`、`crosspoint-reader`、`meshtastic`、`sculta`、`opengame`、`mobile-agent-testers`、`lingbot-map-v2`、`slam-dunk`、`go2`、`Mobile-SLAM`、`mujoco_mpc`、`symforce`、`pypose`、`batpred`、`BMS_BLE-HA`、`pytorch`、`vllm`、`OpenMontage` 的烧录、安装、装配或运行步骤未写入正文。`Luminol` 的刷写和解锁步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 21 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 21 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 21 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`helm/helm` 30715→30716，`RinDig/icm-architect` 9994→9996，`prettier/prettier` 52649→52650，`fluxcd/flux2` 8681→8682，`thesysdev/openui` 21502→21504，`nodejs/node` 123737→123738，`magnitudedev/magnitude` 13014→13016，`BitterSecurity/Decepticon` 9181→9182，`goharbor/harbor` 30016→30017，`jesdga95/basalt` 4575→4576，`grafana/loki` 29509→29510，`jackwener/OpenCLI` 32748→32749。`ChromeDevTools/chrome-devtools-mcp`（62211，400）、`ruvnet/ruflo`（83381，222）、`rohitg00/ai-engineering-from-scratch`（82363，219）、`elastic/elasticsearch`（79082，71）、`unslothai/unsloth`（82522，464）、`rancher/rancher`（26199，58）、`zeux/meshoptimizer`（9300，54）、`prometheus/prometheus`（68391，42）、`andrewyng/openworker`（22158，241）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 21 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`RinDig/icm-architect`（9994，1704；“Agent skill” 不等于 `ai-agents`，没有 `llm`）、`magnitudedev/magnitude`（13014，1416；推理引擎把模型摊到显卡、内存和固态硬盘上，描述没有 `llm`）、`thesysdev/openui`（21502，1182；“Generative UI” 不是 diffusion，也没有 `llm`）、`BitterSecurity/Decepticon`（9181，713；页面描述是红队方向的自主代理，没有 `llm`，也没有领域关键词）、`jesdga95/basalt`（4575，616；面向 NVIDIA Blackwell 的本地推理，没有 `llm`）、`jackwener/OpenCLI`（32748，576；“AI agents” 是空格写法，不等于 `ai-agents`；名称和描述里的 MCP 是裸 mcp）、`unslothai/unsloth`（82522，464；“LLMs” 不等于 `llm`，“diffusion models” 里的 diffusion 不在强特征描述词里，页面又没有 topics）、`ChromeDevTools/chrome-devtools-mcp`（62211，400；“coding agents”，名称里的 mcp 是裸 mcp）、`andrewyng/openworker`（22158，241；页面描述为空，名称没有领域词）、`ruvnet/ruflo`（83381，222；“conversational AI” 是弱词，描述里的 RAG 不是本次关键词，没有 `llm`）、`rohitg00/ai-engineering-from-scratch`（82363，219；“AI Engineering” 里的 AI 是弱词，没有 `llm`）、`nodejs/node`（123737，79）、`elastic/elasticsearch`（79082，71）、`helm/helm`（30715，60）、`fluxcd/flux2`（8681，58）、`rancher/rancher`（26199，58）、`zeux/meshoptimizer`（9300，54）、`prometheus/prometheus`（68391，42）、`grafana/loki`（29509，28）、`goharbor/harbor`（30016，22）、`prettier/prettier`（52649，17）。`flux2` 与 `rancher` 的 stars today 都是 58，按页面原有顺序把 `flux2` 写在前面。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-09 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-09 stars:>2`。HTTP 200。`total_count=460`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（1145）、`melihkoray/phosphor`（275）、`sunsky007007-tech/sky-memo`（231）、`cyyself/esp32-euicc`（222）、`zacharyinserra/deskhub`（212）。窗口起点从 2026-11-08 移到 2026-11-09。这 5 个仓库的 `created_at` 都落在新窗口内。昨日搜索总 star 是 OpenOSC 1112、phosphor 271、sky-memo 218、esp32-euicc 212、deskhub 208。今日是 1145、275、231、222、212。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`phosphor` 与 `sky-memo` 的话题 `esp32-s3` 按词边界计入 esp32。`deskhub` 与 `esp32-euicc` 话题为空，靠名称或描述里的 ESP32。`OpenOSC` 的 README 仍写英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语，配套仍写 ESP32-C3 或 ESP32-S3，搜索话题没有 esp32。`sky-memo` 的话题 `ai` 不是关键词，README 点名的模型不在搜索描述和话题里，不跨到 AI。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（6737，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-09 stars:>2`。HTTP 200。`total_count=2817`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（13930）、`alesha-pro/llm.asm`（6737）、`simplexai-labs/linger`（6425）、`nexu-io/opengame`（6250）、`pierridotite/mobile-agent-testers`（4091）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 sculta 12674、llm.asm 6572、linger 6343、opengame 6038、mobile-agent-testers 3976。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`sculta` 的搜索描述仍写 1.2 MB，措辞改成了 “independent alternative to headless Blender”；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的搜索描述仍写 Tiny C 与热重载；README 表格里 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6。00 行的体积列这次没有写出字节数。04 到 06 行不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。`linger` 的 M5 Ultra 表行仍是 8K 到 256K 的 121 到 105；RTX 5060 仍是 50.0 到 33.6；3060 的 45.5 与 5090 的 179 仍是 Qwen3.8-Flash-Next 那一行。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（734，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-09 stars:>2`。HTTP 200。`total_count=9`，返回 5，规则保留 2，未命中 3。剩余配额 25。`total_count=9`，接口只给了前 5 条，第 6 到第 9 条未猜测。规则留下的两条经人工剔除后，正文无新项目。未命中按脚本丢弃列表是 `glacierbasil1835/fake-sick-script-portable`（42）、`SicTerm/sicterm`（4）、`EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP`（4）。`fake-sick` 是 42 星，按总 star 排在这 5 条的最前。`slashsci-library`、`SIC-Ecommerce-MVK`、`sicterm` 与 `SICIP` 同为 4 星。脚本把命中和未命中分成两份列表，没有保存这四条在接口里的先后，本次不补查、不猜测。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；搜索描述为空，名称 `SIC-Ecommerce` 按词边界命中 `sic`，`created_at` 为 `2026-12-03T06:07:33Z`）。README 标题是电商销售分析和推荐仪表板，写大约 23 万条订单行、550 个产品和 22 个类目，不是碳化硅器件。正文不收。
  - 名称词边界未命中：`fake-sick-script-portable`（42；名称 `fake-sick` 不等于 `sic`，与碳化硅无关）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）、`DOKKHO-E_Commerce-Porject-SICIP`（4；名称 `SICIP` 不等于 `sic`，搜索描述为空）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-09 stars:>2`。HTTP 200。`total_count=95`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 23。规则留下的 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（271）、`gibletto/mvc2-naomi-dc`（116）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（110）、`Statecraft-Labs/isometric-cities`（93）、`darkfibr/artex-forensics`（81）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-08 移到 2026-11-09。昨日在前 5、创建于 2026-11-08 的 `saltyfireball/bad-llc` 落在新窗口外，不猜它现在的总 star。`Luminol` 新进入前 5。昨日搜索总 star 是 mvc2 115、lumix 102、isometric-cities 93、artex 81。今日是 116、110、93、81。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`darkfibr/artex-forensics`（总 star 81）。搜索描述末尾是 “Blackfish Security LLC”，README 标题是 “ARTEX Forensics — Blackfish Security LLC”，不是谐振变换器。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不因 README 里出现的字样跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（271）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。刷写和解锁步骤不写入正文。`gibletto/mvc2-naomi-dc`（116）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（93；描述里的 DC 是城市示例，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（110；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证和刷写步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-09 stars:>2`。HTTP 200。`total_count=114`，返回 5，规则保留 4，未命中 1。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（734）、`jacobvm04/slam-dunk`（170）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）、`schan-lab/Mobile-SLAM`（53）。`lingbot-map-v2` 昨日搜索是 720，本次是 734。`slam-dunk` 昨日搜索是 170，本次仍是 170。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。`Mobile-SLAM` 昨日搜索是 53，本次仍是 53。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（734）、`slam-dunk`（170）、`melodee-sample`（103）、`go2-rule-based-inspection-navigation`（69）、`Mobile-SLAM`（53）。窗口起点从 2026-11-08 移到 2026-11-09，这四条的 `created_at` 都仍在新窗口内。
  - 名称和 topics 未命中：`keremimo/melodee-sample`（总 star 103；搜索描述写 “Melodee groovebox for the Akai MPC Sample”，描述里的 Akai MPC 不是强特征词，名称和话题也没有 `mpc`）。正文不收。昨日搜索是 102。

### C. 领域常青（`pushed:>=2026-12-02 stars:>3`，`sort=stars`，`per_page=5`，`page=4`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-02 stars:>3`。HTTP 200。`total_count=1423`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=4`、`per_page=5`，本页是总结果里按总 star 排序后的第 16 到第 20 条。本查询正文：`francescopace/espectre`（9950）、`platformio/platformio-core`（9660）、`crosspoint-reader/crosspoint-reader`（9162）、`meshtastic/firmware`（8708）、`BruceDevices/firmware`（7584）。`platformio-core` 的文件名是 `README.rst`。`espectre` 的话题 `esp-32` 不等于 esp32，描述里的 ESP32 计入。`BruceDevices/firmware` 的话题 `esp32-c5`、`esp32-s3` 按词边界计入 esp32。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-02 stars:>3`。HTTP 200。`total_count=10154`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `rasbt/LLMs-from-scratch`（109729）、`pytorch/pytorch`（106051）、`vllm-project/vllm`（98511）、`OpenMontageInc/OpenMontage`（86397）。按总 star，本页顺序是 LLMs-from-scratch、pytorch、vllm、career-ops、OpenMontage。`page=4` 是总结果里的第 16 到第 20 条。`LLMs-from-scratch` 靠话题 `llm` 与 `pytorch`，描述里的 LLM 也计入。`pytorch` 靠仓库名。`vllm` 的名称不等于 `llm`，描述里的 LLMs 也不等于 `llm`，靠话题 `llm`。`OpenMontage` 靠话题 `stable-diffusion`。另有 3 条一行来自自动控制：`Robbyant/lingbot-map-v2`（734，话题含 computer-vision，来自新项目检索）、`symforce-org/symforce`（1660，话题含 computer-vision）、`pypose/pypose`（1628，话题含 pytorch）。后两条在本查询的常青页上，lingbot-map-v2 不在。
  - 未命中：`career-ops-hq/career-ops`（总 star 87416；描述是 “Open-source AI job search agent”，空格写法 “AI job search agent” 不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 vllm 和 OpenMontage 之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-02 stars:>3`。HTTP 200。`total_count=35`，返回 5，规则保留 1，排除清单 1，未命中 3。剩余配额 24。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条，不是失败。按总 star，本页顺序是 `SickGear/SickGear.Docker`（13）、`linuxserver/docker-sickgear`（12）、`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（11）、`ufoptg/MuSicX`（8）、`sadhub10/SIC-2026-Aulas-Pa-C-y-Pa-D`（7）。星数各不相同，顺序由总 star 决定。规则留下的课堂笔记本经人工剔除后，本页没有完整条目。
  - 人工剔除：`sadhub10/SIC-2026-Aulas-Pa-C-y-Pa-D`（总 star 7；搜索描述为空，名称含 `SIC`）。README 标题是 Samsung Innovation Campus 2026 的课堂材料，并仍有一处写 SIC 2025。这是课堂笔记本，不是碳化硅器件。正文不收。
  - 清单类排除：`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（总 star 11；名称含 awesome，搜索描述为空）。脚本已按 awesome 排除，正文不收。
  - 名称词边界未命中：`SickGear.Docker`（13；名称 `SickGear` 不等于 `sic`）、`docker-sickgear`（12；名称 `sickgear` 不等于 `sic`，搜索描述为空）、`MuSicX`（8；名称 `MuSic` 不等于 `sic`，搜索描述是 YouTube Music 客户端）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-02 stars:>3`。HTTP 200。`total_count=412`，返回 5，规则保留 2，未命中 3。剩余配额 22。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条。本查询完整条目是 `springfall2008/batpred`（391）和 `patman15/BMS_BLE-HA`（385）。按总 star，本查询本页顺序是 `dcm4che/dcm4chee-arc-light`（509）、`3dcitydb/3dcitydb`（492）、`DCS-Skunkworks/dcs-bios`（444）、`springfall2008/batpred`（391）、`patman15/BMS_BLE-HA`（385）。
  - 名称、话题和搜索描述未命中电力电子：`dcm4chee-arc-light`（509；名称里的 dcm 不等于 `dc-dc`，描述是 DICOM 归档）。`3dcitydb`（492；名称不等于 `dc-dc`）。`dcs-bios`（444；名称 `dcs` 不等于 `dc-dc`，描述是 DCS 的数据导出工具）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-02 stars:>3`。HTTP 200。`total_count=275`，返回 5，规则保留 4，排除清单 0，未命中 1。剩余配额 29。正文保留 `google-deepmind/mujoco_mpc`（1785）、`symforce-org/symforce`（1660）、`pypose/pypose`（1628）。按总 star，本查询本页顺序是 cuVSLAM、visual-slam-roadmap、mujoco_mpc、symforce、pypose。`page=4` 是总结果里的第 16 到第 20 条。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`changh95/visual-slam-roadmap`（总 star 1840；话题含 awesome 与 awesome-list，也含 slam 与 computer-vision）。README 标题是 “Visual-SLAM Developer Roadmap - 2026”，写的是从入门到能做视觉 SLAM 的学习路线，不是可运行的建图程序。脚本只检查仓库名里的 awesome，这次没有排除，人工按 awesome 合集和学习路线剔除。剔除后不在 AI 留一行。
  - 名称未命中：`nvidia-isaac/cuVSLAM`（总 star 1944；名称 `cuVSLAM` 按词边界不等于 `slam`。描述里的 “SLAM” 不在强特征描述词里）。正文不收。

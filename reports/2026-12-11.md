# GitHub 领域日报 · 2026-12-11

生成时间：2026-12-11 07:33（北京时间）。数据拉取开始于 2026-12-11 07:33:05（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-11（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-04 及之后有推送、总 star > 3。轮换页 `page = (当年第 345 天 mod 4) + 1 = 2`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替编程代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender；总 star 17425，没有 24 小时新增数据。它是近 30 天新项目里星数最高的命中仓库。
2. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 从 UEFI 直接把一块 RTX 3090 跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C；总 star 6990，没有 24 小时新增数据。
3. [bve/OpenOSC](https://github.com/bve/OpenOSC) 给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器；总 star 1211，没有 24 小时新增数据。它是嵌入式新项目里星数最高的仓库。README 的组件清单这次写了 STM32CubeH7 和 LVGL 9.6.0。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [hindsightai/hindsight](https://github.com/hindsightai/hindsight)，stars today 2236，描述是 “Agent Memory That Learns”，没有 `llm`。[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) 新进入 AI 新项目前 5。昨日在这 5 条里的 [simplexai-labs/linger](https://github.com/simplexai-labs/linger) 创建于 2026-11-10，落在本次创建窗口之外，不猜它现在的总 star。

## A. 今日热度

Trending 页面解析到 12 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 12 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言有英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语。构建要求写的是 PlatformIO，并写 ST 平台和 ARM 工具链钉在 `platformio.ini` 里、会自动装上。组件清单这次写了 STM32CubeH7（CMSIS、HAL 和 USB Device 库）和 LVGL 9.6.0。话题含 `lvgl`、`stm32`、`stm32h7`、`embedded` 与 `firmware`。可选的 ESP32-C3 或 ESP32-S3 配套仍写在功能列表里，用来给 ZT703S 做 Wi-Fi 和蓝牙 SCPI，并写它按 ESP-IDF 构建；搜索话题没有 `esp32`。烧录步骤不写入正文。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1211
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏，正文点到的是靠敲桌子操作的 21、灯塔看守和 Runner。VirusTotal 徽章写的是 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 `esp32` 与 `esp32-s3`。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：283
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；没有网络时录音留在卡上，队列每 30 秒再试一条，三次尝试后改名为 `failedNNN`、不再占队列，音频不删。三分钟没有按键、也没有翻页，就进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 `esp32` 与 `esp32-s3`；话题里的 `ai` 不是本次关键词。README 里出现的模型名不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：251
- [cyyself/esp32-euicc](https://github.com/cyyself/esp32-euicc)
  - 说明：把一块 ESP32-S3 或 ESP32-C6 做成按 GSMA 规范工作的测试用 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上时，对方把它当成 eSIM，由配置文件管理程序下载、启用和删除配置文件。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 写固件实现的是 SGP.22 v2.2.2，跑在 ESP32-S3 或 ESP32-C6 上，并写它带的是公开的 SGP.26 测试证书，只有测试基础设施接受，运营商的生产服务器拒绝，不要把测试密钥用到产品里。构建一节写需要 ESP-IDF v6.1。许可证是 MIT。话题为空，靠仓库名和描述里的 esp32 计入。接线、烧录和身份配置不写入正文。`created_at` 为 `2026-11-29T17:10:29Z`。
  - 领域：嵌入式 Embedded
  - 总 star：228
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机，并写数据由一台 Windows 配套程序送过来。README 写固件是 ESP-IDF 加 LVGL，安装说明让人选 ESP-IDF v5.5、目标 ESP32-S3；屏是 4.3 英寸 B 款、800×480 电容触摸。时钟和天气在电脑关机后仍由板子自己显示。README 的目录里还有 Codex、Antigravity、GitHub 贡献图，以及 Plex 或 Jellyfin；三维打印机那一页要在加了打印机之后才自己打开。描述里的 Claude Code 不是 `llm`，不跨到 AI。搜索接口的语言字段是 Python。话题为空，靠描述里的 ESP32 计入。烧录步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：213
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：6990。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述仍为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token 和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：17425
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s，显存仍是 22,398 / 24,576 MiB。这些是 README 的说法，不是本次实测。同一页的表格还列出较小的 CPU 部分：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行不展开。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：6990
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：6604
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个 Claude Code 代理在 GitHub 免费运行器上的 iOS 模拟器和 Android 模拟器里同时试用手机应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个代理、20 部手机。README 页首视频说明写那一次 LocalSend 录屏用了 14 种语言、一共报了 103 个问题；正文表格把同一次 LocalSend 写成 20 部手机、14 种语言、46 个不同缺陷、69 分钟、4.62 美元。另写每次大约每个手机 0.15 到 0.55 美元。这些是 README 对那次演示和那些运行的说法，不是本次实测。话题含 `llm` 与 `ai-agents`。安装和启动命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：4301
- [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)
  - 说明：把屏幕录像收成一份代理能读的文字记录，报 bug 或讲一遍操作时，不必只靠口头描述。搜索描述是 “Open-source, AI-native screen recorder”，并写 Claude Code、Codex 和 Cursor 会拿到转写、关键时刻和截图。README 写本机转写在 macOS 上用 Apple 语音，在其它系统上用 Parakeet 或 Whisper，YouTube 和 Loom 则用它们自己的字幕；成品是 AREC 1.4，一份带转写、时刻和截图的 Markdown。许可证是 Apache-2.0。桌面程序是 Tauri 2，构建要求写 Rust 1.88 或更新、Node.js 20.19 或更新。话题含 `ai-agents`。话题里的 `mcp-server` 不是本次 AI 关键词，不另计。安装命令不写入正文。`created_at` 为 `2026-11-22T16:08:49Z`。
  - 领域：AI
  - 总 star：2303
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：755。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：把流式三维重建做成可以边走边更新的模型，用来在长轨迹上维持一张几何一致的地图，而不是每来一帧就从头重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 表 2 仍写序列平均、Sim(3) 对齐后的绝对轨迹误差：KITTI 17.56 米、VBR 17.01 米、Oxford Spires 6.17 米，并写这是在线流式设定。这些是 README 引用技术报告的数字，不是本次实测。许可证是 CC BY-NC 4.0，arXiv 编号 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。话题里的 `3d-vision` 不等于 `computer-vision`。安装和数据准备步骤不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：755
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

轮换页是第 2 页，本页是各查询按总 star 排序后的第 6 到第 10 条。

### 嵌入式 Embedded

- [wled/WLED](https://github.com/wled/WLED)
  - 说明：用 ESP32 经 Wi-Fi 控制可寻址的彩色灯带、二维灯阵和 HUB75 面板。搜索描述写控制 WS2812B 等数字 RGB 灯。README 写有 200 多种内置效果。文件名是 `readme.md`，全文没有 ESP8266，话题仍含 `esp8266`。话题含 `esp32`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：19207
- [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo)
  - 说明：把 Go 程序编译到单片机、WebAssembly 和体积更小的命令行工具上。搜索描述写基于 LLVM。话题含 `esp32` 与 `stm32`。示例代码不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：18215
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)
  - 说明：让 Arduino 的写法和库能用在乐鑫 ESP32 系列芯片上。搜索描述是 “Arduino core for the ESP32 family of SoCs”。README 的芯片表把 ESP32、ESP32-C3、ESP32-C5、ESP32-C6、ESP32-H2、ESP32-P4、ESP32-S2、ESP32-S3、ESP32-S31 标成稳定支持；ESP32-C2 和 ESP32-C61 也支持，但要换成另一种构建方式。构建步骤不写入正文。话题含 `esp32`。
  - 领域：嵌入式 Embedded
  - 总 star：17969
- [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)
  - 说明：给 RepRap 一类的 3D 打印机提供固件，同一套代码兼顾 8 位和 32 位控制板。搜索描述写很多商品打印机出厂就带 Marlin。README 写 2.1 支持 32 位 ARM 和 8 位 AVR，最多 9 个联动轴、8 个挤出机，并写明当前这个分支是 2.1.x 的补丁分支，标题下写 “Not for production use. Use with caution!”。话题含 `esp32` 与 `firmware`。配置步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17708
- [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr)
  - 说明：面向资源受限设备的实时操作系统，从简单传感器做到物联网网关。搜索描述写它是可扩展、面向安全的 RTOS。README 写内核覆盖 ARM Cortex-A、Cortex-R、Cortex-M，以及 Intel x86、ARC、Xtensa、RISC-V、SPARC 和 MIPS。文件名是 `README.rst`。话题含 `embedded`、`rtos`、`zephyr` 与 `mcu`。构建步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17312
- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：732。这条来自电力电子常青检索，不在嵌入式本查询前 5。

### AI

- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
  - 说明：给编程代理一套做公司网站的技能，用同一套版式、真实照片和浏览器检查，避免交上一页看不出行业的通用落地页。搜索描述写的是艺术方向、参考图和浏览器检查。README 写版本是 tasteskill 2.5.1，并在页首放了 TasteCode：把这项技能做成带设计代理的桌面程序。检查步骤写桌面宽度 1440，并在 1440、1024、768、390 上渲染；检查器表还多了 820。这些宽度是 README 的说法。话题含 `ai-agents`。
  - 领域：AI
  - 总 star：127982
- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行。搜索描述是 “AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI”。README 写它默认不带子代理和计划模式，要这些能力就自己加或装包；并写需要 Node.js 22.19 或更新。话题为空，靠描述里的 LLM 计入。安装命令不写入正文。
  - 领域：AI
  - 总 star：126612
- [browser-use/browser-use](https://github.com/browser-use/browser-use)
  - 说明：让代理在真实浏览器里完成一项任务，由模型写 Python 去操作页面，而不必为每个网站另写一套点击脚本。搜索描述写 Stealth Bench V2 上 90.5%、7 家里排第 1。README 写 2026-12-08 的同一基准是 97.6%，并另写 BrowserArena 91%、ComputeSDK 97%。这些是仓库自己的说法，不是本次实测。安装说明把版本钉成 `browser-use==1.0.12`，并写需要 Python 3.11 或更新。话题含 `llm` 与 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。绕过检测的做法不写入正文。
  - 领域：AI
  - 总 star：123201

### 功率器件 Power Devices

- [wagiminator/ATmega-Transistor-Tester](https://github.com/wagiminator/ATmega-Transistor-Tester)
  - 说明：做一个能放进口袋的元件测试仪，插上零件、按一次按键，就辨认它是什么并读出参数。搜索描述写它是 mikrocontroller.net 上那款元件测试仪的小版本。README 写硬件是 ATmega328P、8 MHz 晶振和 128×64 的 SSD1306 屏，固件用 C 重写过。辨认清单里有 N 沟道和 P 沟道 MOSFET，也有 IGBT；搜索描述和话题没有 `igbt`，不另开一节。话题含 `mosfet`，所以放在功率器件。烧录步骤不写入正文。
  - 领域：功率器件 Power Devices
  - 总 star：178

### 电力电子电源 Power Supply

- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)
  - 说明：把阳光电源的逆变器接到 Home Assistant，读运行数据，也能对能量管理做设置，而不必等厂家做一个完整集成。搜索描述列出 SH*RT（SH10RT）、SHx.RS（SH3.RS）、SH*K（SH4K6）和 SxT（S20T）。README 写 2026-11-07 起，用来替换这份 YAML 的正式集成放在 `proper-ha-integration` 分支，目标是 2026 年 12 月；在那之前这份 YAML 继续维护，实体 ID 会保留。同一页写主要在一台经网线连接的 SH10RT 上测试。话题含 `inverter`，所以完整条目放在电力电子；话题含 `modbus`，嵌入式一节一行带过。配置步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：732

### 自动控制 Control

- [MichaelGrupp/evo](https://github.com/MichaelGrupp/evo)
  - 说明：用一套 Python 工具比较里程计和 SLAM 算出来的轨迹，看谁更接近真值。搜索描述写的就是轨迹评估。README 写支持 TUM、KITTI、EuRoC，以及 ROS 和 ROS 2 的 bag，并写当前版本需要 Python 3.11 及以上。话题含 `ros2` 与 `slam`。示例命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：4385
- [introlab/rtabmap](https://github.com/introlab/rtabmap)
  - 说明：做同时定位与建图的库，也可以当成独立程序跑。搜索描述是 “RTAB-Map library and standalone application”。README 写 ROS 的用法在另一个仓库 rtabmap_ros：ROS 2 的文档和演示在 `ros2` 分支，ROS 1（Noetic）在 `master` 分支。发行表里列了 Humble、Iron（EOL）、Jazzy、Kilted、Lyrical 和 Rolling。话题含 `ros2` 与 `slam`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：4153
- [SteveMacenski/slam_toolbox](https://github.com/SteveMacenski/slam_toolbox)
  - 说明：在可能很大、而且会变化的环境里持续建图和定位，并把位姿图存下来，下一次接着用。搜索描述写的是 lifelong mapping，对象是 ROS。README 写它是目前受支持的 ROS 2 SLAM 库，并指向 Nav2 的教程；文中提到的使用场景有零售、仓库、图书馆和科研。话题为空，靠仓库名 slam 计入。配置步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2811

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、lingbot-map-v2（自动控制完整，AI 一行）、Sungrow（电力电子完整，嵌入式一行）。lingbot-map-v2 不在 AI 常青页上再写一行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。除 `wled/WLED` 的文件名是 `readme.md`、`zephyrproject-rtos/zephyr` 的文件名是 `README.rst` 外，文件名都是 `README.md`：`bve/OpenOSC`、`melihkoray/phosphor`、`sunsky007007-tech/sky-memo`、`cyyself/esp32-euicc`、`zacharyinserra/deskhub`、`alesha-pro/llm.asm`、`wrong-nebula/sculta`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`clipy-recorder/clipy`、`tinygo-org/tinygo`、`espressif/arduino-esp32`、`MarlinFirmware/Marlin`、`Leonxlnx/taste-skill`、`earendil-works/pi`、`browser-use/browser-use`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`walmfml88886666/go2-rule-based-inspection-navigation`、`schan-lab/Mobile-SLAM`、`MichaelGrupp/evo`、`introlab/rtabmap`、`SteveMacenski/slam_toolbox`、`wagiminator/ATmega-Transistor-Tester`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`。`esp32-euicc` 的接线、烧录和身份配置未写入正文。`artex-forensics` 未读取 README，漏洞细节未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`browser-use` 绕过检测的做法未写入正文。`OpenOSC`、`phosphor`、`deskhub`、`sky-memo`、`WLED`、`tinygo`、`arduino-esp32`、`Marlin`、`zephyr`、`sculta`、`opengame`、`mobile-agent-testers`、`clipy`、`lingbot-map-v2`、`slam-dunk`、`go2`、`Mobile-SLAM`、`taste-skill`、`pi`、`evo`、`rtabmap`、`slam_toolbox`、`ATmega-Transistor-Tester`、`Sungrow` 的烧录、安装、装配或运行步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 12 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 12 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 12 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`langbot-app/LangBot` 21696→21700，`magnitudedev/magnitude` 16399→16403，`forcedotcom/sf-skills` 1333→1334，`NousResearch/hermes-agent` 270199→270200，`hindsightai/hindsight` 69626→69628，`XiaomingX/ai-money-maker-handbook` 10939→10941，`zed-industries/gpui` 4483→4484，`MiniMax-AI/minimax-code` 2971→2972，`PurpleDoubleD/locally-uncensored` 7322→7326。`mksglu/context-mode`（35838，438）、`koala73/worldmonitor`（92251，357）、`elastic/elasticsearch`（79420，233）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 12 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`hindsightai/hindsight`（69626，2236；“Agent Memory That Learns” 没有 `llm`）、`magnitudedev/magnitude`（16399，1750；推理引擎把模型摊到显卡、内存和固态硬盘上，描述没有 `llm`）、`XiaomingX/ai-money-maker-handbook`（10939，1193；副业项目合集，裸 ai 不计，没有 `llm`；名称不含 awesome，脚本没有把它标成清单）、`PurpleDoubleD/locally-uncensored`（7322，1094；本地聊天和图像视频工作室，没有 `llm`）、`zed-industries/gpui`（4483，918；Rust 的界面框架）、`langbot-app/LangBot`（21696，845；“AI agents” 是空格写法，不等于 `ai-agents`；描述里的 ChatGPT、DeepSeek、Claude 不是 `llm`）、`mksglu/context-mode`（35838，438；“coding agent” 不等于 `ai-agents`，描述末尾的 Zero telemetry 不是 zephyr）、`NousResearch/hermes-agent`（270199，376；描述是 “The agent that grows with you”，没有 `llm`）、`koala73/worldmonitor`（92251，357；实时地缘看板，描述里的 MCP 是裸 mcp，不是本次关键词）、`elastic/elasticsearch`（79420，233）、`MiniMax-AI/minimax-code`（2971，200；名称和描述都没有 `llm`）、`forcedotcom/sf-skills`（1333，4；“curated collection of agent skills”，“agent skills” 不等于 `ai-agents`，没有 `llm`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-11 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-11 stars:>2`。HTTP 200。`total_count=454`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（1211）、`melihkoray/phosphor`（283）、`sunsky007007-tech/sky-memo`（251）、`cyyself/esp32-euicc`（228）、`zacharyinserra/deskhub`（213）。窗口起点从 2026-11-10 移到 2026-11-11。这 5 个仓库的 `created_at` 都落在新窗口内。昨日搜索总 star 是 OpenOSC 1179、phosphor 279、sky-memo 245、esp32-euicc 226、deskhub 213。今日是 1211、283、251、228、213。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`phosphor` 与 `sky-memo` 的话题 `esp32-s3` 按词边界计入 esp32。`deskhub` 与 `esp32-euicc` 话题为空，靠名称或描述里的 ESP32。`OpenOSC` 的 README 组件清单这次写了 STM32CubeH7 与 LVGL 9.6.0；昨日报告写当时 README 没有这两处。配套仍写 ESP32-C3 或 ESP32-S3，搜索话题没有 esp32。`esp32-euicc` 的 README 这次写 ESP32-S3 或 ESP32-C6，昨日报告只记了 ESP32-S3。`sky-memo` 的话题 `ai` 不是关键词，README 点名的模型不在搜索描述和话题里，不跨到 AI。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（6990，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-11 stars:>2`。HTTP 200。`total_count=2887`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（17425）、`alesha-pro/llm.asm`（6990）、`nexu-io/opengame`（6604）、`pierridotite/mobile-agent-testers`（4301）、`clipy-recorder/clipy`（2303）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。窗口起点从 2026-11-10 移到 2026-11-11。`simplexai-labs/linger` 的 `created_at` 为 `2026-11-10T03:50:38Z`，落在新窗口外，昨日搜索总 star 是 6473，本次不猜它现在的总 star。`clipy` 新进入前 5，总 star 2303。昨日搜索总 star 是 sculta 15851、llm.asm 6862、linger 6473、opengame 6466、mobile-agent-testers 4201。今日是 sculta 17425、llm.asm 6990、opengame 6604、mobile-agent-testers 4301、clipy 2303。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的搜索描述仍写 Tiny C 与热重载；README 表格里 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6。00 行的体积列这次没有写出字节数。04 到 06 行不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（755，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-11 stars:>2`。HTTP 200。`total_count=9`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 25。`total_count=9`，接口只给了前 5 条，第 6 到第 9 条未猜测。规则留下的两条经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 排在这 5 条的最前。其余四条都是 4 星：`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`。脚本把命中和未命中分成两份列表，没有保存这四条在接口里的先后，本次不补查、不猜测。昨日搜索里 fake-sick 是 19，本次仍是 19。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；搜索描述为空，名称 `SIC-Ecommerce` 按词边界命中 `sic`，`created_at` 为 `2026-12-03T06:07:33Z`）。README 标题是电商销售分析和推荐仪表板，写大约 23 万条订单行、550 个产品和 22 个类目，不是碳化硅器件。正文不收。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，与碳化硅无关）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-11 stars:>2`。HTTP 200。`total_count=97`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 23。规则留下的 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（294）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（115）、`Statecraft-Labs/isometric-cities`（92）、`darkfibr/artex-forensics`（81）、`gibletto/cvs2-naomi-dc`（75）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-10 移到 2026-11-11。昨日搜索总 star 是 Luminol 284、mvc2-naomi-dc 116、lumix 114、isometric-cities 93、artex 81。今日前 5 里没有 `gibletto/mvc2-naomi-dc`，不猜它现在的总 star；新出现在前 5 的是 `gibletto/cvs2-naomi-dc`（75）。Luminol、lumix、isometric-cities、artex 今日是 294、115、92、81。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`darkfibr/artex-forensics`（总 star 81）。搜索描述末尾是 “Blackfish Security LLC”，不是谐振变换器。本次没有读取它的 README。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（294）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。刷写和解锁步骤不写入正文。`gibletto/cvs2-naomi-dc`（75）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（92；描述里的 DC 是城市示例，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（115；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证和刷写步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-11 stars:>2`。HTTP 200。`total_count=106`，返回 5，规则保留 4，未命中 1。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（755）、`jacobvm04/slam-dunk`（170）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）、`schan-lab/Mobile-SLAM`（53）。`lingbot-map-v2` 昨日搜索是 746，本次是 755。`slam-dunk` 昨日搜索是 170，本次仍是 170。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。`Mobile-SLAM` 昨日搜索是 53，本次仍是 53。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（755）、`slam-dunk`（170）、`go2-rule-based-inspection-navigation`（69）、`Mobile-SLAM`（53）、`tum-vision/OrthoSLAM`（49）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-10 移到 2026-11-11，这四条的 `created_at` 都仍在新窗口内。`Mobile-SLAM` 的 `created_at` 为 `2026-11-12T01:28:36Z`。
  - 名称和 topics 未命中：`tum-vision/OrthoSLAM`（总 star 49；名称 `OrthoSLAM` 里 slam 前面还有字母，词边界不等于 `slam`。搜索描述是 “OrthoSLAM: Aerial Localization and Mapping without a Surface Model”。`slam` 不在强特征描述词里，描述命中不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-04 stars:>3`，`sort=stars`，`per_page=5`，`page=2`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-04 stars:>3`。HTTP 200。`total_count=1389`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=2`、`per_page=5`，本页是总结果里按总 star 排序后的第 6 到第 10 条。本查询正文：`wled/WLED`（19207）、`tinygo-org/tinygo`（18215）、`espressif/arduino-esp32`（17969）、`MarlinFirmware/Marlin`（17708）、`zephyrproject-rtos/zephyr`（17312）。上次第 2 页写在 2026-12-07 的报告里，当时是 WLED 19175、tinygo 18193、arduino-esp32 17867、Marlin 17704、zephyr 17265。两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`WLED` 的文件名是 `readme.md`，全文没有 ESP8266，话题仍含 esp8266。`zephyr` 的文件名是 `README.rst`。另有 1 条一行来自电力电子常青：`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（732，话题含 modbus）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-04 stars:>3`。HTTP 200。`total_count=10291`，返回 5，规则保留 3，未命中 1，排除清单 1。剩余配额 26。正文保留 `Leonxlnx/taste-skill`（127982）、`earendil-works/pi`（126612）、`browser-use/browser-use`（123201）。按总 star，本页顺序是 awesome-llm-apps、taste-skill、pi、impeccable、browser-use。`page=2` 是总结果里的第 6 到第 10 条。`taste-skill` 靠话题 `ai-agents`，仍是 2.5.1。`pi` 话题为空，靠描述里的 LLM。`browser-use` 靠话题 `llm` 与 `ai-agents`。搜索描述写 Stealth Bench V2 的 90.5%，README 写 2026-12-08 的同一基准是 97.6%，安装钉在 `browser-use==1.0.12`。上次第 2 页（2026-12-07）的正文是 taste-skill 126402、pi 125899，当时本页第 5 条是 `agent-skills`，这次本页第 5 条是 browser-use。不猜 `agent-skills` 现在的总 star。两处都是总 star，没有 24 小时字段。
  - 清单类排除：`Shubhamsaboo/awesome-llm-apps`（总 star 147565；名称含 awesome，描述是一份 AI 代理和示例应用合集）。脚本已排除，正文不收。它的总 star 高于 taste-skill。
  - 未命中：`pbakaus/impeccable`（总 star 125019；描述是 “The design vocabulary for your coding agent”，“coding agent” 不等于 `ai-agents`，没有 `llm`）。它的总 star 夹在 pi 与 browser-use 之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-04 stars:>3`。HTTP 200。`total_count=37`，返回 5，规则保留 1，排除清单 0，未命中 4。剩余配额 24。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条，不是失败。按总 star，本页顺序是 `Yuri-NagaSaki/SICK`（256）、`siconos/siconos`（189）、`wagiminator/ATmega-Transistor-Tester`（178）、`hexlet-volunteers/hexlet-sicp`（114）、`sicap-pro/SICAP.ai`（98）。星数各不相同，顺序由总 star 决定。正文完整条目是元件测试仪（178）。上次第 2 页（2026-12-07）的元件测试仪也是 178；当时同页还有 `urbanogilson/SICAR` 与 `OpenVVVF/Hardware`，这次不在返回的 5 条里，不猜它们现在的总 star。
  - 名称词边界未命中：`SICK`（256；名称 `SICK` 不等于 `sic`，描述是 “Server Info & Check Kit”）、`siconos`（189；名称不等于 `sic`，描述是非光滑动力系统的仿真框架）、`hexlet-sicp`（114；名称 `sicp` 不等于 `sic`，描述是 SICP 教材的进度服务）、`SICAP.ai`（98；名称 `SICAP` 不等于 `sic`，描述是 “Sistem Inteligent de Căutare Achiziții Publice”，公共采购检索，不是碳化硅）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-04 stars:>3`。HTTP 200。`total_count=410`，返回 5，规则保留 1，未命中 4。剩余配额 22。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。正文完整条目是 `mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（732）。按总 star，本页顺序是 `DCMTK/dcmtk`（921）、`dcs-liberation/dcs_liberation`（807）、`decred/dcrd`（777）、`dcnetio/web-dc-api`（749）、Sungrow（732）。星数各不相同，顺序由总 star 决定。
  - 名称、话题和搜索描述未命中电力电子：`dcmtk`（921；名称里的 dcm 不等于 `dc-dc`，描述是 DCMTK 的官方镜像）、`dcs_liberation`（807；名称里的 dcs 不等于 `dc-dc`，描述是 DCS World 的动态战役）、`dcrd`（777；名称里的 dcrd 不等于 `dc-dc`，描述是 Decred 守护进程）、`web-dc-api`（749；名称里的 dc 不等于 `dc-dc`，描述是去中心化 Web 开发 SDK）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-04 stars:>3`。HTTP 200。`total_count=285`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。正文保留 `MichaelGrupp/evo`（4385）、`introlab/rtabmap`（4153）、`SteveMacenski/slam_toolbox`（2811）。按总 star，本页顺序是 evo、rtabmap、bldc、awesome-robotics-libraries、slam_toolbox。`page=2` 是总结果里的第 6 到第 10 条。上次第 2 页（2026-12-07）是 evo 4380、rtabmap 4147、slam_toolbox 2750。两处都是总 star，没有 24 小时字段。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 名称和描述未命中：`vedderb/bldc`（总 star 3617；描述是 “The VESC motor control firmware”，“motor control” 是空格写法，不等于 `motor-control`。名称 `bldc` 不在控制关键词表里）。正文不收。它的总 star 夹在 rtabmap 与 awesome-robotics-libraries 之间。
  - 清单类排除：`jslee02/awesome-robotics-libraries`（总 star 3138；名称含 awesome，话题含 `slam`）。脚本已排除，正文不收。

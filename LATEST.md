# GitHub 领域日报 · 2026-12-10

生成时间：2026-12-10 07:31（北京时间）。数据拉取开始于 2026-12-10 07:31:56（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-10（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-03 及之后有推送、总 star > 3。轮换页 `page = (当年第 344 天 mod 4) + 1 = 1`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替编程代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender；总 star 15851，没有 24 小时新增数据。它是近 30 天新项目里星数最高的命中仓库。
2. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 从 UEFI 直接把一块 RTX 3090 跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C；总 star 6862，没有 24 小时新增数据。
3. [bve/OpenOSC](https://github.com/bve/OpenOSC) 给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器；总 star 1179，没有 24 小时新增数据。它是嵌入式新项目里星数最高的仓库。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)，stars today 1585，描述里没有 `llm`。

## A. 今日热度

Trending 页面解析到 12 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 12 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言有英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语。构建要求写的是 PlatformIO，并写 ST 平台和 ARM 工具链钉在 `platformio.ini` 里、会自动装上；这次 README 没有写出 STM32CubeH7 或 LVGL 的版本号。话题含 `lvgl`、`stm32`、`stm32h7`、`embedded` 与 `firmware`。可选的 ESP32-C3 或 ESP32-S3 配套仍写在功能列表里，用来给 ZT703S 做 Wi-Fi 和蓝牙 SCPI；搜索话题没有 `esp32`。烧录步骤不写入正文。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1179
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏，正文点到的是靠敲桌子操作的 21、灯塔看守和 Runner。VirusTotal 徽章写的是 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 `esp32` 与 `esp32-s3`。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：279
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；没有网络时录音留在卡上，队列每 30 秒再试一条，三次尝试后改名为 `failedNNN`、不再占队列，音频不删。三分钟没有按键、也没有翻页，就进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 `esp32` 与 `esp32-s3`；话题里的 `ai` 不是本次关键词。README 里出现的模型名不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：245
- [cyyself/esp32-euicc](https://github.com/cyyself/esp32-euicc)
  - 说明：把一块 ESP32-S3 做成按 GSMA 规范工作的消费级 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上时，对方把它当成 eSIM，由配置文件管理程序下载、启用和删除配置文件，启用后的配置文件按普通 UICC 工作。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 写固件实现的是 SGP.22 v2.2.2，跑在 ESP32-S3 上，并写它带的是公开的 SGP.26 测试证书，只有测试基础设施接受，运营商的生产服务器拒绝，不要把测试密钥用到产品里。构建一节写需要 ESP-IDF v6.1。许可证是 MIT。话题为空，靠仓库名和描述里的 esp32 计入。接线、烧录和身份配置不写入正文。`created_at` 为 `2026-11-29T17:10:29Z`。
  - 领域：嵌入式 Embedded
  - 总 star：226
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机，并写数据由一台 Windows 配套程序送过来。README 写固件是 ESP-IDF 加 LVGL，安装说明让人选 ESP-IDF v5.5、目标 ESP32-S3；屏是 4.3 英寸 B 款、800×480 电容触摸。时钟和天气在电脑关机后仍由板子自己显示。README 的目录里还有 Codex、Antigravity、GitHub 贡献图，以及 Plex 或 Jellyfin；三维打印机那一页要在加了打印机之后才自己打开。描述里的 Claude Code 不是 `llm`，不跨到 AI。搜索接口的语言字段是 Python。话题为空，靠描述里的 ESP32 计入。烧录步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：213
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：6862。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述仍为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token 和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：15851
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s，显存仍是 22,398 / 24,576 MiB。这些是 README 的说法，不是本次实测。同一页的表格还列出较小的 CPU 部分：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行不展开。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：6862
- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，对话不必按次送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡上跑。图注写这个模型的 2-bit 文件是 39 GB；常用专家留在 12 GB 显卡上，有时用到的放在 64 GB 内存，很少用到的放在固态硬盘。速度表的列是笔记本 RTX 4070（8 GB）、RTX 3060（12 GB）和 RTX 5090（32 GB）。Qwen3.8-Flash-Next 这一行，RTX 4070 那一格是破折号，RTX 3060 是 45.5，RTX 5090 是 179，单位是表头写的每秒 token。2026 年 12 月的更新写 PolyStrata v0.2.20-poly.10 加上 Qwen4-35B-A3B。同一张表里：8 GB NVIDIA 显存上限、8K 到 128K 是 82–94 token/s；笔记本 RTX 5060 8 GB 上 8K 到 256K 是 50.0 到 33.6 token/s；RTX 4090 D 24 GB 上 8K 到 256K 是 131–191 token/s，括注短上下文 MTP 为 207–225；Apple M5 Ultra 上 8K 到 256K 是 121 到 105 token/s，括注短上下文 MTP 为 124–148。新闻条目写了 128K 的 82–94、4090 D 上直到 256K 的 131–191，以及 M5 Ultra 在 256K 的 105。同一节还写 DFlash2 推测解码在 RTX 4090 D 上峰值 399 tok/s（`UD-IQ2_XS`），在 RTX PRO 6000 上 305 tok/s（`UD-Q4_K_XL`）。2026 年 11 月的更新仍写 Inkling 2 Mini，8 GB 笔记本显卡是 53 token/s，12 GB 的 RTX 3060 是 68 token/s，RTX 5090 是 196 token/s。这些数字是 README 的说法，不是本次实测。README 还写 PolyStrata 建在 Strata 推理引擎上；Strata 今天不在 Trending 前 12 条里。话题 `local-llm` 按词边界计入 llm。话题里的 mcp 不是本次 AI 关键词，不另计。`created_at` 为 `2026-11-10T03:50:38Z`，落在本次创建窗口的起点当天。
  - 领域：AI
  - 总 star：6473
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：6466
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个 Claude Code 代理在 GitHub 免费运行器上的 iOS 模拟器和 Android 模拟器里同时试用手机应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个代理、20 部手机。README 页首视频说明写那一次 LocalSend 录屏用了 14 种语言、一共报了 103 个问题；正文表格把同一次 LocalSend 写成 20 部手机、14 种语言、46 个不同缺陷、69 分钟、4.62 美元。另写每次大约每个手机 0.15 到 0.55 美元。这些是 README 对那次演示和那些运行的说法，不是本次实测。话题含 `llm` 与 `ai-agents`。安装和启动命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：4201
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：746。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：把流式三维重建做成可以边走边更新的模型，用来在长轨迹上维持一张几何一致的地图，而不是每来一帧就从头重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 表 2 仍写序列平均、Sim(3) 对齐后的绝对轨迹误差：KITTI 17.56 米、VBR 17.01 米、Oxford Spires 6.17 米，并写这是在线流式设定。这些是 README 引用技术报告的数字，不是本次实测。许可证是 CC BY-NC 4.0，arXiv 编号 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。话题里的 `3d-vision` 不等于 `computer-vision`。安装和数据准备步骤不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：746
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

轮换页是第 1 页，本页是各查询按总 star 排序后的第 1 到第 5 条。

### 嵌入式 Embedded

- [ruvnet/RuView](https://github.com/ruvnet/RuView)
  - 说明：用房间里普通 Wi-Fi 的反射估计有没有人、人怎么站、呼吸和心率怎么变，这样不必装摄像头。搜索描述写的就是把 Wi-Fi 变成实时空间感知、生命体征和存在检测。README 写 v2 编码器在留出的时间三元组上的准确率是 82.3%，并写旧的 100% presence 来自单类录音、已经撤回。同一页把设备端第一版姿态模型写成 PCK@20 = 3.0%，把另一份 MM-Fi 基准写成躯干 PCK@20 82.69%、集成 83.59%。这些是 README 的数字，不是本次实测。话题含 `esp32` 与 `firmware`。本次话题没有 awesome。话题里的 mcp 不是本次 AI 关键词，不跨到 AI。接线步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：106661
- [raysan5/raylib](https://github.com/raysan5/raylib)
  - 说明：给想写游戏和图形小工具的人准备一个小的 C 库，少一层编辑器，直接从代码画出窗口和图形。搜索描述是 “A simple and easy-to-use library to enjoy videogames programming”。README 写它也适合原型、工具、嵌入式和教育。话题含 `embedded` 与 `esp32`。话题里的 `riscv` 不等于 `risc-v`。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：35953
- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
  - 说明：在 ESP32 上做一只能对话的聊天机器人，把语音接到大模型，并用 MCP 去控别的端。搜索描述是 “An MCP-based chatbot”。README 点名 Qwen 和 DeepSeek，并写现在要求 ESP-IDF v6.0.1 或更新，推荐 `release/v6.1`，5.x 不再支持；矩阵有 138 个板级目录、171 个变体，ESP32-S31 要 IDF 6.1 或更新。搜索描述和话题没有 `llm`，话题里的 mcp 不是本次 AI 关键词，不跨到 AI。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：34415
- [lvgl/lvgl](https://github.com/lvgl/lvgl)
  - 说明：给小单片机和带显示的处理器做一套图形界面库，按钮、图表和布局不必每个板子从零画。搜索描述写它可以在小 MCU 和能做三维的 MPU 上用，也能用 XML 做声明式界面。README 写典型界面大约要 100 kB RAM 和 200–300 kB 闪存，最低大约 32 kB RAM 和 128 kB 闪存。这些是 README 的说法，不是本次实测。话题含 `embedded`、`esp32`、`stm32` 与 `zephyr`。话题 `embedded-ui` 按词边界计入 embedded。集成步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25354
- [arendst/Tasmota](https://github.com/arendst/Tasmota)
  - 说明：给基于 ESP8266 和 ESP32 的插座、开关一类设备换一套本地固件，用网页或 MQTT 控制，不必把开关状态交到别人的云上。搜索描述写的就是网页配置、定时或规则、以及 MQTT、HTTP、串口或 KNX。话题含 `esp32` 与 `firmware`。README 写了 Modbus 电表和 Modbus 桥，搜索话题没有 `modbus`，不跨到电力电子。刷写步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25071
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13352。这条来自自动控制常青检索，不在嵌入式本查询前 5。

### AI

- [huggingface/transformers](https://github.com/huggingface/transformers)
  - 说明：把文本、视觉、音频和多模态模型的结构定义在一处，推理和训练共用这一份定义，免得每来一个新模型就各写一套。搜索描述写的就是这个模型定义框架。README 写每个模型在 PyTorch 里定义一次，训练框架和推理引擎都建在这份定义上。话题含 `llm`、`pytorch` 与 `transformer`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：169724
- [langgenius/dify](https://github.com/langgenius/dify)
  - 说明：把大模型应用的工作流、检索编排、代理和模型管理放在同一处，从原型接到自己的环境里跑，而不必为每一条链路重写后端。搜索描述写的是在一个协作工作区里搭建代理工作流和 RAG 流水线，可以上云、进 VPC 或自托管。README 另写最低大约 2 核 CPU 和 4 GiB 内存。话题含 `llm`。话题里的 mcp 不是本次 AI 关键词，不另计。描述里的 RAG 不是本次关键词。安装步骤不写入正文。
  - 领域：AI
  - 总 star：162738
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)
  - 说明：用一张节点图把扩散模型的图像、视频和音频生成串起来，在自己的显卡上改参数、复用流程，而不是每次都重新写脚本。搜索描述写它是模块化的扩散模型界面，并自称本地推理最快。README 写在大约 4 GB 显存加 8 GB 内存上也能跑较大的开源模型。这是 README 的说法，不是本次实测。话题含 `pytorch`；话题 `stable-diffusion` 按词边界计入 diffusion。安装步骤不写入正文。
  - 领域：AI
  - 总 star：150664
- [Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：19601。这条来自自动控制常青检索，不在 AI 本查询前 5。
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见上方「自动控制」新项目完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：746。这条来自自动控制新项目检索，不在 AI 常青本页。

### 功率器件 Power Devices

本页没有以功率器件为归类的完整条目。

### 电力电子电源 Power Supply

本页没有以电力电子电源为归类的完整条目。

### 自动控制 Control

- [AtsushiSakai/PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics)
  - 说明：用可运行的 Python 示例配一本在线教材，把定位、建图、SLAM、路径规划和路径跟踪这些机器人算法放在一起对照，而不是只给公式。搜索描述是 “Python sample codes and textbook for robotics algorithms.”。这是算法示例加教材，不是公开课清单，正文保留。话题含 `slam`。话题里单独的 `control` 不等于 `control-systems`。运行步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：31077
- [Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map)
  - 说明：用一个前馈的三维基础模型做流式重建，让相机一边移动一边吐出几何，而不是等整段轨迹结束再一次性建图。搜索描述写它是 ECCV 2026 最佳论文候选，全称是 Geometric Context Transformer for Streaming 3D Reconstruction。README 把最新的流式底模指到 lingbot-map-v2，许可证是 Apache-2.0，arXiv 2604.14141。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：19601
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己打印、自己装的扫地机器人，用二维激光建图并在家里自己走，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能装出来，今天只能在仿真里跑，组装说明要等第一份物料单在真机上核对之后；清单里已经有一份粗略物料单。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。组装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13352
- [betaflight/betaflight](https://github.com/betaflight/betaflight)
  - 说明：给穿越机、花飞、长航时和固定翼这些无人机提供开源飞控固件，让不同厂家的飞控板用同一套飞控逻辑。搜索描述是 “Open Source Flight Controller Firmware”。README 写支持 STM32 F4、F7、G4、H5 和 H7，另有实验性 ESP32，搜索话题没有这些词，不跨到嵌入式。话题含 `flight-controller`。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：11885

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、lingbot-map-v2（自动控制完整，AI 一行）、lingbot-map（自动控制完整，AI 一行）、oomwoo（自动控制完整，嵌入式一行）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。除 `Aleksoid1978/MPC-BE` 的路径是 `docs/README.md` 外，文件名都是 `README.md`：`bve/OpenOSC`、`melihkoray/phosphor`、`sunsky007007-tech/sky-memo`、`cyyself/esp32-euicc`、`zacharyinserra/deskhub`、`ruvnet/RuView`、`raysan5/raylib`、`78/xiaozhi-esp32`、`lvgl/lvgl`、`arendst/Tasmota`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`simplexai-labs/linger`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`huggingface/transformers`、`langgenius/dify`、`Comfy-Org/ComfyUI`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`walmfml88886666/go2-rule-based-inspection-navigation`、`schan-lab/Mobile-SLAM`、`AtsushiSakai/PythonRobotics`、`Robbyant/lingbot-map`、`makerspet/oomwoo`、`betaflight/betaflight`、`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`、`Finbuckle/Finbuckle.MultiTenant`。`esp32-euicc` 的接线、烧录和身份配置未写入正文。`artex-forensics` 未读取 README，漏洞细节未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`OpenOSC`、`phosphor`、`deskhub`、`sky-memo`、`RuView`、`raylib`、`xiaozhi-esp32`、`lvgl`、`Tasmota`、`sculta`、`opengame`、`mobile-agent-testers`、`lingbot-map-v2`、`slam-dunk`、`go2`、`Mobile-SLAM`、`PythonRobotics`、`lingbot-map`、`oomwoo`、`betaflight`、`transformers`、`dify`、`ComfyUI` 的烧录、安装、装配或运行步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 12 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 12 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 12 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`magnitudedev/magnitude` 14739→14746，`BitterSecurity/Decepticon` 9907→9908，`PurpleDoubleD/locally-uncensored` 6289→6291，`langbot-app/LangBot` 20581→20580，`ethanplusai/sellbird` 9762→9765。`unslothai/unsloth`（82849，344）、`hindsightai/hindsight`（68328，1563）、`ruvnet/ruflo`（83788，470）、`mksglu/context-mode`（35371，175）、`rancher/rancher`（26364，168）、`XiaomingX/ai-money-maker-handbook`（9662，217）、`elastic/elasticsearch`（79210，196）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 12 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`magnitudedev/magnitude`（14739，1585；推理引擎把模型摊到显卡、内存和固态硬盘上，描述没有 `llm`）、`hindsightai/hindsight`（68328，1563；“Agent Memory” 没有 `llm`）、`BitterSecurity/Decepticon`（9907，602；页面描述是红队方向的自主代理，没有 `llm`，也没有领域关键词）、`ruvnet/ruflo`（83788，470；“conversational AI” 是弱词，描述里的 RAG 不是本次关键词，没有 `llm`）、`PurpleDoubleD/locally-uncensored`（6289，463；本地聊天和图像视频工作室，没有 `llm`）、`langbot-app/LangBot`（20581，387；多平台聊天机器人，名称和描述都没有 `llm`）、`unslothai/unsloth`（82849，344；“LLMs” 不等于 `llm`，“diffusion models” 里的 diffusion 不在强特征描述词里，页面又没有 topics）、`ethanplusai/sellbird`（9762，241；外联平台，描述里的 Claude 与 ChatGPT 不是 `llm`）、`XiaomingX/ai-money-maker-handbook`（9662，217；副业项目合集，裸 ai 不计，没有 `llm`；名称不含 awesome，脚本没有把它标成清单）、`elastic/elasticsearch`（79210，196）、`mksglu/context-mode`（35371，175；“coding agent” 不等于 `ai-agents`，描述末尾的 Zero telemetry 不是 zephyr）、`rancher/rancher`（26364，168）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-10 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-10 stars:>2`。HTTP 200。`total_count=449`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（1179）、`melihkoray/phosphor`（279）、`sunsky007007-tech/sky-memo`（245）、`cyyself/esp32-euicc`（226）、`zacharyinserra/deskhub`（213）。窗口起点从 2026-11-09 移到 2026-11-10。这 5 个仓库的 `created_at` 都落在新窗口内。昨日搜索总 star 是 OpenOSC 1145、phosphor 275、sky-memo 231、esp32-euicc 222、deskhub 212。今日是 1179、279、245、226、213。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`phosphor` 与 `sky-memo` 的话题 `esp32-s3` 按词边界计入 esp32。`deskhub` 与 `esp32-euicc` 话题为空，靠名称或描述里的 ESP32。`OpenOSC` 的 README 这次没有写出 STM32CubeH7 与 LVGL 9.6.0；话题仍含 `lvgl` 与 `stm32h7`，配套仍写 ESP32-C3 或 ESP32-S3，搜索话题没有 esp32。`sky-memo` 的话题 `ai` 不是关键词，README 点名的模型不在搜索描述和话题里，不跨到 AI。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（6862，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-10 stars:>2`。HTTP 200。`total_count=2860`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（15851）、`alesha-pro/llm.asm`（6862）、`simplexai-labs/linger`（6473）、`nexu-io/opengame`（6466）、`pierridotite/mobile-agent-testers`（4201）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 sculta 13930、llm.asm 6737、linger 6425、opengame 6250、mobile-agent-testers 4091。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`linger` 的 `created_at` 为 `2026-11-10T03:50:38Z`，落在新窗口起点当天，仍在结果里。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的搜索描述仍写 Tiny C 与热重载；README 表格里 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6。00 行的体积列这次没有写出字节数。04 到 06 行不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。`linger` 的 M5 Ultra 表行仍是 8K 到 256K 的 121 到 105；RTX 5060 仍是 50.0 到 33.6；3060 的 45.5 与 5090 的 179 仍是 Qwen3.8-Flash-Next 那一行，4070 那一格是破折号。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（746，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-10 stars:>2`。HTTP 200。`total_count=9`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 25。`total_count=9`，接口只给了前 5 条，第 6 到第 9 条未猜测。规则留下的两条经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 排在这 5 条的最前。其余四条都是 4 星：`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`。脚本把命中和未命中分成两份列表，没有保存这四条在接口里的先后，本次不补查、不猜测。昨日搜索里 fake-sick 是 42，本次是 19，这是两次搜索的总 star，没有 24 小时新增字段。昨日在前 5 的 `EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP` 这次不在返回的 5 条里，不猜它现在的总 star。`sich-firmware` 是这次新出现在返回的 5 条里的。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；搜索描述为空，名称 `SIC-Ecommerce` 按词边界命中 `sic`，`created_at` 为 `2026-12-03T06:07:33Z`）。README 标题是电商销售分析和推荐仪表板，写大约 23 万条订单行、550 个产品和 22 个类目，不是碳化硅器件。正文不收。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，与碳化硅无关）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-10 stars:>2`。HTTP 200。`total_count=99`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 23。规则留下的 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（284）、`gibletto/mvc2-naomi-dc`（116）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（114）、`Statecraft-Labs/isometric-cities`（93）、`darkfibr/artex-forensics`（81）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-09 移到 2026-11-10。昨日搜索总 star 是 Luminol 271、mvc2 116、lumix 110、isometric-cities 93、artex 81。今日是 284、116、114、93、81。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`darkfibr/artex-forensics`（总 star 81）。搜索描述末尾是 “Blackfish Security LLC”，不是谐振变换器。本次没有读取它的 README。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（284）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。刷写和解锁步骤不写入正文。`gibletto/mvc2-naomi-dc`（116）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（93；描述里的 DC 是城市示例，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（114；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证和刷写步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-10 stars:>2`。HTTP 200。`total_count=112`，返回 5，规则保留 4，未命中 1。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（746）、`jacobvm04/slam-dunk`（170）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）、`schan-lab/Mobile-SLAM`（53）。`lingbot-map-v2` 昨日搜索是 734，本次是 746。`slam-dunk` 昨日搜索是 170，本次仍是 170。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。`Mobile-SLAM` 昨日搜索是 53，本次仍是 53。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（746）、`slam-dunk`（170）、`melodee-sample`（103）、`go2-rule-based-inspection-navigation`（69）、`Mobile-SLAM`（53）。窗口起点从 2026-11-09 移到 2026-11-10，这四条的 `created_at` 都仍在新窗口内。
  - 名称和 topics 未命中：`keremimo/melodee-sample`（总 star 103；搜索描述写 “Melodee groovebox for the Akai MPC Sample”，描述里的 Akai MPC 不是强特征词，名称和话题也没有 `mpc`）。正文不收。昨日搜索是 103，本次仍是 103。

### C. 领域常青（`pushed:>=2026-12-03 stars:>3`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-03 stars:>3`。HTTP 200。`total_count=1401`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=1`、`per_page=5`，本页是总结果里按总 star 排序后的第 1 到第 5 条。本查询正文：`ruvnet/RuView`（106661）、`raysan5/raylib`（35953）、`78/xiaozhi-esp32`（34415）、`lvgl/lvgl`（25354）、`arendst/Tasmota`（25071）。`RuView` 本次话题没有 awesome。`raylib` 的话题 `riscv` 不等于 risc-v。`xiaozhi-esp32` 的 README 点名 Qwen 与 DeepSeek，搜索描述和话题没有 llm。`lvgl` 的话题 `embedded-ui` 按词边界计入 embedded。`Tasmota` 的 README 写了 Modbus，搜索话题没有 modbus，不跨节。另有 1 条一行来自自动控制常青：`makerspet/oomwoo`（13352，话题含 esp32）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-03 stars:>3`。HTTP 200。`total_count=10220`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 26。正文保留 `huggingface/transformers`（169724）、`langgenius/dify`（162738）、`Comfy-Org/ComfyUI`（150664）。按总 star，本页顺序是 agency-agents、transformers、dify、langflow、ComfyUI。`page=1` 是总结果里的第 1 到第 5 条。`transformers` 靠话题 `llm`、`pytorch` 与 `transformer`。`dify` 靠话题 `llm`。`ComfyUI` 靠话题 `pytorch`，话题 `stable-diffusion` 计入 diffusion。另有 2 条一行来自自动控制：`Robbyant/lingbot-map`（19601，话题含 computer-vision，来自常青检索）、`Robbyant/lingbot-map-v2`（746，话题含 computer-vision，来自新项目检索）。两条都不在本查询的常青页上。
  - 未命中：`msitarzewski/agency-agents`（总 star 173877；名称 `agency-agents` 不等于 `ai-agents`，描述是 “A complete AI agency”，没有 `llm`）。`langflow-ai/langflow`（总 star 157185；描述 “AI-powered agents” 不等于 `ai-agents`，没有 `llm`）。二者的总 star 分别夹在本页最前、以及 dify 与 ComfyUI 之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-03 stars:>3`。HTTP 200。`total_count=38`，返回 5，规则保留 0，排除清单 0，未命中 4，另有 1 条只命中 AI。剩余配额 24。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条，不是失败。按总 star，本页顺序是 `SickChill/sickchill`（2451）、`source-academy/sicp`（1026）、`SickGear/SickGear`（809）、`g0aty/SickoMenu`（335）、`microsoft/Sico`（318）。星数各不相同，顺序由总 star 决定。本页没有完整条目。
  - 名称词边界未命中：`sickchill`（2451；名称 `SickChill` 不等于 `sic`，描述是 “Less rage, more chill.”）、`sicp`（1026；名称 `sicp` 不等于 `sic`，描述是 SICP 教材源）、`SickGear`（809；名称不等于 `sic`）、`SickoMenu`（335；名称 `Sicko` 不等于 `sic`，描述是 Among Us 的工具）。
  - 只命中 AI、不在 AI 常青前 5，不跨节：`microsoft/Sico`（318；名称 `Sico` 不等于 `sic`。搜索描述是企业数字员工平台。话题含 `llm`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-03 stars:>3`。HTTP 200。`total_count=404`，返回 5，规则保留 1，未命中 3，另有 1 条同时命中嵌入式和 AI。剩余配额 22。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条。规则留下的 `Finbuckle.MultiTenant` 经人工剔除后，本页没有完整条目。按总 star，本页顺序是 `dalathegreat/Battery-Emulator`（3072）、`Finbuckle/Finbuckle.MultiTenant`（1636）、`mjbots/moteus`（1417）、`pnoker/iot-dc3`（1269）、`rordenlab/dcm2niix`（1215）。
  - 人工剔除：`Finbuckle/Finbuckle.MultiTenant`（总 star 1636）。搜索描述末尾是 “Finbuckle LLC”，不是谐振变换器。README 版本标记是 11.0.2，并写这一版支持 .NET 11。正文不收。
  - 名称、话题和搜索描述未命中电力电子：`Battery-Emulator`（3072；描述里的 “solar inverters” 是复数，不等于 `inverter`）。`moteus`（1417；描述 “Brushless DC motor controller” 是空格写法，不等于 `motor-control`，名称里的 dc 不等于 `dc-dc`）。`dcm2niix`（1215；名称里的 dcm 不等于 `dc-dc`，描述是 DICOM 到 NIfTI 的转换）。
  - 命中了别的领域，但不在那两域常青前 5，不跨节：`pnoker/iot-dc3`（1269；话题含 `modbus` 与 `ai-agents`。名称 `dc3` 不等于 `dc-dc`）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-03 stars:>3`。HTTP 200。`total_count=276`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。正文保留 `AtsushiSakai/PythonRobotics`（31077）、`Robbyant/lingbot-map`（19601）、`makerspet/oomwoo`（13352）、`betaflight/betaflight`（11885）。按总 star，本查询本页顺序是 PythonRobotics、lingbot-map、oomwoo、betaflight、MPC-BE。`page=1` 是总结果里的第 1 到第 5 条。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Aleksoid1978/MPC-BE`（总 star 4808；名称命中 `mpc`）。说明文件是 `docs/README.md`。README 写的是 Windows 上的音视频播放器，不是模型预测控制。正文不收。

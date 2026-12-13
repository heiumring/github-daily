# GitHub 领域日报 · 2026-12-14

生成时间：2026-12-14 07:31（北京时间）。数据拉取开始于 2026-12-14 07:31:29（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-14（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-07 及之后有推送、总 star > 3。轮换页 `page = (当年第 348 天 mod 4) + 1 = 1`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替编程代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender。领域：AI。总 star 23386，没有 24 小时新增数据。它仍是近 30 天新项目里星数最高的命中仓库。
2. [ChengJiaAI/FluxScope](https://github.com/ChengJiaAI/FluxScope) 给电机控制（FOC）做一套本机示波器和事后分析台，用来看高速伺服波形、对齐多轮阶跃，而不必把这些步骤塞进通用示波器软件。领域：自动控制 Control。总 star 46，没有 24 小时新增数据。窗口左移后，它新进入自动控制新项目的返回结果。
3. [cyyself/esp32-euicc](https://github.com/cyyself/esp32-euicc) 把 ESP32-S3 或 ESP32-C6 做成一张测试用的 eUICC，让手机或读卡器按 eSIM 的方式下载、启用和删除配置文件。领域：嵌入式 Embedded。总 star 235，没有 24 小时新增数据。它新进入嵌入式新项目前 5。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)，stars today 1651，是跨平台成人内容客户端，名称和描述都没有领域关键词，内容分类不展开。第二高的是 [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)，stars today 1323；页面描述里的 “your AI agent” 是空格写法，不等于 `ai-agents`，也没有 `llm`，所以 A 不收。常青检索因为话题含 `llm` 与 `ai-agents` 收录，搜索总 star 211891，Trending 第一次解析的总 star 是 211890，两处各用各源数字。昨日嵌入式新项目最前的 [bve/OpenOSC](https://github.com/bve/OpenOSC) 创建于 2026-11-13，落在本次窗口外，昨日搜索总 star 是 1273，不猜它现在的总 star。昨日自动控制新项目里的 [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk) 也创建于 2026-11-13，昨日搜索总 star 是 171，同样不猜。

## A. 今日热度

Trending 页面解析到 12 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 12 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [MehaanM/Operation-Phantom32](https://github.com/MehaanM/Operation-Phantom32)
  - 说明：给 ESP32 做一套可在浏览器里烧录的无线安全研究固件，用持续集成覆盖多块板，而不是只留一份单文件示例。搜索描述写了网页仪表、浏览器烧录、13 块板，以及 1400 多个工具；其中点名的攻击手法不写入正文。README 把模块数写成 1465，测试徽章是 2113 项通过，许可证是 MIT，徽章写 PlatformIO 6.2.0，并写网页仪表由 ESP32 自己提供。搜索接口的语言字段是 C。话题含 `esp32`、`esp32-c3`、`esp32-s3`、`embedded` 与 `firmware`。模块清单和烧录步骤不写入正文。`created_at` 为 `2026-11-14T22:05:21Z`，落在窗口起点当天。
  - 领域：嵌入式 Embedded
  - 总 star：402
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏。VirusTotal 徽章仍写 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。设置里的语言是英语或土耳其语。话题含 `esp32` 与 `esp32-s3`。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：294
- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 写 2026 年 12 月在读者没见过的图上量过：手绘大约 96%，计算机绘图大约 98%。这些是 README 的数字，不是本次实测。Hacker News 徽章写 2026 年 12 月 11 日上了首页，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：291
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；没有网络时录音留在卡上，队列每 30 秒再试一条，三次尝试后改名为 `failedNNN`、不再占队列，音频不删。三分钟没有按键、也没有翻页，就进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 `esp32` 与 `esp32-s3`；话题里的 `ai` 不是本次关键词。README 里出现的模型名不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：281
- [cyyself/esp32-euicc](https://github.com/cyyself/esp32-euicc)
  - 说明：把一块 ESP32-S3 或 ESP32-C6 做成测试用的 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上，让本机配置文件管理器按 eSIM 的流程下载、启用、停用和删除配置，启用后的配置仍按普通 UICC 工作。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 写规范是 GSMA SGP.22 v2.2.2，卡上带的是公开的 SGP.26 测试证书；运营商的生产 SM-DP+ 不接受这张卡，所以装不上运营商发给普通 eSIM 手机的正式配置。要求写的是 ESP-IDF v6.1，并写 ESP32 只有 3.3 V。话题为空，靠仓库名和描述里的 `esp32` 计入。接线、烧录和身份配置不写入正文。`created_at` 为 `2026-11-29T17:10:29Z`。
  - 领域：嵌入式 Embedded
  - 总 star：235
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：7458。这条来自 AI 新项目检索，不在嵌入式本查询前 5。
- [ChengJiaAI/FluxScope](https://github.com/ChengJiaAI/FluxScope) — 见下方「自动控制」完整条目。话题含 embedded，此处不展开。领域：嵌入式 Embedded。总 star：46。这条来自自动控制新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token、通过率和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：23386
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行这次表格里写了体积，正文不展开这三行。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：7458
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：6830
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个 Claude Code 代理在 GitHub 免费运行器上的 iOS 模拟器和 Android 模拟器里同时试用手机应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个代理、20 部手机。README 页首视频说明写那一次 LocalSend 录屏用了 14 种语言、一共报了 103 个问题；正文表格把同一次 LocalSend 写成 20 部手机、14 种语言、46 个不同缺陷、69 分钟、4.62 美元。另写每次大约每个手机 0.15 到 0.55 美元。这些是 README 对那次演示和那些运行的说法，不是本次实测。话题含 `llm` 与 `ai-agents`。许可证是 MIT。安装和启动命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：4453
- [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron)
  - 说明：在 AWS Trainium 上做生产用的大模型推理，让并发升高之后每个用户还能分到 token，而不是只在单用户基准上看起来快。搜索描述是 “Performance-engineered production LLM inference engine and NKI kernel stack for AWS Trainium, built on vLLM.” README 写目前服务的是 Amazon Ergo，1.1T 参数的混合专家模型，512K 上下文，放在一台 `trn2.48xlarge`（16 块 Trainium2）上。表里 12 月 5–6 日基线的 P90 token/秒/用户是：C1 14.0、C4 11.5、C8 4.34、C16 0.97、C24 0.57、C32 0.46。12 月 10 日标成初步结果的 decode buckets 写 C1 19.9、C4 12.8，并写这是另一台机器、C1 和 C4 各有 1 次 profiling 错误，还没有做同机对照。这些是 README 的数字，不是本次实测。话题含 `llm-inference`（按词边界计入 `llm`）与 `pytorch`。话题里的 `vllm` 不等于 `llm`。安装和启动命令不写入正文。`created_at` 为 `2026-12-05T14:06:06Z`。
  - 领域：AI
  - 总 star：3471
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：767。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：把流式三维重建做成可以边走边更新的模型，用来在长轨迹上维持一张几何一致的地图，而不是每来一帧就从头重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 表 2 仍写序列平均、Sim(3) 对齐后的绝对轨迹误差：KITTI 17.56 米、VBR 17.01 米、Oxford Spires 6.17 米，并写这是在线流式设定。这些是 README 引用技术报告的数字，不是本次实测。许可证是 CC BY-NC 4.0，arXiv 编号 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。话题里的 `3d-vision` 不等于 `computer-vision`。安装和数据准备步骤不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：767
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：让 Unitree Go2 四足机器人按事先量好的地图和规则巡检，在室内和室外沿规划好的观察点走，而不是每次都现场重新搜一条路。搜索描述是 “Rule-based navigation for indoor and outdoor quadruped inspection”。README 徽章写现场栈是 ROS 2 Humble，仿真是 MuJoCo 3.10.0，路线审计是 Python 3.11；搜索话题没有 `ros2`。同一页写一段 1,040 秒的室内重放，把 IMU 轴旋转和横滚俯仰融合权重一起改掉之后，估计轨迹的垂直跨度从 5.97 米降到 0.89 米。室内实测任务标成 22/22 次采集，室外仿真标成 8/8 个巡检点并返回；另一段室内仿真写在记录到的接触处停下，当时是 4/22 个观测点、193.258 秒。这些是 README 的说法，不是本次实测。许可证写明不授予一般的修改和再分发权利。话题含 `slam`。路线计算和部署步骤不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69
- [ChengJiaAI/FluxScope](https://github.com/ChengJiaAI/FluxScope)
  - 说明：给电机控制（FOC）和高速伺服做一套本机示波器加事后分析台，用来看高速波形、把多轮阶跃调参放在一起比，并在上位机里算谐波和滤波器，而不必为了这些步骤去改通用示波器软件。搜索描述是 “电控高速实时示波与静态分析平台”，英文写的是 Motor Control (FOC) Oscilloscope。README 徽章写 v2.0.0，平台是 Windows 和 macOS，核心是 Rust 加 Tauri v2，协议写了 VOFA+ 的 JustFloat、FireWater 和 RawData，许可证是 MIT。副标题还写了数字电源和嵌入式实时测控；“数字电源” 不在分类关键词里，不另开电力电子一节。徽章写 16 个 MCP 工具，话题里的 `mcp` 不是本次 AI 关键词，描述里的 “AI/MCP” 也不等于 `ai-agents`，不跨到 AI。话题含 `foc` 与 `motor-control`，所以完整条目放在自动控制；话题含 `embedded`，嵌入式一节一行带过。串口配置和接入步骤不写入正文。`created_at` 为 `2026-11-16T15:17:35Z`。
  - 领域：自动控制 Control
  - 总 star：46

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 1 页，本页是各查询按总 star 排序后的第 1 到第 5 条。

### 嵌入式 Embedded

- [ruvnet/RuView](https://github.com/ruvnet/RuView)
  - 说明：用普通 Wi-Fi 的反射做不用摄像头的空间感知，用来判断房间里有没有人、粗看姿态和生命体征，而不是再装一套视频监控。搜索描述写的是把商品 Wi-Fi 信号变成实时空间智能、生命体征和存在检测。README 写一张 9 美元的 ESP32 读反射，存在检测用的 v2 编码器是留出时间三元组准确率 82.3%；旧的 100% presence 是单类录音，已经撤回。设备端第一版姿态模型写 PCK@20 为 3.0%，MM-Fi 上的躯干 PCK@20 写单模型 82.69%、三模型集成 83.59%。这些是 README 的数字，不是本次实测。话题含 `esp32` 与 `firmware`。话题里的 `mcp` 是裸 mcp，不是本次 AI 关键词。本次话题没有 `awesome`。烧录和标定步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：107300
- [raysan5/raylib](https://github.com/raysan5/raylib)
  - 说明：给游戏和图形原型提供一个小的 C 库，让嵌入式和教学项目不用先搭一套完整引擎就能画图、处理输入。搜索描述是 “A simple and easy-to-use library to enjoy videogames programming”。README 写它适合原型、工具、图形应用、嵌入式系统和教学。话题含 `embedded` 与 `esp32`。话题里的 `riscv` 不等于 `risc-v`。提交徽章指向的标签是 6.2。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：35979
- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
  - 说明：在 ESP32 上做一只语音聊天机器人，把说话接到大模型，并用 MCP 去控别的端，而不是只在手机 App 里对话。搜索描述是 “An MCP-based chatbot”。README 点名 Qwen 和 DeepSeek，要求 ESP-IDF v6.0.1 或更新，推荐 `release/v6.1`，并写 5.x 不再支持；矩阵是 138 个板级目录、171 个变体，ESP32-S31 要 IDF 6.1。这些模型名不在搜索描述和话题里，话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题含 `esp32`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：34573
- [lvgl/lvgl](https://github.com/lvgl/lvgl)
  - 说明：给小 MCU 和带 3D 能力的 MPU 做一套免费的嵌入式界面库，用来在自己的板上画控件，而不必为每块屏重写一套 UI。搜索描述写可以直接用 C，也可以用 LVGL XML 做声明式界面。README 写一个典型界面大约要 100 kB RAM 和 200–300 kB 闪存，这些是 README 的说法，不是本次实测。话题含 `embedded-ui`（按词边界计入 `embedded`）、`esp32`、`stm32` 与 `zephyr`。集成步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25384
- [arendst/Tasmota](https://github.com/arendst/Tasmota)
  - 说明：给 ESP8266 和 ESP32 的现成智能家居设备换一套本地固件，用网页、定时器和规则做自动化，而不把控制交到云上。搜索描述写的就是网页配置、OTA、MQTT、HTTP、串口或 KNX。README 写了 Modbus，搜索话题没有 `modbus`，不另开一节。话题含 `esp32` 与 `firmware`。刷写步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25082
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13383。这条来自自动控制常青检索，不在嵌入式本查询前 5。

### AI

- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
  - 说明：给编程代理加一条技能，让它先看仓库里已经有的东西、少写新代码，而不是为每个需求再铺一层新实现。搜索描述是 “Makes your AI agent think like the laziest senior dev in the room.” README 写 Ponytail 5 是一条提示词，紧凑版放在 `AGENTS.md`。页首图注写相对无技能基线少 53% 代码、41% 时间、26% 费用、45% token；对照图把 Ponytail 5 的代码量写成基线的 47%、输出 token 写成 55%。这些是 README 的说法，不是本次实测。话题含 `llm` 与 `ai-agents`，所以收在常青。Trending 页面没有 topics，描述里的 “your AI agent” 是空格写法，A 不收；Trending 第一次解析是总 star 211890、24 小时新增 star 1323，这里的 211891 是搜索接口的总 star。安装步骤不写入正文。
  - 领域：AI
  - 总 star：211891
- [huggingface/transformers](https://github.com/huggingface/transformers)
  - 说明：用同一套模型定义去加载、推理和训练文本、视觉、音频和多模态模型，免得每个新模型都重写一遍训练和推理脚手架。搜索描述写的就是这个框架。话题含 `llm`、`pytorch` 与 `transformer`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：169794
- [langgenius/dify](https://github.com/langgenius/dify)
  - 说明：把智能体工作流、模型接入和工具调用放在一个可以自托管的工作台里，让原型不用推倒重来就能接到生产。搜索描述写的是在云、VPC 或自托管环境里搭工作流。话题含 `llm`。话题里的 `mcp` 不是额外的 AI 关键词。描述里的 RAG 不参与归类。安装步骤不写入正文。
  - 领域：AI
  - 总 star：162992
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)
  - 说明：用节点图把扩散模型的推理和生成串起来，让图像、视频和音频的每一步参数都能单独换，而不是只给一个黑盒按钮。搜索描述写它是模块化的扩散模型界面和后端。话题含 `pytorch` 与 `stable-diffusion`（按词边界计入 `diffusion`）。安装步骤不写入正文。
  - 领域：AI
  - 总 star：151188
- [Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：19623。这条来自自动控制常青检索，不在 AI 本查询前 5。
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见上方「自动控制」新项目完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：767。这条来自自动控制新项目检索，不在 AI 常青本页。

### 功率器件 Power Devices

本页没有以功率器件为归类的完整条目。

### 电力电子电源 Power Supply

- [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms)
  - 说明：在 ESPHome 里读极空电池管理系统的状态，把串口或蓝牙上的电芯数据送进家庭自动化，而不是只在厂家 App 里看。搜索描述写的是 “monitor and control”。README 开头只写 monitor，并写软件版本不低于 6.0 的 JK-BMS 走这套协议。话题含 `jikong-bms`（按词边界计入 `bms`）。接线示例里有 ESP32 和 ESP8266，搜索话题没有 `esp32`，不跨到嵌入式。接线步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：1071

### 自动控制 Control

- [AtsushiSakai/PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics)
  - 说明：用可运行的 Python 示例配一本在线教材，把定位、建图、SLAM、路径规划和路径跟踪这些机器人算法放在一起对照，而不是只给公式。搜索描述是 “Python sample codes and textbook for robotics algorithms.”。这是算法示例加教材，不是公开课清单，正文保留。话题含 `slam`。话题里单独的 `control` 不等于 `control-systems`。运行步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：31103
- [Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map)
  - 说明：用一个前馈的三维基础模型做流式重建，让相机一边移动一边吐出几何，而不是等整段轨迹结束再一次性建图。搜索描述写它是 ECCV 2026 最佳论文候选，全称是 Geometric Context Transformer for Streaming 3D Reconstruction。README 把最新的流式底模指到 lingbot-map-v2，并在 2026-11-27 的记录里写了这次发布；许可证是 Apache-2.0，arXiv 2604.14141。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：19623
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己打印、自己装的扫地机器人，用二维激光建图并在家里自己走，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能装出来，今天只能在仿真里跑，组装说明要等第一份物料单在真机上核对之后；清单里已经有一份粗略物料单。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。组装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13383
- [betaflight/betaflight](https://github.com/betaflight/betaflight)
  - 说明：给竞速、花飞、影视、长航时、微型机和固定翼这些无人机提供开源飞控固件，让不同厂家的飞控板用同一套飞控逻辑。搜索描述是 “Open Source Flight Controller Firmware”。README 写支持 STM32 F4、F7、G4、H5 和 H7，另有开发者预览的 C5 和 N6，以及 AT32F435、APM32、RP2350，还有实验性的 ESP32 和 X32。搜索话题没有这些词，不跨到嵌入式。话题含 `flight-controller`。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：11894

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、FluxScope（自动控制完整，嵌入式一行）、lingbot-map-v2（自动控制完整，AI 一行）、lingbot-map（自动控制完整，AI 一行）、oomwoo（自动控制完整，嵌入式一行）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。除 `Aleksoid1978/MPC-BE` 的路径是 `docs/README.md` 外，文件名都是 `README.md`：`MehaanM/Operation-Phantom32`、`melihkoray/phosphor`、`boraiks/circuitplan.com`、`sunsky007007-tech/sky-memo`、`cyyself/esp32-euicc`、`ruvnet/RuView`、`raysan5/raylib`、`78/xiaozhi-esp32`、`lvgl/lvgl`、`arendst/Tasmota`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`Covex-Code/covex-neuron`、`DietrichGebert/ponytail`、`huggingface/transformers`、`langgenius/dify`、`Comfy-Org/ComfyUI`、`syssi/esphome-jk-bms`、`Finbuckle/Finbuckle.MultiTenant`、`Robbyant/lingbot-map-v2`、`walmfml88886666/go2-rule-based-inspection-navigation`、`ChengJiaAI/FluxScope`、`AtsushiSakai/PythonRobotics`、`Robbyant/lingbot-map`、`makerspet/oomwoo`、`betaflight/betaflight`、`SlashSci/slashsci-library`、`SicuWave/SicuSDK`。`Operation-Phantom32` 的攻击手法、模块清单和烧录命令未写入正文。`esp32-euicc` 的接线、烧录和身份配置未写入正文。`artex-forensics` 未读取 README，漏洞细节未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`Luminol`、`lumix-s5-all-in-one`、`dcent-os`、`cvs2-naomi-dc`、`Afterfield`、`OrthoSLAM`、`fake-sick-script-portable`、`sicterm`、`sich-firmware`、`Battery-Emulator`、`OpenDTU`、`dcmtk`、`SickChill`、`sicp`、`SickGear`、`Sico`、`SICK` 与 `langflow` 未读取 README，按搜索描述和名称词边界判断。`phosphor`、`sky-memo`、`circuitplan`、`RuView`、`raylib`、`xiaozhi`、`lvgl`、`Tasmota`、`sculta`、`opengame`、`mobile-agent-testers`、`covex-neuron`、`ponytail`、`transformers`、`dify`、`ComfyUI`、`esphome-jk-bms`、`lingbot-map-v2`、`go2`、`FluxScope`、`PythonRobotics`、`lingbot-map`、`oomwoo`、`betaflight` 的烧录、安装、装配、接线或运行步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 12 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 12 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 12 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`mksglu/context-mode` 38998→38999，`DietrichGebert/ponytail` 211890→211894，`cloudflare/security-audit-skill` 87001→87002，`twobirdsfly/Hentai-Park` 11560→11561，`KeygraphHQ/shannon` 53373→53374，`NousResearch/hermes-agent` 271642→271643，`shiyu-coder/Kronos` 49051→49052，`antoniaci/blackbird` 10830→10831，`abhinavxd/libredesk` 4162→4163。`koala73/worldmonitor`（94131，606）、`AlexsJones/llmfit`（40169，193）、`MervinPraison/PraisonAI`（10274，27）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 12 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`twobirdsfly/Hentai-Park`（11560，1651；跨平台成人内容客户端，内容分类不展开）、`DietrichGebert/ponytail`（211890，1323；“your AI agent” 是空格写法，不等于 `ai-agents`，页面描述没有 `llm`；常青因话题收录，见 C）、`mksglu/context-mode`（38998，1067；“coding agent's” 不等于 `ai-agents`，描述末尾的 Zero telemetry 不是 zephyr）、`cloudflare/security-audit-skill`（87001，835；“coding-agent skill” 不等于 `ai-agents`，没有 `llm`；审计步骤不写入正文）、`koala73/worldmonitor`（94131，606；实时地缘看板，描述里的 MCP 是裸 mcp，不是本次关键词）、`NousResearch/hermes-agent`（271642，579；“The agent that grows with you” 没有 `llm`，也不等于 `ai-agents`）、`abhinavxd/libredesk`（4162，247；自托管客服台）、`AlexsJones/llmfit`（40169，193；名称 `llmfit` 不等于 `llm`，描述没有 `llm`）、`KeygraphHQ/shannon`（53373，78；描述是面向网页应用和 API 的 AI 渗透测试，没有 `llm`，不等于 `ai-agents`；测试手法不写入正文）、`shiyu-coder/Kronos`（49051，65；金融市场的基础模型，描述没有 `llm`）、`antoniaci/blackbird`（10830，61；按用户名和邮箱查找社交账号的 OSINT 工具，没有领域词，检索方法不写入正文）、`MervinPraison/PraisonAI`（10274，27；“Private AI agents” 是空格写法，不等于 `ai-agents`，没有 `llm`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-14 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-14 stars:>2`。HTTP 200。`total_count=460`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`MehaanM/Operation-Phantom32`（402）、`melihkoray/phosphor`（294）、`boraiks/circuitplan.com`（291）、`sunsky007007-tech/sky-memo`（281）、`cyyself/esp32-euicc`（235）。窗口起点从 2026-11-13 移到 2026-11-14。昨日嵌入式最前的 `bve/OpenOSC` 创建于 `2026-11-13T14:02:01Z`，落在窗口外，昨日搜索总 star 是 1273，不猜它现在的总 star。昨日其余四条的 `created_at` 都不早于 2026-11-14，仍在结果里。昨日搜索总 star 是 Phantom32 353、phosphor 294、circuitplan 274、sky-memo 266。今日是 402、294、291、281。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`Phantom32` 的 `created_at` 为 `2026-11-14T22:05:21Z`，落在窗口起点当天。搜索描述这次仍点名攻击手法，README 仍写 1465 个模块和 2113 项测试；手法未写入正文。`phosphor` 两次搜索都是 294。`circuitplan` 靠话题 `esp32`。`sky-memo` 与 `phosphor` 的话题 `esp32-s3` 按词边界计入 esp32。`esp32-euicc` 昨日不在前 5，不猜它昨日的总 star；本次话题为空，靠仓库名和描述里的 `esp32`。另有 2 条一行：`alesha-pro/llm.asm`（7458，话题含 bare-metal，来自 AI 检索）和 `ChengJiaAI/FluxScope`（46，话题含 embedded，来自自动控制检索）。它们都不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-14 stars:>2`。HTTP 200。`total_count=2777`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（23386）、`alesha-pro/llm.asm`（7458）、`nexu-io/opengame`（6830）、`pierridotite/mobile-agent-testers`（4453）、`Covex-Code/covex-neuron`（3471）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。窗口起点从 2026-11-13 移到 2026-11-14。昨日前 5 的 `created_at` 都晚于 2026-11-13，没有因为窗口左移被排除。昨日搜索总 star 是 sculta 19522、llm.asm 7147、opengame 6773、mobile-agent-testers 4412、covex-neuron 3476。今日是 23386、7458、6830、4453、3471。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增；covex-neuron 从 3476 到 3471 是减少，也不写成取消的今日新增。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6。00 行的体积列这次没有写出字节数。04 到 06 行表格里写了体积，正文不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。`covex-neuron` 靠话题 `llm-inference` 计入 `llm`，话题里的 `vllm` 不等于 `llm`。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（767，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-14 stars:>2`。HTTP 200。`total_count=9`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 25。`total_count=9`，接口只给了前 5 条，第 6 到第 9 条未猜测。昨日 `total_count=8`。规则留下的 `slashsci-library` 经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 最高，其次是 6 星的 `SicuWave/SicuSDK`。其余三条都是 4 星：`SicTerm/sicterm`、`sichmesh/sich-firmware`、`SlashSci/slashsci-library`。三条 4 星的接口先后没有另存，未补查。昨日搜索里 fake-sick 是 19，本次仍是 19。昨日在 4 星一组里的 `Manas-H13/SIC-Ecommerce-MVK` 本次不在返回的 5 条里，不猜它现在的总 star。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，与碳化硅无关）、`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。README 标题是 SICUWAVE Python SDK，写的是托管和 AI API 的客户端，不是碳化硅器件）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-14 stars:>2`。HTTP 200。`total_count=94`，返回 5，规则保留 1，未命中 2，另有 2 条只命中嵌入式。剩余配额 23。规则留下的 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（318）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（119）、`Mut9u/dcent-os`（110）、`darkfibr/artex-forensics`（81）、`gibletto/cvs2-naomi-dc`（77）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-13 移到 2026-11-14。昨日搜索总 star 是 Luminol 306、lumix 117、artex 81、cvs2-naomi-dc 76，另有 `3DCodeFactory/3DCodeFactory` 73。今日是 318、119、110、81、77。这是两次搜索的总 star，没有 24 小时新增字段。`3DCodeFactory` 本次不在返回的 5 条里，不猜它现在的总 star。`dcent-os` 新进入返回的 5 条。
  - 人工剔除：`darkfibr/artex-forensics`（总 star 81）。搜索描述末尾是 “Blackfish Security LLC”，不是谐振变换器。本次没有读取它的 README。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不跨到 AI。`created_at` 为 `2026-11-14T21:27:55Z`，落在窗口起点当天。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（318）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。刷写和解锁步骤不写入正文。`gibletto/cvs2-naomi-dc`（77）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（119；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证和刷写步骤不写入正文）。`Mut9u/dcent-os`（110；搜索描述是替换矿机原厂固件并按本地遥测自动调芯片。名称里的 dc 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。刷写和调参步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-14 stars:>2`。HTTP 200。`total_count=102`，返回 5，规则保留 3，未命中 2。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（767）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）、`ChengJiaAI/FluxScope`（46）。`lingbot-map-v2` 昨日搜索是 765，本次是 767。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（767）、`go2-rule-based-inspection-navigation`（69）、`Sixxxb/Afterfield`（56）、`tum-vision/OrthoSLAM`（49）、`ChengJiaAI/FluxScope`（46）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-13 移到 2026-11-14。昨日在前 5 的 `jacobvm04/slam-dunk` 创建于 `2026-11-13T01:47:26Z`，落在窗口外，昨日搜索总 star 是 171，不猜它现在的总 star。`FluxScope` 创建于 `2026-11-16T15:17:35Z`，昨日不在返回的 5 条里，不猜它昨日的总 star。`Afterfield` 昨日搜索是 53，本次是 56。`OrthoSLAM` 昨日搜索是 49，本次仍是 49。
  - 名称和 topics 未命中：`Sixxxb/Afterfield`（总 star 56；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 49；名称 `OrthoSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述以 OrthoSLAM 开头，没有单独的 slam）。正文不收。

### C. 领域常青（`pushed:>=2026-12-07 stars:>3`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-07 stars:>3`。HTTP 200。`total_count=1381`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=1`、`per_page=5`，本页是总结果里按总 star 排序后的第 1 到第 5 条。本查询正文：`ruvnet/RuView`（107300）、`raysan5/raylib`（35979）、`78/xiaozhi-esp32`（34573）、`lvgl/lvgl`（25384）、`arendst/Tasmota`（25082）。上次第 1 页写在 2026-12-10 的报告里，当时是 RuView 106661、raylib 35953、xiaozhi-esp32 34415、lvgl 25354、Tasmota 25071。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`RuView` 的话题没有 `awesome`。`raylib` 的话题 `riscv` 不等于 `risc-v`。`lvgl` 的话题 `embedded-ui` 按词边界计入 `embedded`。`xiaozhi-esp32` 的话题 `mcp` 不是 AI 关键词，README 里的模型名不跨到 AI。`Tasmota` 的 README 写了 Modbus，搜索话题没有 `modbus`，不另开节。另有 1 条一行来自自动控制常青：`makerspet/oomwoo`（13383，话题含 esp32）。它不在本查询前 5。2026-12-10 第 1 页给它的一行是 13352，那也是当时的搜索总 star。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-07 stars:>3`。HTTP 200。`total_count=10591`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `DietrichGebert/ponytail`（211891）、`huggingface/transformers`（169794）、`langgenius/dify`（162992）、`Comfy-Org/ComfyUI`（151188）。按总 star，本页顺序是 ponytail、transformers、dify、langflow、ComfyUI。`page=1` 是总结果里的第 1 到第 5 条。`ponytail` 靠话题 `llm` 与 `ai-agents`。`transformers` 靠话题 `llm`、`pytorch` 与 `transformer`。`dify` 靠话题 `llm`。`ComfyUI` 靠话题 `pytorch` 与 `stable-diffusion`。上次第 1 页（2026-12-10）的正文是 transformers 169724、dify 162738、ComfyUI 150664。`ponytail` 新出现在本页最前。两处都是总 star，没有 24 小时字段。Trending 第一次解析的 ponytail 是 211890、stars today 1323，和这次搜索的 211891 各写各的。另有 2 条一行：`Robbyant/lingbot-map`（19623，话题含 computer-vision，来自自动控制常青）和 `Robbyant/lingbot-map-v2`（767，话题含 computer-vision，来自自动控制新项目）。它们都不在本查询前 5。2026-12-10 第 1 页给 lingbot-map 的一行是 19601。
  - 未命中：`langflow-ai/langflow`（总 star 157249；描述是 “AI-powered agents and workflows”，不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 dify 和 ComfyUI 之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-07 stars:>3`。HTTP 200。`total_count=40`，返回 5，规则保留 0，未命中 5。剩余配额 24。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条，不是失败。返回的 5 条按总 star 是 `SickChill/sickchill`（2449）、`source-academy/sicp`（1026）、`SickGear/SickGear`（809）、`microsoft/Sico`（328）、`Yuri-NagaSaki/SICK`（256）。星数各不相同，顺序由总 star 决定。名称词边界都没有命中 `sic`，本页没有以功率器件为最贴近领域的完整条目。上次第 1 页（2026-12-10）剔除后也为空。`microsoft/Sico` 的话题含 `llm`，但不在 AI 常青前 5，不跨节。
  - 名称词边界未命中：`sickchill`（2449；名称 `SickChill` 不等于 `sic`。搜索描述是 “Less rage, more chill.”）、`sicp`（1026；名称 `sicp` 里 sic 后面还有字母，不等于 `sic`。搜索描述是 SICP 教材的 XML 源）、`SickGear`（809；名称 `SickGear` 不等于 `sic`。搜索描述是 Sick-Beard 的电视自动化分支）、`Sico`（328；名称 `Sico` 不等于 `sic`。搜索描述是企业数字工人平台。话题含 `llm`，不在 AI 前 5）、`SICK`（256；名称 `SICK` 不等于 `sic`。搜索描述是 “Server Info & Check Kit”）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-07 stars:>3`。HTTP 200。`total_count=434`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 22。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条。规则留下的 `Finbuckle.MultiTenant` 经人工剔除后，本查询完整条目是 `syssi/esphome-jk-bms`（1071）。按总 star，本查询本页顺序是 `dalathegreat/Battery-Emulator`（3081）、`tbnobody/OpenDTU`（2221）、`Finbuckle/Finbuckle.MultiTenant`（1637）、`syssi/esphome-jk-bms`（1071）、`DCMTK/dcmtk`（922）。星数各不相同，顺序由总 star 决定。上次第 1 页（2026-12-10）剔除后没有完整条目。2026-12-07 报告里第 2 页的 esphome-jk-bms 搜索总 star 是 1065，本次第 1 页是 1071。两处都是总 star，没有 24 小时字段。搜索描述写监测并控制，README 开头只写监测。话题 `jikong-bms` 按词边界计入 `bms`。
  - 人工剔除：`Finbuckle/Finbuckle.MultiTenant`（总 star 1637）。搜索描述末尾是 “Finbuckle LLC”，不是谐振变换器。README 版本标记是 11.0.3，并写本发行支持 .NET 11。正文不收。
  - 名称和搜索描述未命中电力电子：`Battery-Emulator`（3081；描述里的 `inverters` 是复数，不等于 `inverter`）、`dcmtk`（922；名称里的 dcm 不等于 `dc-dc`，描述是 DCMTK 的官方镜像）。`OpenDTU`（2221；描述里的 `Inverters` 是复数，不等于 `inverter`。话题含 `esp32`，描述里的 ESP32 也计入嵌入式，但不在嵌入式常青前 5，不跨节）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-07 stars:>3`。HTTP 200。`total_count=285`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。人工剔除播放器之后，正文保留 `AtsushiSakai/PythonRobotics`（31103）、`Robbyant/lingbot-map`（19623）、`makerspet/oomwoo`（13383）、`betaflight/betaflight`（11894）。按总 star，本查询本页顺序是 PythonRobotics、lingbot-map、oomwoo、betaflight、MPC-BE。`page=1` 是总结果里的第 1 到第 5 条。上次第 1 页（2026-12-10）的正文是 PythonRobotics 31077、lingbot-map 19601、oomwoo 13352、betaflight 11885。同一批仓库，两处都是总 star，没有 24 小时字段。`lingbot-map` 同时命中 AI 的 computer-vision，完整条目在这里。`oomwoo` 同时命中嵌入式的 esp32，完整条目在这里。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Aleksoid1978/MPC-BE`（总 star 4826；名称命中 `mpc`）。搜索描述写的是 Windows 上的通用音视频播放器。README API 返回的路径是 `docs/README.md`。这不是模型预测控制。正文不收。

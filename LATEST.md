# GitHub 领域日报 · 2026-12-15

生成时间：2026-12-15 07:32（北京时间）。数据拉取开始于 2026-12-15 07:32:09（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-15（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-08 及之后有推送、总 star > 3。轮换页 `page = (当年第 349 天 mod 4) + 1 = 2`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 6 到第 10 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替编程代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender。领域：AI。总 star 26108，没有 24 小时新增数据。它仍是近 30 天新项目里星数最高的命中仓库。
2. [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub) 把一块 Waveshare ESP32-S3 触控屏做成桌上的状态板，由 Windows 上的小程序送来电脑负载、日历和正在播放的内容，时钟和天气在电脑关掉之后仍能显示。领域：嵌入式 Embedded。总 star 225，没有 24 小时新增数据。窗口左移后，它重新进入嵌入式新项目前 5。
3. [Barnabe-Zihan-Ding/8051-stepper-motor-controller](https://github.com/Barnabe-Zihan-Ding/8051-stepper-motor-controller) 用 8051 做一台四按键的步进电机控制器，在仿真里核对轴速跟不跟得上给定的三档转速。领域：自动控制 Control。总 star 51，没有 24 小时新增数据。它是这次新进入自动控制新项目返回结果的仓库。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park)，stars today 3388，是跨平台成人内容客户端，名称和描述都没有领域关键词，内容分类不展开。第二高的是 [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)，stars today 1923；页面描述是开源的 AI 视频编辑器，其中的 AI 是弱词，没有 `llm`，所以 A 不收。昨日嵌入式新项目最前的 [MehaanM/Operation-Phantom32](https://github.com/MehaanM/Operation-Phantom32) 创建于 2026-11-14，落在本次窗口外，昨日搜索总 star 是 402，不猜它现在的总 star。昨日 AI 新项目里的 [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron) 仍在窗口内，但不在本次前 5，昨日搜索总 star 是 3471，同样不猜。昨日自动控制新项目里的 [ChengJiaAI/FluxScope](https://github.com/ChengJiaAI/FluxScope) 创建于 2026-11-16，仍在窗口内，但不在本次前 5，昨日搜索总 star 是 46，不猜。

## A. 今日热度

Trending 页面解析到 13 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 13 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案；16 张手绘图来自 CGHD，17 张计算机绘图来自 Wikimedia Commons、GitHub 和 OSHWLab。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、105 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：299
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏。VirusTotal 徽章仍写 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。设置里的语言是英语或土耳其语。话题含 `esp32` 与 `esp32-s3`。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：297
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；没有网络时录音留在卡上，队列每 30 秒再试一条，三次尝试后改名为 `failedNNN`、不再占队列，音频不删。三分钟没有按键、也没有翻页，就进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 `esp32` 与 `esp32-s3`；话题里的 `ai` 不是本次关键词。README 里出现的模型名不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：285
- [cyyself/esp32-euicc](https://github.com/cyyself/esp32-euicc)
  - 说明：把一块 ESP32-S3 或 ESP32-C6 做成测试用的 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上，让本机配置文件管理器按 eSIM 的流程下载、启用、停用和删除配置，启用后的配置仍按普通 UICC 工作。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 写规范是 GSMA SGP.22 v2.2.2，卡上带的是公开的 SGP.26 测试证书；运营商的生产 SM-DP+ 不接受这张卡，所以装不上运营商发给普通 eSIM 手机的正式配置。要求写的是 ESP-IDF v6.1，并写 ESP32 只有 3.3 V。话题为空，靠仓库名和描述里的 `esp32` 计入。接线、烧录和身份配置不写入正文。`created_at` 为 `2026-11-29T17:10:29Z`。
  - 领域：嵌入式 Embedded
  - 总 star：241
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看时间、天气、日历、正在播放的内容、电脑的 CPU 和 GPU，以及 Claude Code 的用量；也可以按屏幕上的按钮去开电脑上的程序。搜索描述还点了 Steam 和 3D 打印机，数据由一台 Windows 上的配套程序经 Wi-Fi 送来。README 写这块板是 4.3B，800×480、电容触摸，别的板子接线不同、不能直接用；板上固件是 ESP-IDF 加 LVGL，时钟和天气在电脑关掉之后仍由板子自己显示。要求写 ESP-IDF v5.5，并且只能加入 2.4 GHz 的 Wi-Fi。搜索接口的语言字段是 Python，对应的是那台 Windows 配套程序。话题为空，靠描述里的 `esp32` 计入。README 里出现的 Claude Code、Codex 不在搜索描述的 `llm` 词边界上，话题也没有 `llm`，不跨到 AI。安装和配网步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：225
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：8183。这条来自 AI 新项目检索，不在嵌入式本查询前 5。
- [Barnabe-Zihan-Ding/8051-stepper-motor-controller](https://github.com/Barnabe-Zihan-Ding/8051-stepper-motor-controller) — 见下方「自动控制」完整条目。话题含 embedded 与 firmware，此处不展开。领域：嵌入式 Embedded。总 star：51。这条来自自动控制新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token、通过率和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：26108
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；同一张表把 12.2K 上下文写成 134.8 tok/s，并写 11.3K 上下文是 121.7 tok/s。64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行这次表格里写了体积，正文不展开这三行。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：8183
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：6907
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个 Claude Code 代理在 GitHub 免费运行器上的 iOS 模拟器和 Android 模拟器里同时试用手机应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个代理、20 部手机。README 页首视频说明写那一次 LocalSend 录屏用了 14 种语言、一共报了 103 个问题；正文表格把同一次 LocalSend 写成 20 部手机、14 种语言、46 个不同缺陷、69 分钟、4.62 美元。另写每次大约每个手机 0.15 到 0.55 美元。这些是 README 对那次演示和那些运行的说法，不是本次实测。话题含 `llm` 与 `ai-agents`。许可证是 MIT。安装和启动命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：4565
- [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)
  - 说明：边录屏幕边说话，把转录、关键时刻和截图交给 Claude Code、Codex 或 Cursor 这一类编程代理，让它们能对着一段录像回答，而不必只靠文字描述。搜索描述是 “Open-source, AI-native screen recorder”。README 写 AREC 是开放格式、版本 1.4，许可证徽章是 Apache-2.0。自托管一节写录制、转录、截图和 AREC 留在本机目录。桌面应用那一节写需要 Rust 1.88 或更新、Node.js 20.19 或更新；另一处命令行说明写 Node.js 18.17 或更新。话题含 `ai-agents`。话题里的 `mcp-server` 不是本次 AI 关键词，不另计。安装命令不写入正文。`created_at` 为 `2026-11-22T16:08:49Z`。
  - 领域：AI
  - 总 star：3818
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：772。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：边走边把多相机的画面收成一条可以事后再巩固的三维轨迹，用来比较在线重建和离线方法在整段路程上的偏差。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 的表 2 仍写序列平均、Sim(3) 对齐后的绝对轨迹误差：KITTI 17.56 米、VBR 17.01 米、Oxford Spires 6.17 米，覆盖全部 11 条 KITTI、7 条 VBR 和 10 条 Oxford Spires 全程。这些是技术报告里的数字，不是本次实测。许可证徽章是 CC BY-NC 4.0，arXiv 是 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。话题里的 `3d-vision` 不等于 `computer-vision`。运行步骤不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：772
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：让 Unitree Go2 按事先量好的地图和规则路线做室内外巡检，而不是每次都重新学一条路。搜索描述是 “Rule-based navigation for indoor and outdoor quadruped inspection”。README 写监督流程用测得的 LIO-SAM 地图、两层几何约束和 Dijkstra 路线，并连到录好的轨迹和巡检照片。室内回放写 22/22 张采集都对上了。同一页写仿真在记录到的接触时刻 193.258 秒结束，那时完成了 22 次观察里的 4 次；另外两段实地录像写的是等障碍让开再继续，或倒车绕过一直堵着的地方。这些是 README 对那些记录的说法，不是本次实测。话题含 `slam`。路线和约束的具体参数不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69
- [Barnabe-Zihan-Ding/8051-stepper-motor-controller](https://github.com/Barnabe-Zihan-Ding/8051-stepper-motor-controller)
  - 说明：用一块 8051 和四个按键去起停、换向、换挡一台 5 V 单极性步进电机，并在仿真里核对轴的转速跟不跟得上 5、15、30 转每分这三档。搜索描述是 “An 8051 half-step motor controller with a runnable Proteus circuit, Keil C51 firmware and measured shaft-speed verification.” README 写固件是给 STC89C52 的 C51，Proteus 工程用兼容的 AT89C52、12 MHz；两位数码管分别显示档位和运动状态。六种运动状态里，绝对相对误差最大写成 1.169%。转速表写 1 档目标 5 转每分、正向轴 5.000、反向 4.984；2 档目标 15、正向 15.175、反向 15.078；3 档目标 30、正向 30.334、反向 29.884。这些是 README 里 Proteus 测量的数字，不是本次实测。作者写这是微控制器课程里做完后公开的设计，带可运行电路和核对脚本，不是公开课清单。徽章是 v1.0.0，许可证是 MIT。话题含 `motor-control`，所以完整条目放在自动控制；话题含 `embedded` 与 `firmware`，嵌入式一节一行带过。仿真操作步骤不写入正文。`created_at` 为 `2026-12-07T18:21:30Z`。
  - 领域：自动控制 Control
  - 总 star：51

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 2 页，本页是各查询按总 star 排序后的第 6 到第 10 条。

### 嵌入式 Embedded

- [wled/WLED](https://github.com/wled/WLED)
  - 说明：用 ESP32 经 Wi-Fi 控制可寻址的彩色灯带、二维灯阵和 HUB75 面板。搜索描述写控制 WS2812B 等数字 RGB 灯。README 写有 200 多种内置效果。文件名是 `readme.md`，全文没有 ESP8266，话题仍含 `esp8266`。话题含 `esp32`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：19226
- [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo)
  - 说明：把 Go 程序编译到单片机、WebAssembly 和体积更小的命令行工具上。搜索描述写基于 LLVM。话题含 `esp32` 与 `stm32`。示例代码不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：18234
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)
  - 说明：让 Arduino 的写法和库能用在乐鑫 ESP32 系列芯片上。搜索描述是 “Arduino core for the ESP32 family of SoCs”。README 的芯片表把 ESP32、ESP32-C3、ESP32-C5、ESP32-C6、ESP32-H2、ESP32-P4、ESP32-S2、ESP32-S3、ESP32-S31 标成稳定支持；ESP32-C2 和 ESP32-C61 也支持，但要换成另一种构建方式。构建步骤不写入正文。话题含 `esp32`。
  - 领域：嵌入式 Embedded
  - 总 star：17999
- [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)
  - 说明：给 RepRap 一类的 3D 打印机提供固件，同一套代码兼顾 8 位和 32 位控制板。搜索描述写很多商品打印机出厂就带 Marlin。README 写 2.1 支持 32 位 ARM 和 8 位 AVR，最多 9 个联动轴、8 个挤出机，并写明当前这个分支是 2.1.x 的补丁分支，标题下写 “Not for production use. Use with caution!”。话题含 `esp32` 与 `firmware`。配置步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17709
- [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr)
  - 说明：面向资源受限设备的实时操作系统，从简单传感器做到物联网网关。搜索描述写它是可扩展、面向安全的 RTOS。README 写内核覆盖 ARM Cortex-A、Cortex-R、Cortex-M，以及 Intel x86、ARC、Xtensa、RISC-V、SPARC 和 MIPS。文件名是 `README.rst`。话题含 `embedded`、`rtos`、`zephyr` 与 `mcu`。构建步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17349
- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：734。这条来自电力电子常青检索，不在嵌入式本查询前 5。
- [sascha432/trailing_edge_dimmer](https://github.com/sascha432/trailing_edge_dimmer) — 见下方「功率器件」完整条目。话题含 firmware，此处不展开。领域：嵌入式 Embedded。总 star：31。这条来自功率器件常青检索，不在嵌入式本查询前 5。

### AI

- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
  - 说明：给编程代理一套做公司网站的技能，用同一套版式、真实照片和浏览器检查，避免交上一页看不出行业的通用落地页。搜索描述写的是艺术方向、参考图和浏览器检查。README 写版本是 tasteskill 2.5.1，并在页首放了 TasteCode：把这项技能做成带设计代理的桌面程序。检查步骤写桌面宽度 1440，并在 1440、1024、768、390 上渲染；检查器表还多了 820。这些宽度是 README 的说法。话题含 `ai-agents`。安装命令不写入正文。
  - 领域：AI
  - 总 star：129307
- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行。搜索描述是 “AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI”。README 写需要 Node.js 22.19 或更新。话题为空，靠描述里的 LLM 计入。安装命令不写入正文。
  - 领域：AI
  - 总 star：127154
- [browser-use/browser-use](https://github.com/browser-use/browser-use)
  - 说明：给代理准备一套浏览器基础设施，让它在真实页面上完成任务，而不必为每个网站另写一套点击脚本。搜索描述写 Stealth Bench V2 上 90.5%、7 家里排第 1。README 写 2026-12-08 的同一基准是 97.6%，并另写 BrowserArena 91%、ComputeSDK 97%。这些是仓库自己的说法，不是本次实测。安装说明把版本钉成 `browser-use==1.0.12`。话题含 `llm` 与 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。绕过检测的做法不写入正文。
  - 领域：AI
  - 总 star：123478

### 功率器件 Power Devices

- [sascha432/trailing_edge_dimmer](https://github.com/sascha432/trailing_edge_dimmer)
  - 说明：给市电灯具做一套后沿或前沿调光固件，用 MOSFET、晶体管或可控硅在过零点附近切出很多档亮度，并带原理图和电路板。搜索描述写的是 “trailing/leading edge MOSFET/BJT/TRIAC dimmer”，并写包含原理图和 PCB。README 写 60 Hz 有 16666 档、50 Hz 有 20000 档，最多 8 个通道，50/60 Hz 自动判断，后沿和前沿可以改、不必重刷固件；可控硅只能做前沿。变更记录指向 v2.2.3。Wi-Fi 更新那一节写用的是 ATmega328P、8 MHz，由另一份 ESP8266 固件经 STK500v1 去编程。README 后文把器件写成 MOSFETs、IGBTs、BJTs 和 TRIACs；IGBTs 是复数，不等于 `igbt`，分类靠话题 `mosfet` 和搜索描述里的 MOSFET。话题含 `firmware`，嵌入式一节一行带过。话题里的 `esp8266` 不等于 `esp32`，不因此再开一节。补丁和烧录步骤不写入正文。
  - 领域：功率器件 Power Devices
  - 总 star：31

### 电力电子电源 Power Supply

- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)
  - 说明：把阳光电源的逆变器接到 Home Assistant，读运行数据，也能对能量管理做设置，而不必等厂家做一个完整集成。搜索描述列出 SH*RT（SH10RT）、SHx.RS（SH3.RS）、SH*K（SH4K6）和 SxT（S20T）。README 写 2026-11-07 起，用来替换这份 YAML 的正式集成放在 `proper-ha-integration` 分支，目标是 2026 年 12 月；在那之前这份 YAML 继续维护，实体 ID 会保留。同一页写主要在一台经网线连接的 SH10RT 上测试。话题含 `inverter`，所以完整条目放在电力电子；话题含 `modbus`，嵌入式一节一行带过。配置步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：734

### 自动控制 Control

- [MichaelGrupp/evo](https://github.com/MichaelGrupp/evo)
  - 说明：用一套 Python 工具比较里程计和 SLAM 算出来的轨迹，看谁更接近真值。搜索描述写的就是轨迹评估。README 写支持 TUM、KITTI、EuRoC，以及 ROS 和 ROS 2 的 bag，并写当前版本需要 Python 3.11 及以上。话题含 `ros2` 与 `slam`。示例命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：4388
- [introlab/rtabmap](https://github.com/introlab/rtabmap)
  - 说明：做同时定位与建图的库，也可以当成独立程序跑。搜索描述是 “RTAB-Map library and standalone application”。README 写 ROS 的用法在另一个仓库 rtabmap_ros：ROS 2 的文档和演示在 `ros2` 分支，ROS 1（Noetic）在 `master` 分支。发行表里列了 Humble、Iron（EOL）、Jazzy、Kilted、Lyrical 和 Rolling。话题含 `ros2` 与 `slam`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：4166
- [luigifreda/pyslam](https://github.com/luigifreda/pyslam)
  - 说明：在一套 Python 环境里串起视觉 SLAM，单目、双目和 RGB-D 都能跑，并换用不同的局部特征、回环和稠密重建，用来试流水线而不是只跑一个固定算法。搜索描述写的就是这条混合 Python/C++ 流水线。README 标题是 v2.16.0。话题含 `slam`。安装和数据集路径不写入正文。
  - 领域：自动控制 Control
  - 总 star：3456

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式新项目一行）、8051 步进电机控制器（自动控制完整，嵌入式新项目一行）、trailing_edge_dimmer（功率器件完整，嵌入式常青一行）、Sungrow（电力电子完整，嵌入式常青一行）、lingbot-map-v2（自动控制完整，AI 新项目一行）。同一领域不再写第二行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。除 `wled/WLED` 的文件名是 `readme.md`、`zephyrproject-rtos/zephyr` 的文件名是 `README.rst` 外，文件名都是 `README.md`：`boraiks/circuitplan.com`、`melihkoray/phosphor`、`sunsky007007-tech/sky-memo`、`cyyself/esp32-euicc`、`zacharyinserra/deskhub`、`tinygo-org/tinygo`、`espressif/arduino-esp32`、`MarlinFirmware/Marlin`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`clipy-recorder/clipy`、`Leonxlnx/taste-skill`、`earendil-works/pi`、`browser-use/browser-use`、`sascha432/trailing_edge_dimmer`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`Robbyant/lingbot-map-v2`、`walmfml88886666/go2-rule-based-inspection-navigation`、`Barnabe-Zihan-Ding/8051-stepper-motor-controller`、`MichaelGrupp/evo`、`introlab/rtabmap`、`luigifreda/pyslam`、`SlashSci/slashsci-library`、`rmingon/Cogless`。`esp32-euicc` 的接线、烧录和身份配置未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`browser-use` 绕过检测的做法未写入正文。`circuitplan`、`phosphor`、`sky-memo`、`deskhub`、`WLED`、`tinygo`、`arduino-esp32`、`Marlin`、`zephyr`、`sculta`、`opengame`、`mobile-agent-testers`、`clipy`、`taste-skill`、`pi`、`trailing_edge_dimmer`、`Sungrow`、`lingbot-map-v2`、`go2`、`8051`、`evo`、`rtabmap`、`pyslam` 的烧录、安装、配网、装配或运行步骤未写入正文。`Luminol`、`lumix-s5-all-in-one`、`dcent-os`、`cvs2-naomi-dc`、`3DCodeFactory`、`Afterfield`、`OrthoSLAM`、`fake-sick-script-portable`、`SicuSDK`、`sicterm`、`sich-firmware`、`siconos`、`hexlet-sicp`、`SICAR`、`dcmtk`、`DCGM`、`dcrd`、`web-dc-api`、`vedderb/bldc`、`awesome-llm-apps`、`awesome-robotics-libraries`、`impeccable` 未读取 README，按搜索描述和名称词边界判断。`dcent-os` 的刷写和调参未写入正文。`Cogless` 读了 README 以确认 MOSFET 是复数，原理图和固件步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 13 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 13 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 13 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`heygen-com/hyperframes` 104047→104052，`mksglu/context-mode` 40282→40285，`abhinavxd/libredesk` 4931→4934，`horizon-rust/horizon` 12846→12848，`openai/skills` 29835→29837，`Alishahryar1/free-claude-code` 79987→79989，`twobirdsfly/Hentai-Park` 14876→14878，`qbittorrent/qBittorrent` 42587→42588，`openai/openai-cookbook` 78101→78102，`Genymobile/scrcpy` 157762→157764。`AlexsJones/llmfit`（40729，553）、`KeygraphHQ/shannon`（54042，672）、`NousResearch/hermes-agent`（272272，676）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 13 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`twobirdsfly/Hentai-Park`（14876，3388；跨平台成人内容客户端，内容分类不展开）、`heygen-com/hyperframes`（104047，1923；开源 AI 视频编辑器，AI 是弱词，没有 `llm`）、`mksglu/context-mode`（40282，1524；“coding agent's” 不等于 `ai-agents`，描述末尾的 Zero telemetry 不是 zephyr）、`abhinavxd/libredesk`（4931，773；自托管客服台）、`NousResearch/hermes-agent`（272272，676；“The agent that grows with you” 没有 `llm`，也不等于 `ai-agents`）、`KeygraphHQ/shannon`（54042，672；描述是面向网页应用和 API 的 AI 渗透测试，没有 `llm`，不等于 `ai-agents`；测试手法不写入正文）、`AlexsJones/llmfit`（40729，553；名称 `llmfit` 不等于 `llm`，描述没有 `llm`）、`Alishahryar1/free-claude-code`（79987，500；描述没有 `llm`，也不等于 `ai-agents`）、`Genymobile/scrcpy`（157762，310；在电脑上显示并操作安卓设备，描述里的 control 不是领域关键词）、`openai/skills`（29835，185；Codex 的技能目录，没有 `llm`，也不等于 `ai-agents`）、`horizon-rust/horizon`（12846，131；用 Rust 重写的 Minecraft）、`qbittorrent/qBittorrent`（42587，110；BitTorrent 客户端）、`openai/openai-cookbook`（78101，70；OpenAI API 的示例和指南，描述没有 `llm`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-15 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-15 stars:>2`。HTTP 200。`total_count=459`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`boraiks/circuitplan.com`（299）、`melihkoray/phosphor`（297）、`sunsky007007-tech/sky-memo`（285）、`cyyself/esp32-euicc`（241）、`zacharyinserra/deskhub`（225）。窗口起点从 2026-11-14 移到 2026-11-15。昨日嵌入式最前的 `MehaanM/Operation-Phantom32` 创建于 `2026-11-14T22:05:21Z`，落在窗口外，昨日搜索总 star 是 402，不猜它现在的总 star。昨日其余四条的 `created_at` 都不早于 2026-11-15，仍在结果里。昨日搜索总 star 是 circuitplan 291、phosphor 294、sky-memo 281、esp32-euicc 235。今日是 299、297、285、241。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`deskhub` 昨日不在前 5，不猜它昨日的总 star；本次话题为空，靠描述里的 `esp32`。`circuitplan` 的照片准确率改成了大约 97%，表内 F1 是零件 95.5%/97.0%、连线 98.1%/96.6%，不再沿用昨日报告里的手绘约 96%、计算机绘图约 98%。另有 2 条一行：`alesha-pro/llm.asm`（8183，话题含 bare-metal，来自 AI 检索）和 `Barnabe-Zihan-Ding/8051-stepper-motor-controller`（51，话题含 embedded 与 firmware，来自自动控制检索）。它们都不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-15 stars:>2`。HTTP 200。`total_count=2854`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（26108）、`alesha-pro/llm.asm`（8183）、`nexu-io/opengame`（6907）、`pierridotite/mobile-agent-testers`（4565）、`clipy-recorder/clipy`（3818）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。窗口起点从 2026-11-14 移到 2026-11-15。昨日前 5 的 `created_at` 都晚于 2026-11-14，没有因为窗口左移被排除。昨日搜索总 star 是 sculta 23386、llm.asm 7458、opengame 6830、mobile-agent-testers 4453、covex-neuron 3471。今日前四条是 26108、8183、6907、4565，第五条换成 clipy 3818。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`Covex-Code/covex-neuron` 创建于 `2026-12-05T14:06:06Z`，仍在窗口内，但不在本次前 5，昨日搜索总 star 是 3471，不猜它现在的总 star。`clipy` 昨日不在前 5，不猜它昨日的总 star；本次靠话题 `ai-agents`。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6；同一张表另写 12.2K 上下文 134.8 tok/s。00 行的体积列这次没有写出字节数。04 到 06 行表格里写了体积，正文不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（772，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-15 stars:>2`。HTTP 200。`total_count=9`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 25。`total_count=9`，接口只给了前 5 条，第 6 到第 9 条未猜测。昨日 `total_count` 也是 9。规则留下的 `slashsci-library` 经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 最高，其次是 6 星的 `SicuWave/SicuSDK`。其余三条都是 4 星：`SicTerm/sicterm`、`sichmesh/sich-firmware`、`SlashSci/slashsci-library`。三条 4 星的接口先后没有另存，未补查。昨日搜索里这五条也是 19、6、4、4、4。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`created_at` 为 `2026-11-22T15:54:05Z`。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，与碳化硅无关）、`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-15 stars:>2`。HTTP 200。`total_count=97`，返回 5，规则保留 0，未命中 3，另有 2 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（327）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（122）、`Mut9u/dcent-os`（110）、`gibletto/cvs2-naomi-dc`（86）、`3DCodeFactory/3DCodeFactory`（77）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-14 移到 2026-11-15。昨日搜索总 star 是 Luminol 318、lumix 119、dcent-os 110、artex-forensics 81、cvs2-naomi-dc 77。今日是 327、122、110、86、77。这是两次搜索的总 star，没有 24 小时新增字段。`darkfibr/artex-forensics` 的 `created_at` 为 `2026-11-14T21:27:55Z`，落在窗口外，昨日搜索总 star 是 81，不猜它现在的总 star。`3DCodeFactory` 重新进入返回的 5 条。2026-12-14 的检索里它不在返回的 5 条，当时没有猜测总 star，本次搜索是 77。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（327）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。刷写和解锁步骤不写入正文。`gibletto/cvs2-naomi-dc`（86）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`3DCodeFactory/3DCodeFactory`（77；搜索描述是 “Scaling Training Data for 3D Code Agents”。“3D Code Agents” 是空格写法，不等于 `ai-agents`，也不命中电力电子）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（122；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证和刷写步骤不写入正文）。`Mut9u/dcent-os`（110；搜索描述是替换矿机原厂固件并按本地遥测自动调芯片。名称里的 dc 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。刷写和调参步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-15 stars:>2`。HTTP 200。`total_count=101`，返回 5，规则保留 3，未命中 2。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（772）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）、`Barnabe-Zihan-Ding/8051-stepper-motor-controller`（51）。`lingbot-map-v2` 昨日搜索是 767，本次是 772。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（772）、`go2-rule-based-inspection-navigation`（69）、`Sixxxb/Afterfield`（59）、`8051-stepper-motor-controller`（51）、`tum-vision/OrthoSLAM`（50）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-14 移到 2026-11-15。`ChengJiaAI/FluxScope` 创建于 `2026-11-16T15:17:35Z`，仍在窗口内，但不在返回的 5 条里，昨日搜索总 star 是 46，不猜它现在的总 star。`8051-stepper-motor-controller` 创建于 `2026-12-07T18:21:30Z`，新进入返回的 5 条。`Afterfield` 昨日搜索是 56，本次是 59。`OrthoSLAM` 昨日搜索是 49，本次是 50。
  - 名称和 topics 未命中：`Sixxxb/Afterfield`（总 star 59；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 50；名称 `OrthoSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述以 OrthoSLAM 开头，没有单独的 slam）。正文不收。

### C. 领域常青（`pushed:>=2026-12-08 stars:>3`，`sort=stars`，`per_page=5`，`page=2`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-08 stars:>3`。HTTP 200。`total_count=1396`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=2`、`per_page=5`，本页是总结果里按总 star 排序后的第 6 到第 10 条。本查询正文：`wled/WLED`（19226）、`tinygo-org/tinygo`（18234）、`espressif/arduino-esp32`（17999）、`MarlinFirmware/Marlin`（17709）、`zephyrproject-rtos/zephyr`（17349）。上次第 2 页写在 2026-12-11 的报告里，当时是 WLED 19207、tinygo 18215、arduino-esp32 17969、Marlin 17708、zephyr 17312。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`WLED` 的文件名是 `readme.md`，全文没有 ESP8266，话题仍含 `esp8266`。`zephyr` 的文件名是 `README.rst`。另有 2 条一行来自其它检索：`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（734，话题含 modbus，来自电力电子常青）和 `sascha432/trailing_edge_dimmer`（31，话题含 firmware，来自功率器件常青）。它们都不在本查询前 5。2026-12-11 第 2 页给 Sungrow 的一行是 732，那也是当时的搜索总 star。`llm.asm` 和 8051 步进电机控制器的一行写在嵌入式新项目，不在常青节再写。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-08 stars:>3`。HTTP 200。`total_count=10582`，返回 5，规则保留 3，未命中 1，排除清单 1。剩余配额 26。正文保留 `Leonxlnx/taste-skill`（129307）、`earendil-works/pi`（127154）、`browser-use/browser-use`（123478）。按总 star，本页顺序是 awesome-llm-apps、taste-skill、pi、impeccable、browser-use。`page=2` 是总结果里的第 6 到第 10 条。`taste-skill` 靠话题 `ai-agents`。`pi` 靠描述里的 LLM，话题为空。`browser-use` 靠话题 `llm` 与 `ai-agents`。上次第 2 页（2026-12-11）的正文是 taste-skill 127982、pi 126612、browser-use 123201。同一批三份仓库，两处都是总 star，没有 24 小时字段。`lingbot-map-v2` 的一行写在 AI 新项目，不在常青节再写。
  - 清单类排除：`Shubhamsaboo/awesome-llm-apps`（总 star 148095；名称含 awesome，搜索描述是 “100+ AI Agents, Agent Skills and RAG Apps”。脚本已按 awesome 排除。它的总 star 在本页最高，夹在更前面的第 1 页和 taste-skill 之间）。
  - 未命中：`pbakaus/impeccable`（总 star 126559；描述是 “The design vocabulary for your coding agent”，不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 pi 和 browser-use 之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-08 stars:>3`。HTTP 200。`total_count=42`，返回 5，规则保留 1，未命中 3，另有 1 条命中嵌入式和自动控制、不命中功率器件。剩余配额 24。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条，不是失败。本页完整条目是 `sascha432/trailing_edge_dimmer`（31）。按总 star，本页顺序是 `siconos/siconos`（189）、`hexlet-volunteers/hexlet-sicp`（113）、`urbanogilson/SICAR`（104）、`rmingon/Cogless`（35）、`trailing_edge_dimmer`（31）。星数各不相同，顺序由总 star 决定。
  - 名称词边界未命中：`siconos`（189；名称 `siconos` 不等于 `sic`。搜索描述是非光滑动力系统的仿真框架）、`hexlet-sicp`（113；名称 `sicp` 里 sic 后面还有字母，不等于 `sic`。搜索描述是用来跟读 SICP 的进度服务）、`SICAR`（104；名称 `SICAR` 里 sic 后面还有字母，不等于 `sic`。搜索描述是获取 SICAR 文件的工具）。
  - 不跨节：`rmingon/Cogless`（总 star 35）。搜索描述写的是一块开源无刷电调：WCH CH32M007、六只 MOSFET、45×40 mm，无感六步换相，实验性 FOC。`MOSFETs` 是复数，不等于 `mosfet`，所以不归入功率器件。话题含 `risc-v`、`foc`、`motor-control`，脚本因此命中嵌入式和自动控制，但它不在这两个领域本页的前 5，不跨节。README 确认标题是单芯片无刷电调，器件仍写成 six MOSFETs。原理图和固件步骤不写入正文。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-08 stars:>3`。HTTP 200。`total_count=437`，返回 5，规则保留 1，未命中 4。剩余配额 22。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。本查询完整条目是 `mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（734）。按总 star，本页顺序是 `DCMTK/dcmtk`（923）、`NVIDIA/DCGM`（830）、`decred/dcrd`（778）、`dcnetio/web-dc-api`（749）、`Sungrow`（734）。星数各不相同，顺序由总 star 决定。上次第 2 页（2026-12-11）的 Sungrow 搜索总 star 是 732，本次是 734。两处都是总 star，没有 24 小时字段。正式集成目标仍是 2026 年 12 月，实体 ID 仍写明保留。昨日第 1 页上的 `Battery-Emulator`、`OpenDTU`、`Finbuckle.MultiTenant`、`esphome-jk-bms` 不在本次第 2 页，不猜它们现在的总 star。
  - 名称和搜索描述未命中电力电子：`dcmtk`（923；名称里的 dcm 不等于 `dc-dc`，描述是 DCMTK 的官方镜像）、`DCGM`（830；名称里的 dc 不等于 `dc-dc`，描述是 NVIDIA 数据中心 GPU 管理）、`dcrd`（778；名称里的 dc 不等于 `dc-dc`，描述是 Decred 的 Go 实现）、`web-dc-api`（749；名称里的 dc 不等于 `dc-dc`。搜索描述是去中心化 Web 开发 SDK，其中的「智能体」不等于 `ai-agents`）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-08 stars:>3`。HTTP 200。`total_count=279`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。正文保留 `MichaelGrupp/evo`（4388）、`introlab/rtabmap`（4166）、`luigifreda/pyslam`（3456）。按总 star，本查询本页顺序是 evo、rtabmap、bldc、pyslam、awesome-robotics-libraries。`page=2` 是总结果里的第 6 到第 10 条。上次第 2 页（2026-12-11）的正文是 evo 4385、rtabmap 4153、slam_toolbox 2811。evo 与 rtabmap 两处都是总 star，没有 24 小时字段。`SteveMacenski/slam_toolbox` 不在本次第 2 页，不猜它现在的总 star。`pyslam` 的 README 标题是 v2.16.0。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 未命中：`vedderb/bldc`（总 star 3622；搜索描述是 “The VESC motor control firmware”。“motor control” 是空格写法，不等于 `motor-control`。名称 `bldc` 不在自动控制关键词表里；`bldc` 只在强特征描述词里，这条描述没有 `bldc`）。它的总 star 夹在 rtabmap 和 pyslam 之间。正文不收。
  - 清单类排除：`jslee02/awesome-robotics-libraries`（总 star 3142；名称含 awesome，搜索描述是一份机器人库清单。脚本已按 awesome 排除。话题含 `slam`，但不进正文）。

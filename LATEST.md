# GitHub 领域日报 · 2026-12-16

生成时间：2026-12-16 07:35（北京时间）。数据拉取开始于 2026-12-16 07:34:59（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-16（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-09 及之后有推送、总 star > 3。轮换页 `page = (当年第 350 天 mod 4) + 1 = 3`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 11 到第 15 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替编程代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender。领域：AI。总 star 28271，没有 24 小时新增数据。它仍是近 30 天新项目里星数最高的命中仓库。
2. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库。领域：AI。总 star 8542，没有 24 小时新增数据。话题里的 bare-metal 在嵌入式新项目只留一行。
3. [SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset](https://github.com/SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset) 用多份工艺库仿真出来的电流和电容曲线，给 MOSFET 紧凑模型一个可对照的数据集。领域：功率器件 Power Devices。总 star 19，没有 24 小时新增数据。它是这次功率器件常青页里唯一按器件本身留下的完整条目。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)，stars today 3188；页面描述是开源的 AI 视频编辑器，其中的 AI 是弱词，没有 `llm`，所以 A 不收。昨日自动控制新项目里的 [Barnabe-Zihan-Ding/8051-stepper-motor-controller](https://github.com/Barnabe-Zihan-Ding/8051-stepper-motor-controller) 创建于 2026-12-07，仍在窗口内，但不在本次返回的 5 条里，昨日搜索总 star 是 51，不猜它现在的总 star。窗口起点从 2026-11-15 移到 2026-11-16，昨日正文里的新项目 `created_at` 都不早于 2026-11-16，没有因为这一天被排除。

## A. 今日热度

Trending 页面解析到 11 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 11 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次仍写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案；16 张手绘图来自 CGHD，17 张计算机绘图用 Proteus、KiCad、EasyEDA 和 Tinkercad 一类软件画成，来自 Wikimedia Commons、GitHub 和 OSHWLab。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、105 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：308
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏。VirusTotal 徽章仍写 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。设置里的语言是英语或土耳其语。话题含 `esp32` 与 `esp32-s3`。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：300
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；没有网络时录音留在卡上，队列每 30 秒再试一条，三次尝试后改名为 `failedNNN`、不再占队列，音频不删。三分钟没有按键、也没有翻页，就进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 `esp32` 与 `esp32-s3`；话题里的 `ai` 不是本次关键词。README 里出现的模型名不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：295
- [cyyself/esp32-euicc](https://github.com/cyyself/esp32-euicc)
  - 说明：把一块 ESP32-S3 或 ESP32-C6 做成测试用的 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上，让本机配置文件管理器按 eSIM 的流程下载、启用、停用和删除配置，启用后的配置仍按普通 UICC 工作。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 写规范是 GSMA SGP.22 v2.2.2，卡上带的是公开的 SGP.26 测试证书；运营商的生产 SM-DP+ 不接受这张卡，所以装不上运营商发给普通 eSIM 手机的正式配置。要求写的是 ESP-IDF v6.1，并写 ESP32 只有 3.3 V。话题为空，靠仓库名和描述里的 `esp32` 计入。接线、烧录和身份配置不写入正文。`created_at` 为 `2026-11-29T17:10:29Z`。
  - 领域：嵌入式 Embedded
  - 总 star：247
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看时间、天气、日历、正在播放的内容、电脑的 CPU 和 GPU，以及 Claude Code 的用量；也可以按屏幕上的按钮去开电脑上的程序。搜索描述还点了 Steam 和 3D 打印机，数据由一台 Windows 上的配套程序经 Wi-Fi 送来。README 写这块板是 4.3B，800×480、电容触摸，别的板子接线不同、不能直接用；板上固件是 ESP-IDF 加 LVGL，时钟和天气在电脑关掉之后仍由板子自己显示。要求写 ESP-IDF v5.5，并且只能加入 2.4 GHz 的 Wi-Fi。搜索接口的语言字段是 Python，对应的是那台 Windows 配套程序。话题为空，靠描述里的 `esp32` 计入。README 里出现的 Claude Code、Codex 不在搜索描述的 `llm` 词边界上，话题也没有 `llm`，不跨到 AI。安装和配网步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：227
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：8542。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token、通过率和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：28271
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；同一张表把 12.2K 上下文写成 134.8 tok/s，并写 11.3K 上下文是 121.7 tok/s。64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行这次表格里写了体积，正文不展开这三行。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：8542
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：6985
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个 Claude Code 代理在 GitHub 免费运行器上的 iOS 模拟器和 Android 模拟器里同时试用手机应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个代理、20 部手机。README 页首视频说明写那一次 LocalSend 录屏用了 14 种语言、一共报了 103 个问题；正文表格把同一次 LocalSend 写成 20 部手机、14 种语言、46 个不同缺陷、69 分钟、4.62 美元。另写每次大约每个手机 0.15 到 0.55 美元。这些是 README 对那次演示和那些运行的说法，不是本次实测。话题含 `llm` 与 `ai-agents`。许可证是 MIT。安装和启动命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：4719
- [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)
  - 说明：边录屏幕边说话，把转录、关键时刻和截图交给 Claude Code、Codex 或 Cursor 这一类编程代理，让它们能对着一段录像回答，而不必只靠文字描述。搜索描述是 “Open-source, AI-native screen recorder”。README 写 AREC 是开放格式、版本 1.4，许可证徽章是 Apache-2.0。自托管一节写录制、转录、截图和 AREC 留在本机目录。桌面应用那一节写需要 Rust 1.88 或更新、Node.js 20.19 或更新；另一处命令行说明写 Node.js 18.17 或更新。话题含 `ai-agents`。话题里的 `mcp-server` 不是本次 AI 关键词，不另计。安装命令不写入正文。`created_at` 为 `2026-11-22T16:08:49Z`。
  - 领域：AI
  - 总 star：3966
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：777。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：边走边把多相机的画面收成一条可以事后再巩固的三维轨迹，用来比较在线重建和离线方法在整段路程上的偏差。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 的表 2 仍写序列平均、Sim(3) 对齐后的绝对轨迹误差：KITTI 17.56 米、VBR 17.01 米、Oxford Spires 6.17 米，覆盖全部 11 条 KITTI、7 条 VBR 和 10 条 Oxford Spires 全程。这些是技术报告里的数字，不是本次实测。许可证徽章是 CC BY-NC 4.0，arXiv 是 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。话题里的 `3d-vision` 不等于 `computer-vision`。运行步骤不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：777
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：让 Unitree Go2 按事先量好的地图和规则路线做室内外巡检，而不是每次都重新学一条路。搜索描述是 “Rule-based navigation for indoor and outdoor quadruped inspection”。README 写监督流程用测得的 LIO-SAM 地图、两层几何约束和 Dijkstra 路线，并连到录好的轨迹和巡检照片。室内回放写 22/22 张采集都对上了。同一页写仿真在记录到的接触时刻 193.258 秒结束，那时完成了 22 次观察里的 4 次；另外两段实地录像写的是等障碍让开再继续，或倒车绕过一直堵着的地方。这些是 README 对那些记录的说法，不是本次实测。话题含 `slam`。路线和约束的具体参数不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 3 页，本页是各查询按总 star 排序后的第 11 到第 15 条。推送窗口是 2026-12-09 及之后，和 2026-12-12 那次第 3 页用的 2026-12-05 不是同一批候选。

### 嵌入式 Embedded

- [flipperdevices/flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware)
  - 说明：Flipper Zero 的官方固件源码，给这台掌上多功能工具维护可编译的系统程序。搜索描述是 “Flipper Zero firmware source code”。README 把仓库写成官方固件，并指向用户文档和开发文档。话题含 `stm32` 与 `firmware`。射频和近场的具体用法不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17186
- [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder)
  - 说明：ESP32 上的一套 Wi-Fi / 蓝牙工具。搜索描述写的就是这个用途。手法不写入正文。话题含 `esp32`、`esp32-c5`、`esp32-s2` 与 `firmware`。烧录步骤不写入正文。本次没有读取它的 README。
  - 领域：嵌入式 Embedded
  - 总 star：13448
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13412。这条在嵌入式常青本页，不在自动控制本页。
- [esphome/esphome](https://github.com/esphome/esphome)
  - 说明：用一份配置文件描述 ESP32、ESP8266、BK72xx 和 RP2040 上的传感器与开关，再由 Home Assistant 远程控制，而不必为每块板另写一套固件。搜索描述写的就是这个配置系统。README 页首是项目标识和文档链接，并标了 Open Home Foundation。话题含 `esp32`。配置示例不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：12292
- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)
  - 说明：给开源语音硬件 xiaozhi-esp32 配一个后端，让设备按同一套通信协议对话，并接上声纹和知识库。搜索描述写的是帮助搭建 ESP32 设备控制服务器。README 写实现用 Python、Java 和 Vue，并写支持 MQTT+UDP 和 Websocket。许可证徽章是 MIT。话题含 `esp32`。话题里的 `mcp-server` 不是本次 AI 关键词。搜索描述和话题没有 `llm`，不跨到 AI。部署步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：11611
- [okalachev/flix](https://github.com/okalachev/flix) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：2620。这条来自自动控制常青检索，不在嵌入式本查询本页。

### AI

- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
  - 说明：在编程代理旁边再跑一个记笔记的代理，把这次会话里做过的事压成下次还能用的上下文，免得新开会话又从零读文件。搜索描述写它压缩会话并在之后的会话里注入相关上下文，并点了 Claude Code、OpenClaw、Codex、Gemini、Hermes、Copilot 和 OpenCode。README 版本徽章这次是 17.11.0。Node.js 要求写 20.x 这条线要 20.19 或更新，或者 22.12 或更新。话题含 `ai-agents`。话题里的 `rag` 不是本次关键词。安装命令不写入正文。
  - 领域：AI
  - 总 star：123027
- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
  - 说明：给编程代理一条命令行，让它去读和搜索自己原本打不开的几个网站，而不必为每个站点单独接一家收费接口。搜索描述写的是 Twitter、Reddit、YouTube、GitHub、Bilibili 和 XiaoHongShu，并写零 API 费用。README 中文标题写的是让代理够得着 X、Reddit、YouTube 和小红书。要求写 Python 3.10 及以上，许可证徽章是 MIT。话题是 `llm-tools`，按词边界计入 `llm`，不是单独的 `llm` 话题；话题里的 `ai-agent` 是单数，不等于 `ai-agents`。话题里的 mcp 不是本次关键词。采集和绕过站点限制的做法不写入正文。
  - 领域：AI
  - 总 star：120644
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  - 说明：这本书的配套代码，用 PyTorch 从头实现一个类似 GPT 的模型，并带上预训练和微调。搜索描述写的就是一步步实现。README 写 ISBN 9781633437166。这是一本书自己的代码仓库，不是外部公开课清单，正文保留。话题含 `llm` 与 `pytorch`。
  - 领域：AI
  - 总 star：110027
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
  - 说明：把 Gemini 放进终端，当作一个开源的命令行代理来用；仓库现在把维护范围收在企业版代码助手上。搜索描述仍是 “An open-source AI agent that brings the power of Gemini directly into your terminal”。README 写免费的个人访问和 Google AI Pro / Ultra 已在 2026-06-18 转到 Antigravity CLI，并写本仓库面向持有 Gemini Code Assist Standard / Enterprise 或 Code Assist for GitHub 的组织。许可证写 Apache 2.0。话题含 `ai-agents`。话题里的 `mcp-client` 与 `mcp-server` 不是本次 AI 关键词。安装命令不写入正文。
  - 领域：AI
  - 总 star：110002
- [MRPT/mrpt](https://github.com/MRPT/mrpt) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：2184。这条来自自动控制常青检索，不在 AI 本查询本页。

### 功率器件 Power Devices

- [SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset](https://github.com/SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset)
  - 说明：把多份工艺库里 MOSFET 的电流和电容仿真曲线收成一套数据集，用来对照紧凑模型算得准不准，而不是再发一块开发板。搜索描述是 “MESD MOSFET Electrical Simulation Dataset”。README 写覆盖的是 I-V 和 C-V，模型是伯克利短沟道 IGFET 模型，工艺节点从 3 nm 到 350 nm；正文写 11 个 PDK、44 种器件。下面的表有 12 行，NMOS 与 PMOS 两列加总是 46，和正文的 11 与 44 对不上，这里不把其中一处改成另一处。文件按 PDK 和器件命名，工艺名做过替换，避免带出代工厂信息。许可证是 CC BY 4.0。话题为空，靠仓库名和描述里的 `mosfet` 计入。Spectre 和 HSPICE 的网表例子不写入正文。
  - 领域：功率器件 Power Devices
  - 总 star：19
- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS) — 见下方「电力电子电源」完整条目。话题含 mosfet，此处不展开。领域：功率器件 Power Devices。总 star：17。这条在功率器件常青本页。

### 电力电子电源 Power Supply

- [AndyShaman/BYDMate](https://github.com/AndyShaman/BYDMate)
  - 说明：在比亚迪 DiLink 车机上直接读电池管理系统的数据，把行车电脑低估的电耗补成实际消耗，并记下行程和充电。搜索描述写分屏、仪表导航、盲区摄像头，以及真实的 BMS 消耗。README 写原厂电脑把消耗低估 10% 到 30%，BYDMate 从 BMS 的 energydata 读数；并写从 3.0.0 起直接走车辆系统服务，不再需要第三方应用 D+。SoH 写明在豹 3 和 DiLink 3.0（元 UP）上确认过，其它车型的健康卡片没有这个字段。搜索描述里的 “voice AI agent” 是空格写法，不等于 `ai-agents`。话题里的 `ai` 不是本次关键词，不跨到 AI。靠描述里的 `bms` 计入。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：599
- [fl4p/batmon-ha](https://github.com/fl4p/batmon-ha)
  - 说明：让 Home Assistant 通过蓝牙连上 JK、JBD、Daly、ANT、SOK 等电池管理系统，在家里看电芯和电流，而不必为每一种表再写一个集成。搜索描述写的就是这个蓝牙连接。README 开头写用主机自己的蓝牙，不另加 USB、串口、RS485 或 ESP32；后文又写一部分 BMS 可以改走 USB 转 RS485。搜索话题没有 `esp32`，不跨到嵌入式。话题含 `bms` 以及多条带 `bms` 的话题名。接线步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：540
- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS)
  - 说明：给 Home Assistant 主机和有线调制解调器做一台 12 V 磷酸铁锂不间断电源，停电时撑住设备，并在电池见底前把主机关机。搜索描述仍写第一次完整停电验证是 2026-05-06，交流断开 217 分钟，送出 4.18 Ah / 53.3 Wh。README 写 2026-09-15 从放电开始到低压断开测得 2.5331 Ah / 31.821 Wh，并写 2026 年 9 月以前的运行时间和容量数字，包括原先引用的约 4.18 Ah，描述的是已经不存在的电池包和负载。这些是 README 和搜索描述里的数字，不是本次实测。话题含 `power-supply`，所以完整条目放在电力电子；话题含 `mosfet`，功率器件一节一行带过。它来自功率器件常青检索，不在电力电子本查询本页。XIAO ESP32-C3 不在搜索话题里，不跨到嵌入式。装配和接线不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：17

### 自动控制 Control

- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己组装的家用扫地机器人，用二维激光雷达建图并自己导航，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能按物料单装出来，今天只能跑仿真，组装说明要等第一份物料单在真机上核对之后。许可证徽章是 Apache-2.0。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。它来自嵌入式常青检索，不在自动控制本页。装配步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13412
- [SteveMacenski/slam_toolbox](https://github.com/SteveMacenski/slam_toolbox)
  - 说明：给平面激光雷达做可以跨会话续建的 SLAM，把已经扫过的大地图存下来接着用，而不是每次开机都从空白地图重来。搜索描述是 “Slam Toolbox for lifelong mapping and localization in potentially massive maps with ROS”。README 写它是当前仍在维护的 ROS 2 SLAM 库，底层是改过的 `open_karto`。话题为空，靠仓库名里的 `slam` 计入。建图参数不写入正文。
  - 领域：自动控制 Control
  - 总 star：2818
- [okalachev/flix](https://github.com/okalachev/flix)
  - 说明：用通用零件从零做一台基于 ESP32 的四旋翼，给飞行控制的教学和研究一个能飞的最小系统。搜索描述是 “Making an ESP32-based quadcopter from scratch”。README 写固件大约 2000 行 Arduino，通信用 MAVLink，走 Wi-Fi 或 ESP-NOW；机架文件名是 flix-frame-1.1，写明用 3D 打印。话题含 `flight-controller`，所以完整条目放在自动控制；话题含 `esp32` 与 `firmware`，嵌入式一节一行带过。物料表里写了 MOSFET，分类不看 README 正文，搜索描述和话题都没有 `mosfet`，不跨到功率器件。焊接和接线不写入正文。
  - 领域：自动控制 Control
  - 总 star：2620
- [nv-tlabs/vipe](https://github.com/nv-tlabs/vipe)
  - 说明：从一段普通视频里估计相机内参、相机运动和稠密深度，用来给几何感知准备标注，而不必先摆一套动作捕捉。搜索描述是 “ViPE: Video Pose Engine for Geometric 3D Perception”。README 的 2026 年 12 月条目写发布了 ViPE4D，用前馈的四维先验和稠密光束法平差同时出相机位姿、内参、深度和点跟踪，并写先验可选 Pi4。2026 年 11 月的速度说明仍写 Depth Pro L 大约 16 FPS、Depth Pro H+ 大约 14 FPS、MoGe-2 大约 12 FPS。这些是 README 的数字，不是本次实测。NVIDIA 撰写的源码写的是 Apache 2.0，另有一份 NVIDIA 非商业许可链接。arXiv 编号 2508.10934。话题含 `slam`。运行命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：2245
- [MRPT/mrpt](https://github.com/MRPT/mrpt)
  - 说明：给移动机器人提供一套定位、建图和运动估计的 C++ 库，让研究代码不必从粒子滤波和地图结构写起。搜索描述是 “The Mobile Robot Programming Toolkit (MRPT)”。README 写 MRPT 3 用现代 C++17，平台表里列了 ROS 2 Humble、Jazzy、Kilted、Lyrical 和 Rolling。搜索话题没有 `ros2`。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2184

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式新项目一行）、lingbot-map-v2（自动控制完整，AI 新项目一行）、oomwoo（自动控制完整，嵌入式常青一行）、flix（自动控制完整，嵌入式常青一行）、MRPT（自动控制完整，AI 常青一行）、DIY-LiFePO4-UPS（电力电子完整，功率器件常青一行）。同一领域不再写第二行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200，文件名由接口解析为 README：`boraiks/circuitplan.com`、`melihkoray/phosphor`、`sunsky007007-tech/sky-memo`、`cyyself/esp32-euicc`、`zacharyinserra/deskhub`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`clipy-recorder/clipy`、`Robbyant/lingbot-map-v2`、`walmfml88886666/go2-rule-based-inspection-navigation`、`flipperdevices/flipperzero-firmware`、`makerspet/oomwoo`、`esphome/esphome`、`xinnan-tech/xiaozhi-esp32-server`、`thedotmack/claude-mem`、`Panniantong/Agent-Reach`、`rasbt/LLMs-from-scratch`、`google-gemini/gemini-cli`、`SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset`、`wkcollis1-eng/DIY-LiFePO4-UPS`、`libsidplayfp/libresidfp`、`SlashSci/slashsci-library`、`AndyShaman/BYDMate`、`fl4p/batmon-ha`、`SteveMacenski/slam_toolbox`、`okalachev/flix`、`nv-tlabs/vipe`、`MRPT/mrpt`。`esp32-euicc` 的接线、烧录和身份配置未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`ESP32Marauder` 的手法未写入正文，且本次没有读取它的 README。`Agent-Reach` 采集和绕过站点限制的做法未写入正文。`circuitplan`、`phosphor`、`sky-memo`、`deskhub`、`sculta`、`opengame`、`mobile-agent-testers`、`clipy`、`lingbot-map-v2`、`go2`、`flipperzero-firmware`、`esphome`、`xiaozhi-esp32-server`、`claude-mem`、`LLMs-from-scratch`、`gemini-cli`、`BYDMate`、`batmon-ha`、`DIY-LiFePO4-UPS`、`oomwoo`、`slam_toolbox`、`flix`、`vipe`、`mrpt`、`MESD` 的烧录、安装、配网、装配、网表或运行步骤未写入正文。`justcallmekoko/ESP32Marauder`、`LumiMod/Luminol`、`rileydeacon/s5-unlocker`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`Mut9u/dcent-os`、`gibletto/cvs2-naomi-dc`、`glacierbasil1835/fake-sick-script-portable`、`SicuWave/SicuSDK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`、`BouKiCHi/HuSIC`、`vfat-io/sickle-public`、`hackthedev/dcts-shipping`、`ciribob/DCS-SimpleRadioStandalone`、`hashicorp/consul-replicate`、`Patchsite8/klevgrand-slammer`、`Sixxxb/Afterfield`、`tum-vision/OrthoSLAM`、`onlytailei/CppRobotics`、`nexu-io/open-design` 未读取 README，按搜索描述和名称词边界判断。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 11 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 11 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 11 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`BitterSecurity/Decepticon` 15944→15949，`heygen-com/hyperframes` 106648→106654，`horizon-rust/horizon` 13934→13937，`twobirdsfly/Hentai-Park` 17261→17264，`obra/superpowers` 338487→338489，`mksglu/context-mode` 41146→41147，`shiyu-coder/Kronos` 49439→49441，`mattpocock/skills` 348236→348240，`danieldaeschle/rusty-teams` 1836→1838，`openai/plugins` 9169→9170。`NousResearch/hermes-agent`（272995，671）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 11 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`heygen-com/hyperframes`（106648，3188；开源 AI 视频编辑器，AI 是弱词，没有 `llm`）、`twobirdsfly/Hentai-Park`（17261，2655；跨平台成人内容客户端，内容分类不展开）、`BitterSecurity/Decepticon`（15944，1689；描述写成红队用的自主代理，没有 `llm`，也不等于 `ai-agents`；手法不写入正文）、`horizon-rust/horizon`（13934，1215；用 Rust 重写的 Minecraft）、`mattpocock/skills`（348236，1126；工程师用的技能目录，没有 `llm`，也不等于 `ai-agents`）、`mksglu/context-mode`（41146，970；“coding agent's” 不等于 `ai-agents`，描述末尾的 Zero telemetry 不是 zephyr）、`NousResearch/hermes-agent`（272995，671；“The agent that grows with you” 没有 `llm`，也不等于 `ai-agents`）、`danieldaeschle/rusty-teams`（1836，616；本机的 Microsoft Teams 聊天客户端）、`obra/superpowers`（338487，589；“agentic skills” 不等于 `ai-agents`，没有 `llm`）、`openai/plugins`（9169，232；OpenAI Plugins，没有 `llm`）、`shiyu-coder/Kronos`（49439，109；金融市场的基础模型，描述里的 Language 不等于 `llm`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-16 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-16 stars:>2`。HTTP 200。`total_count=460`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`boraiks/circuitplan.com`（308）、`melihkoray/phosphor`（300）、`sunsky007007-tech/sky-memo`（295）、`cyyself/esp32-euicc`（247）、`zacharyinserra/deskhub`（227）。窗口起点从 2026-11-15 移到 2026-11-16。昨日这 5 条的 `created_at` 都不早于 2026-11-16，仍在结果里。昨日搜索总 star 是 circuitplan 299、phosphor 297、sky-memo 285、esp32-euicc 241、deskhub 225。今日是 308、300、295、247、227。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。另有 1 条一行：`alesha-pro/llm.asm`（8542，话题含 bare-metal，来自 AI 检索）。它不在本查询前 5。昨日自动控制里的 `8051-stepper-motor-controller` 话题含 embedded，但本次不在自动控制返回的 5 条里，嵌入式这里也不再写一行，昨日搜索总 star 是 51，不猜它现在的总 star。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-16 stars:>2`。HTTP 200。`total_count=2920`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（28271）、`alesha-pro/llm.asm`（8542）、`nexu-io/opengame`（6985）、`pierridotite/mobile-agent-testers`（4719）、`clipy-recorder/clipy`（3966）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。`mobile-agent-testers` 的 `created_at` 为 `2026-11-16T19:11:44Z`，落在窗口起点当天，仍在结果里。昨日搜索总 star 是 sculta 26108、llm.asm 8183、opengame 6907、mobile-agent-testers 4565、clipy 3818。今日是 28271、8542、6985、4719、3966。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`Covex-Code/covex-neuron` 创建于 `2026-12-05T14:06:06Z`，仍在窗口内，但不在本次前 5，昨日搜索总 star 是 3471，不猜它现在的总 star。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6；同一张表另写 12.2K 上下文 134.8 tok/s。00 行的体积列这次没有写出字节数。04 到 06 行表格里写了体积，正文不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（777，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-16 stars:>2`。HTTP 200。`total_count=9`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 25。`total_count=9`，接口只给了前 5 条，第 6 到第 9 条未猜测。昨日 `total_count` 也是 9。规则留下的 `slashsci-library` 经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 最高，其次是 6 星的 `SicuWave/SicuSDK`。其余三条都是 4 星：`SicTerm/sicterm`、`sichmesh/sich-firmware`、`SlashSci/slashsci-library`。三条 4 星的接口先后没有另存，未补查。昨日搜索里这五条也是 19、6、4、4、4。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`created_at` 为 `2026-11-22T15:54:05Z`。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，与碳化硅无关）、`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-16 stars:>2`。HTTP 200。`total_count=97`，返回 5，规则保留 0，未命中 3，另有 2 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（338）、`rileydeacon/s5-unlocker`（166）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（132）、`Mut9u/dcent-os`（110）、`gibletto/cvs2-naomi-dc`（98）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-15 移到 2026-11-16。昨日搜索总 star 是 Luminol 327、lumix 122、dcent-os 110、cvs2-naomi-dc 86、3DCodeFactory 77。今日是 338、166、132、110、98。这是两次搜索的总 star，没有 24 小时新增字段。`3DCodeFactory/3DCodeFactory` 不在本次返回的 5 条里，昨日搜索总 star 是 77，不猜它现在的总 star。`rileydeacon/s5-unlocker` 新进入返回的 5 条，不猜它昨日的总 star。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（338）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。`rileydeacon/s5-unlocker`（166）是 Lumix DC-S5 / DC-S5D 的 WebUSB 解锁工具，描述里的 DC-S5 同样不等于 `dc-dc`。`gibletto/cvs2-naomi-dc`（98）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（132；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。`Mut9u/dcent-os`（110；搜索描述是替换矿机原厂固件并按本地遥测自动调芯片。名称里的 dc 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。刷写和调参步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-16 stars:>2`。HTTP 200。`total_count=101`，返回 5，规则保留 2，未命中 3。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（777）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）。`lingbot-map-v2` 昨日搜索是 772，本次是 777。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（777）、`Patchsite8/klevgrand-slammer`（105）、`go2-rule-based-inspection-navigation`（69）、`Sixxxb/Afterfield`（61）、`tum-vision/OrthoSLAM`（51）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-15 移到 2026-11-16。`Barnabe-Zihan-Ding/8051-stepper-motor-controller` 创建于 `2026-12-07T18:21:30Z`，仍在窗口内，但不在返回的 5 条里，昨日搜索总 star 是 51，不猜它现在的总 star。`ChengJiaAI/FluxScope` 创建于 `2026-11-16T15:17:35Z`，仍在窗口内，但不在返回的 5 条里，昨日搜索总 star 是 46，不猜它现在的总 star。`Afterfield` 昨日搜索是 59，本次是 61。`OrthoSLAM` 昨日搜索是 50，本次是 51。`klevgrand-slammer` 新进入返回的 5 条，不猜它昨日的总 star。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 105；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 61；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 51；名称 `OrthoSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述以 OrthoSLAM 开头，没有单独的 slam）。正文不收。

### C. 领域常青（`pushed:>=2026-12-09 stars:>3`，`sort=stars`，`per_page=5`，`page=3`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-09 stars:>3`。HTTP 200。`total_count=1422`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=3`、`per_page=5`，本页是总结果里按总 star 排序后的第 11 到第 15 条。本查询正文：`flipperdevices/flipperzero-firmware`（17186）、`justcallmekoko/ESP32Marauder`（13448）、`makerspet/oomwoo`（13412，一行，完整条目在自动控制）、`esphome/esphome`（12292）、`xinnan-tech/xiaozhi-esp32-server`（11611）。上次第 3 页写在 2026-12-12 的报告里，当时推送窗口是 `pushed:>=2026-12-05`，正文是 ESP32Marauder 13392、oomwoo 13364、esphome 12266、xiaozhi-esp32-server 11570、espectre 9969。`francescopace/espectre` 这次不在本页，不猜它现在的总 star。`flipperzero-firmware` 重新进入本页。2026-12-12 的报告转述 2026-12-08 第 3 页时，flipperzero-firmware 的搜索总 star 是 17124。那一处和今天的 17186 都是总 star，没有 24 小时字段，不把差值写成今日新增。同一批里仍在本页的 ESP32Marauder、oomwoo、esphome、xiaozhi 也是两处总 star。`ESP32Marauder` 只记是 Wi-Fi/蓝牙工具，手法不写入正文，本次没有读取 README。另有 1 条一行来自自动控制常青：`okalachev/flix`（2620，话题含 esp32）。它不在本查询本页。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-09 stars:>3`。HTTP 200。`total_count=10700`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `thedotmack/claude-mem`（123027）、`Panniantong/Agent-Reach`（120644）、`rasbt/LLMs-from-scratch`（110027）、`google-gemini/gemini-cli`（110002）。按总 star，本页顺序是 claude-mem、Agent-Reach、open-design、LLMs-from-scratch、gemini-cli。`page=3` 是总结果里的第 11 到第 15 条。`claude-mem` 与 `gemini-cli` 靠话题 `ai-agents`。`Agent-Reach` 靠话题 `llm-tools` 的词边界。`LLMs-from-scratch` 靠话题 `llm` 与 `pytorch`。上次第 3 页（2026-12-12，推送窗口更早）的正文是 claude-mem 122605、gemini-cli 109915、LLMs-from-scratch 109851、pytorch 105928。`pytorch/pytorch` 这次不在本页，不猜它现在的总 star。`Agent-Reach` 重新进入本页。2026-12-12 的报告转述 2026-12-08 第 3 页时，Agent-Reach 的搜索总 star 是 118256；2026-12-12 当天它不在第 3 页，不猜那天的总 star。118256 和今天的 120644 都是总 star，没有 24 小时字段。`claude-mem` 的版本徽章这次是 17.11.0；2026-12-12 写的是 17.3.7。当时报告里的 30 天试用结账页，这次 README 没有检索到，不沿用。`LLMs-from-scratch` 的总 star 这次高于 `gemini-cli`（110027 对 110002），顺序和 2026-12-12 相反。两处都是总 star。另有 1 条一行来自自动控制常青：`MRPT/mrpt`（2184，话题含 computer-vision）。它不在本查询本页。
  - 未命中：`nexu-io/open-design`（总 star 112352；描述是 “The 1st Collaborative AI Design Agent Workspace”，后面还有 “with your team and AI agents”。“AI Design Agent” 和空格分开的 “AI agents” 都不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 Agent-Reach 和 LLMs-from-scratch 之间。2026-12-12 第 3 页它是 111969。两处都是总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-09 stars:>3`。HTTP 200。`total_count=40`，返回 5，规则保留 3，未命中 2。剩余配额 24。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条，不是失败。本页完整条目是 `SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset`（19）。`DIY-LiFePO4-UPS`（17）的完整条目在电力电子。剔除 `libresidfp` 之后，本页以功率器件为最贴近领域的完整条目只有 MESD。按总 star，HuSIC 是 21，MESD 和 sickle 都是 19，DIY 是 17，libresidfp 是 16。脚本把未命中和命中分开放，没有保留两条 19 星在接口里的先后，不猜测谁在前。上次第 3 页（2026-12-12）是 OpenVVVF 29、sickle 19、fake-sick 19、DIY 17、libresidfp 16。`OpenVVVF/Hardware` 和 `fake-sick-script-portable` 这次不在返回的 5 条里，不猜它们现在的总 star。DIY 两次都是 17。这是总 star，没有 24 小时字段。
  - 名称词边界未命中：`BouKiCHi/HuSIC`（21；名称 `HuSIC` 里 sic 前面还有字母，不等于 `sic`。搜索描述是 PC-Engine / TG16 的声音工具）、`vfat-io/sickle-public`（19；名称 `sickle` 不等于 `sic`。搜索描述是 Sickle 合约的公开仓库）。
  - 人工剔除：`libsidplayfp/libresidfp`（总 star 16；话题含 `mosfet`，搜索描述是 “Cycle exact SID emulation”）。README 写的是 Commodore 64 的 SID 芯片仿真，覆盖 6581 和 8580，不是功率 MOSFET。正文不收。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-09 stars:>3`。HTTP 200。`total_count=446`，返回 5，规则保留 2，未命中 3。剩余配额 22。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。本查询完整条目是 `AndyShaman/BYDMate`（599）和 `fl4p/batmon-ha`（540）。另有 1 条完整条目来自功率器件常青第 3 页：`wkcollis1-eng/DIY-LiFePO4-UPS`（17，话题含 power-supply）。它不在本查询本页。按总 star，本查询本页顺序是 `hackthedev/dcts-shipping`（648）、BYDMate（599）、`ciribob/DCS-SimpleRadioStandalone`（571）、batmon-ha（540）、`hashicorp/consul-replicate`（525）。星数各不相同，顺序由总 star 决定。上次第 3 页（2026-12-12）的完整条目是 BYDMate 589、batmon-ha 538，当时本页另外三条是 dcts-shipping 648、dcm4chee-arc-light 509、3dcitydb 491。`dcm4che/dcm4chee-arc-light` 与 `3dcitydb/3dcitydb` 这次不在本页，不猜它们现在的总 star。BYDMate 与 batmon-ha 两处都是总 star，没有 24 小时字段。`dcts-shipping` 2026-12-12 是 648，本次仍是 648。
  - 名称和搜索描述未命中电力电子：`dcts-shipping`（648；名称里的 dc 不等于 `dc-dc`，描述是自托管软件项目）、`DCS-SimpleRadioStandalone`（571；名称里的 dc 不等于 `dc-dc`，描述是 DCS 的独立电台）、`consul-replicate`（525；名称里没有 `dc-dc`，描述是 Consul 的跨数据中心键值复制）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-09 stars:>3`。HTTP 200。`total_count=295`，返回 5，规则保留 4，未命中 1。剩余配额 29。正文保留 `SteveMacenski/slam_toolbox`（2818）、`okalachev/flix`（2620）、`nv-tlabs/vipe`（2245）、`MRPT/mrpt`（2184）。另有 1 条完整条目来自嵌入式常青第 3 页：`makerspet/oomwoo`（13412，话题含 ros2 与 slam）。它不在本查询本页。按总 star，本查询本页顺序是 slam_toolbox、flix、CppRobotics、vipe、mrpt。`page=3` 是总结果里的第 11 到第 15 条。上次第 3 页（2026-12-12）是 flix 2604、vipe 2242、mrpt 2182、turtlebot3 2115。`ROBOTIS-GIT/turtlebot3` 这次不在本页，不猜它现在的总 star。`slam_toolbox` 重新进入本页。flix、vipe、mrpt 两处都是总 star，没有 24 小时字段。`flix` 物料表里的 MOSFET 不跨到功率器件。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 未命中：`onlytailei/CppRobotics`（总 star 2250；搜索描述是 “cpp implementation of robotics algorithms including localization, mapping, SLAM, path planning and control”。“SLAM” 是空格写法，不在强特征描述词里。名称没有 `slam`）。它的总 star 夹在 flix 和 vipe 之间。正文不收。

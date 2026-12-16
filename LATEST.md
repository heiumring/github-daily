# GitHub 领域日报 · 2026-12-17

生成时间：2026-12-17 07:37（北京时间）。数据拉取开始于 2026-12-17 07:31:19（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-17（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-10 及之后有推送、总 star > 3。轮换页 `page = (当年第 351 天 mod 4) + 1 = 4`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 16 到第 20 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替编程代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender。领域：AI。总 star 29905，没有 24 小时新增数据。它仍是近 30 天新项目里星数最高的命中仓库。
2. [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) 用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库。领域：AI。总 star 8725，没有 24 小时新增数据。话题里的 bare-metal 在嵌入式新项目只留一行。
3. [francescopace/espectre](https://github.com/francescopace/espectre) 用房间里已经存在的 Wi-Fi 信道变化判断有没有人在动，不必再装摄像头、麦克风或专用雷达。领域：嵌入式 Embedded。总 star 9999，没有 24 小时新增数据。它排在本次嵌入式常青第 4 页的第一位。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)，stars today 2615；描述写成红队用的自主代理，没有 `llm`，也不等于 `ai-agents`。其次是 [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)，stars today 2126；页面描述是开源的 AI 视频编辑器，其中的 AI 是弱词，没有 `llm`。窗口起点从 2026-11-16 移到 2026-11-17。昨日 AI 新项目里的 [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) 创建于 `2026-11-16T19:11:44Z`，已经出了窗口，昨日搜索总 star 是 4719，不猜它现在的总 star。

## A. 今日热度

Trending 页面解析到 12 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 12 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次仍写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案；16 张手绘图来自 CGHD，17 张计算机绘图用 Proteus、KiCad、EasyEDA 和 Tinkercad 一类软件画成，来自 Wikimedia Commons、GitHub 和 OSHWLab。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、105 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证写的是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：315
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏。VirusTotal 徽章仍写 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。设置里的语言是英语或土耳其语。话题含 `esp32` 与 `esp32-s3`。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：304
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；没有网络时录音留在卡上，队列每 30 秒再试一条，三次尝试后改名为 `failedNNN`、不再占队列，音频不删。三分钟没有按键、也没有查看页面，就进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 `esp32` 与 `esp32-s3`；话题里的 `ai` 不是本次关键词。README 里出现的模型名不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：302
- [cyyself/freeEUICC-HW](https://github.com/cyyself/freeEUICC-HW)
  - 说明：把一块 ESP32-S3 或 ESP32-C6 做成测试用的 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上，让本机配置文件管理器按 eSIM 的流程下载、启用、停用和删除配置，启用后的配置仍按普通 UICC 工作。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 开头写这个项目以前叫 esp32-euicc。规范写的是 GSMA SGP.22 v2.2.2，卡上带的是公开的 SGP.26 测试证书；运营商的生产 SM-DP+ 不接受这张卡，所以装不上运营商发给普通 eSIM 手机的正式配置。要求写的是 ESP-IDF v6.1，并写 ESP32 只有 3.3 V。许可证是 MIT。话题为空，靠描述里的 `esp32` 计入。仓库 API 对旧名 `cyyself/esp32-euicc` 与现名返回的是同一个仓库 id `1476865398`，`created_at` 仍是 `2026-11-29T17:10:29Z`。接线、烧录和身份配置不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：252
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看时间、天气、日历、正在播放的内容、电脑的 CPU 和 GPU，以及 Claude Code 的用量；也可以按屏幕上的按钮去开电脑上的程序。搜索描述还点了 Steam 和 3D 打印机，数据由一台 Windows 上的配套程序经 Wi-Fi 送来。README 写这块板是 4.3B，800×480、电容触摸，别的板子接线不同、不能直接用；板上固件是 ESP-IDF 加 LVGL，时钟和天气在电脑关掉之后仍由板子自己显示。要求写 ESP-IDF v5.5，并且只能加入 2.4 GHz 的 Wi-Fi。后文的 AI 页还写了 Codex 和 Antigravity 的用量。搜索接口的语言字段是 Python，对应的是那台 Windows 配套程序。话题为空，靠描述里的 `esp32` 计入。README 里出现的 Claude Code、Codex 不在搜索描述的 `llm` 词边界上，话题也没有 `llm`，不跨到 AI。安装和配网步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：227
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：8725。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token、通过率和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：29905
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；同一张表把 12.2K 上下文写成 134.8 tok/s，并写 11.3K 上下文是 121.7 tok/s。64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行这次表格里写了体积，正文不展开这三行。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：8725
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：7055
- [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)
  - 说明：边录屏幕边说话，把转录、关键时刻和截图交给 Claude Code、Codex 或 Cursor 这一类编程代理，让它们能对着一段录像回答，而不必只靠文字描述。搜索描述是 “Open-source, AI-native screen recorder”。README 写 AREC 是开放格式、版本 1.4，许可证徽章是 Apache-2.0。自托管一节写录制、转录、截图和 AREC 留在本机目录。桌面应用那一节写需要 Rust 1.88 或更新、Node.js 20.19 或更新；另一处命令行说明写 Node.js 18.17 或更新。话题含 `ai-agents`。话题里的 `mcp-server` 不是本次 AI 关键词，不另计。安装命令不写入正文。`created_at` 为 `2026-11-22T16:08:49Z`。
  - 领域：AI
  - 总 star：3993
- [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron)
  - 说明：在 AWS Trainium 上把 vLLM 的连续批处理接成一套可对外服务的大模型推理栈，让并发上去之后每个用户仍能拿到 token。搜索描述是 “Performance-engineered production LLM inference engine and NKI kernel stack for AWS Trainium, built on vLLM”。README 写目前服务的是 Amazon Ergo，1.1T 参数的混合专家模型，512K 上下文，跑在一台 `trn2.48xlarge` 上，并写这台机器是 16 颗 Trainium2、`TP=64`、`DCP=8`、BF16 KV 缓存。基准表把 2026-12-05 至 06 的基线 P90 token/秒/用户写成 C1 14.0、C4 11.5、C8 4.34、C16 0.97、C24 0.57、C32 0.46；2026-12-10 的 decode buckets 2 与 4 标成初步结果，只重跑了 C1 19.9 和 C4 12.8，并写那一次是另一台机器、C1 与 C4 各有 1 次 profiling 错误，还等着同一台机器上的对照。这些是 README 的数字，不是本次实测。话题含 `llm` 与 `pytorch`，描述里也有 `llm`。许可证链接写的是 Apache-2.0。启动命令不写入正文。`created_at` 为 `2026-12-05T14:06:06Z`。
  - 领域：AI
  - 总 star：3471
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：780。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：对着一路陆续进来的彩色图像，在线估计相机位姿和稠密几何，用来压长轨迹上的漂移，而不必先把整段视频收齐再离线重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 写本仓库给的是技术报告里的几何流式基座模型，不含 GCR，按因果在线流式训练。新闻写 2026-11-21 放出了流式推理代码。和 V1 比的表用的是技术报告表 2 的序列平均、Sim(3) 对齐 ATE（米，越低越好）：KITTI 上 V1 是 24.07、2.0 在线是 17.56；VBR 上 V1 是 31.12、2.0 是 17.01；Oxford Spires 上 V1 是 8.25、2.0 是 6.17。表注写这是 11 条 KITTI、7 条 VBR、10 条 Oxford Spires 全时段轨迹。这些是 README 转述的报告数字，不是本次实测。许可证徽章是 CC BY-NC 4.0。arXiv 编号 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。运行命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：780
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：给 Unitree Go2 EDU 一条按规则走的室内外巡检路线，用已经测过的地图选观察点，并留下当时的轨迹和照片。搜索描述是 “Rule-based navigation for indoor and outdoor quadruped inspection”。README 写监督流程用的是测得的 LIO-SAM 地图、两层几何约束和 Dijkstra 路线。页首徽章写现场栈是 ROS 2 Humble。室内回放的标题写 22/22 次采集；室外仿真的标题写 8/8 个巡检停靠并返回。这些是 README 的说法，不是本次实测。许可证文件写的是权利与署名说明，并写它不授予修改或再分发这些材料的一般权利。话题含 `slam`。路线参数和运行步骤不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 4 页，本页是各查询按总 star 排序后的第 16 到第 20 条。

### 嵌入式 Embedded

- [francescopace/espectre](https://github.com/francescopace/espectre)
  - 说明：把一块 ESP32 变成只在本地判断有没有人走动的传感器，依据是人走动时 Wi-Fi 信道状态信息会变，不必再加摄像头、麦克风或雷达。搜索描述写的是 ESP32 上的 Wi-Fi 运动感知平台，带 C++ SDK、ESPHome、原生和 Matter 前端。README 写支持 ESP32-C6、ESP32-C5、ESP32-C3、ESP32-S3、ESP32-S2 和经典 ESP32，网络是 2.4 GHz 的 Wi-Fi 4。它写明一块板覆盖一个区域，检测的是无线电环境变化，不识别人、不数人数、也不证明房间是空的。Matter 一节写配对和占用更新在 Google Home、Apple Home 和 Home Assistant 上试过，Amazon Alexa 和 Samsung SmartThings 还没测。许可证写一方代码是 GPLv3，闭源固件可以另谈商业许可，但 ESPHome 前端仍只按 GPLv3。话题含 `embedded`，描述里有 `esp32`。话题 `esp-32` 中间有连字符，不等于 `esp32`，不另计。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9999
- [platformio/platformio-core](https://github.com/platformio/platformio-core)
  - 说明：给嵌入式固件一套跨平台的构建、调试和库管理入口，让同一套工程不必为每一种单片机再手写一套工具链脚本。搜索描述是 “Your Gateway to Embedded Software Development Excellence”。README 写许可证是 Apache 2.0，并写遥测默认打开。话题含 `embedded`、`esp32`、`firmware`、`risc-v`；`zephyr-rtos` 按词边界计入 `zephyr`，也计入 `rtos`。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9699
- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader)
  - 说明：给几款墨水屏阅读器换上一套可改的开源固件，用来读 EPUB、做划线和词典查询，而不被原厂功能表卡住。搜索描述是 “Open-source e-reader firmware”。README 写目前跑在基于 ESP32-C3 的 Xteink X4 和 X3、基于 ESP32-S3 的 X4Pro、X4Classic、Seeed reTerminal Sticky、M5PaperMono 等板子，以及基于 ESP32-C61 的 OnePage Reader。阅读引擎写了 EPUB 2/3，界面语言写了 34 种。话题含 `esp32` 与 `firmware`。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9277
- [meshtastic/firmware](https://github.com/meshtastic/firmware)
  - 说明：给不靠蜂窝网和互联网的远距离通信准备设备固件，让一群 LoRa 节点自己组网传文字、位置和遥测。搜索描述是 Meshtastic 的官方固件。README 写支持 ESP32、nRF52、RP2040/RP2350 和基于 Linux 的设备。话题含 `esp32` 与 `stm32`，仓库名含 `firmware`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：8747
- [BruceDevices/firmware](https://github.com/BruceDevices/firmware)
  - 说明：给 Cardputer、M5Stack Stick、T-Deck 这一类便携板准备一套 ESP32 固件。搜索描述是 “Predatory ESP32 Firmware”。README 自述它是便携的攻防向工具集，支持的牌子写了 M5Stack、LILYGO、RockBase IoT 和 Elecrow，并点了 Cardputer、Stick、M5Core、T-Deck 和 T-Embed。官方开发板 RF REAPER 写的是 ESP32-S3，16MB Flash、8MB PSRAM。话题含 `embedded-systems`、`esp32-c5`、`esp32-s3`，按词边界计入 embedded 与 esp32；描述里也有 `esp32`。功能清单和烧录命令不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：7688

### AI

- [pytorch/pytorch](https://github.com/pytorch/pytorch)
  - 说明：给 Python 一套能在 GPU 上算张量、又能按计算磁带反传梯度的库，让研究和训练不必从自动求导写起。搜索描述是 “Tensors and Dynamic neural networks in Python with strong GPU acceleration”。README 把这两件事写成包的两项高层能力，许可证写成 BSD 风格。靠仓库名里的 `pytorch` 计入。话题里没有 `llm`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：106051
- [vllm-project/vllm](https://github.com/vllm-project/vllm)
  - 说明：把大模型推理做成可以持续接请求的服务，用分页去管注意力的键值缓存，免得每来一个请求就整段预留显存。搜索描述是 “A high-throughput and memory-efficient inference and serving engine for LLMs”。README 写 PagedAttention、连续批处理，并写支持 200 种以上的模型结构，贡献者超过 2000 人。论文链接是 arXiv 2309.06180。名称 `vllm` 里 `llm` 前面还有字母，描述里的 LLMs 后面还有 s，都不等于 `llm`；计入靠话题 `llm`、`pytorch` 与 `transformer`。安装命令不写入正文。
  - 领域：AI
  - 总 star：98963
- [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)
  - 说明：把网页收成编程代理能读的 Markdown 或结构化 JSON，既可以走托管接口，也可以自己跑这份爬虫。搜索描述写托管接口每月 1000 额度、不需要信用卡，并写本仓库是驱动它的 Apache-2.0 爬虫。README 页首同样写每月 1000 免费额度、不需要信用卡，托管接口自己管浏览器和代理。话题含 `llm` 与 `ai-agents`。话题里的 `rag` 与 `mcp` 不是本次关键词，不另计。调用示例不写入正文。
  - 领域：AI
  - 总 star：89081
- [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)
  - 说明：让编程代理按一条制作流水线把一句普通话做成完整视频，从脚本、素材到配音和成片，而不是只吐回一段单独的镜头。搜索描述写的是从脚本、动画、配音、剪辑到成片。本次搜索描述没有写流水线条数。README 写 10 条以上制作流水线，流水线表有 11 行，许可证徽章是 AGPLv3。话题里的 `stable-diffusion` 按词边界计入 `diffusion`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：89028
- [MRPT/mrpt](https://github.com/MRPT/mrpt) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：2184。这条来自自动控制常青检索，不在 AI 本查询本页。

### 功率器件 Power Devices

本页没有可写入正文的仓库。返回的 5 条里，名称都没有按词边界命中功率器件关键词；其中 1 条是 awesome 合集，脚本已排除。

### 电力电子电源 Power Supply

- [fl4p/batmon-ha](https://github.com/fl4p/batmon-ha)
  - 说明：让 Home Assistant 通过蓝牙读电池管理系统的电量、电流和单体电压，用来看电池状态和做充放电联动，而不必再加一块 USB 或串口转接。搜索描述写的是连接 JK、JBD、Daly、ANT、SOK、Supervolt 等 BMS。README 写它用主机上的蓝牙，不需要额外的 USB、串口、RS485 或 ESP32，也可以在没有 Home Assistant 的 Linux、macOS 和 Windows 上单独跑，数据经 MQTT 送进 Home Assistant。话题含 `bms`，描述里也有 `bms`。接入步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：541

### 自动控制 Control

- [MRPT/mrpt](https://github.com/MRPT/mrpt)
  - 说明：给移动机器人提供一套定位、建图和运动估计的 C++ 库，让研究代码不必从粒子滤波和地图结构写起。搜索描述是 “The Mobile Robot Programming Toolkit (MRPT)”。README 写它从 2005 年在马拉加大学做起，MRPT 3 用现代 C++17，并带 Python 绑定。平台表里列了 ROS 2 Humble、Jazzy、Kilted、Lyrical 和 Rolling。许可证徽章是 BSD 3-Clause。搜索话题没有 `ros2`。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2184
- [ROBOTIS-GIT/turtlebot3](https://github.com/ROBOTIS-GIT/turtlebot3)
  - 说明：给 TurtleBot3 这台小型移动机器人准备配套的 ROS 软件包，用来做导航和建图实验。搜索描述是 “ROS packages for Turtlebot3”。话题含 `slam`，也含 `ros`。本次 README 没有写 ROS 2。话题里的 `ros` 不等于 `ros2`，不另计。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2116
- [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
  - 说明：用一套可以换算法的 Python 仿真和一本公开教材，把定位、建图、规划和跟踪串成同一辆自学车，而不是每个算法各看各的例子。搜索描述写的就是按章长出来的自动驾驶系统。README 写定位一节已经能让 EKF、UKF 和粒子滤波在同一条路线上并排跑，本地安装要求 Python 3.14.x。DOI 徽章是 10.5281/zenodo.24722072。许可证写的是 MIT。话题含 `slam` 与 `kalman-filter`。话题里的 `model-predictive-control` 不等于 `mpc`，不另计。运行命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：1986

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式新项目一行）、lingbot-map-v2（自动控制完整，AI 新项目一行）、MRPT（自动控制完整，AI 常青一行）。同一领域不再写第二行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200：`boraiks/circuitplan.com`、`melihkoray/phosphor`、`sunsky007007-tech/sky-memo`、`cyyself/freeEUICC-HW`、`zacharyinserra/deskhub`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`clipy-recorder/clipy`、`Covex-Code/covex-neuron`、`Robbyant/lingbot-map-v2`、`walmfml88886666/go2-rule-based-inspection-navigation`、`francescopace/espectre`、`platformio/platformio-core`、`crosspoint-reader/crosspoint-reader`、`meshtastic/firmware`、`BruceDevices/firmware`、`pytorch/pytorch`、`vllm-project/vllm`、`unclecode/crawl4ai`、`OpenMontageInc/OpenMontage`、`fl4p/batmon-ha`、`SlashSci/slashsci-library`、`MRPT/mrpt`、`ROBOTIS-GIT/turtlebot3`、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`。另一次仓库 API 读取 `cyyself/esp32-euicc` 与 `cyyself/freeEUICC-HW`，跟随跳转后都是 `freeEUICC-HW`，id 都是 `1476865398`。`freeEUICC-HW` 的接线、烧录和身份配置未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`BruceDevices/firmware` 的功能清单和烧录命令未写入正文。`circuitplan`、`phosphor`、`sky-memo`、`deskhub`、`sculta`、`opengame`、`clipy`、`covex-neuron`、`lingbot-map-v2`、`go2`、`espectre`、`platformio-core`、`crosspoint-reader`、`meshtastic/firmware`、`pytorch`、`vllm`、`crawl4ai`、`OpenMontage`、`batmon-ha`、`mrpt`、`turtlebot3`、自动驾驶教材的烧录、安装、配网或运行步骤未写入正文。`LumiMod/Luminol`、`rileydeacon/s5-unlocker`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`Mut9u/dcent-os`、`gibletto/cvs2-naomi-dc`、`glacierbasil1835/fake-sick-script-portable`、`SicuWave/SicuSDK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`、`SickGear/SickGear.Docker`、`linuxserver/docker-sickgear`、`w0lfv/SickEaseOverlay`、`feddelegrand7/sicher`、`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`、`hashicorp/consul-replicate`、`dcnetio/web-dc-api`、`dcm4che/dcm4chee-arc-light`、`3dcitydb/3dcitydb`、`Patchsite8/klevgrand-slammer`、`Sixxxb/Afterfield`、`tum-vision/OrthoSLAM`、`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM`、`nvidia-isaac/cuVSLAM`、`career-ops-hq/career-ops` 未读取 README，按搜索描述和名称词边界判断。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 12 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 12 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 12 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`openai/plugins` 10051→10053，`danieldaeschle/rusty-teams` 2587→2588，`mattpocock/skills` 349541→349543，`BitterSecurity/Decepticon` 17866→17867，`jamwithai/production-agentic-rag-course` 10877→10878，`vllm-project/vllm-ascend` 3355→3356，`aquasecurity/trivy` 40471→40472。`heygen-com/hyperframes`（108506，2126）、`shanraisshan/claude-code-best-practice`（71237，899）、`horizon-rust/horizon`（14794，1040）、`Zaneris/passenger`（1878，521）、`gofiber/fiber`（40660，124）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 12 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`BitterSecurity/Decepticon`（17866，2615；描述写成红队用的自主代理，没有 `llm`，也不等于 `ai-agents`；手法不写入正文）、`heygen-com/hyperframes`（108506，2126；开源 AI 视频编辑器，AI 是弱词，没有 `llm`）、`mattpocock/skills`（349541，1313；工程师用的技能目录，没有 `llm`，也不等于 `ai-agents`）、`horizon-rust/horizon`（14794，1040；用 Rust 重写的 Minecraft）、`shanraisshan/claude-code-best-practice`（71237，899；“agentic engineering” 不等于 `ai-agents`，没有 `llm`）、`danieldaeschle/rusty-teams`（2587，830；本机的 Microsoft Teams 聊天客户端）、`openai/plugins`（10051，621；OpenAI Plugins，没有 `llm`）、`Zaneris/passenger`（1878，521；C# / .NET 的开源 IDE，描述末尾的 “coding agents” 不等于 `ai-agents`，MCP 不是本次关键词）、`jamwithai/production-agentic-rag-course`（10877，170；描述为空。名称里的 rag 不是本次关键词，`course` 也不等于 `course-list`）、`gofiber/fiber`（40660，124；Go 的 Web 框架）、`aquasecurity/trivy`（40471，77；容器和代码仓库的漏洞扫描）、`vllm-project/vllm-ascend`（3355，6；名称 `vllm` 里 llm 前面还有字母，描述里的 vLLM 同样不等于 `llm`。它是华为昇腾上的 vLLM 硬件插件）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-17 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-17 stars:>2`。HTTP 200。`total_count=474`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`boraiks/circuitplan.com`（315）、`melihkoray/phosphor`（304）、`sunsky007007-tech/sky-memo`（302）、`cyyself/freeEUICC-HW`（252）、`zacharyinserra/deskhub`（227）。窗口起点从 2026-11-16 移到 2026-11-17。昨日这 5 条里，circuitplan、phosphor、sky-memo、deskhub 的 `created_at` 都不早于 2026-11-17，仍在结果里。昨日搜索总 star 是 circuitplan 308、phosphor 300、sky-memo 295、deskhub 227。今日是 circuitplan 315、phosphor 304、sky-memo 302、deskhub 227。`deskhub` 两次搜索都是 227。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。昨日的 `cyyself/esp32-euicc`（247）与今日的 `cyyself/freeEUICC-HW`（252）是同一个仓库 id `1476865398`，README 写以前叫 esp32-euicc。247 和 252 都是搜索总 star，没有 24 小时字段。另有 1 条一行：`alesha-pro/llm.asm`（8725，话题含 bare-metal，来自 AI 检索）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-17 stars:>2`。HTTP 200。`total_count=2994`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（29905）、`alesha-pro/llm.asm`（8725）、`nexu-io/opengame`（7055）、`clipy-recorder/clipy`（3993）、`Covex-Code/covex-neuron`（3471）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 sculta 28271、llm.asm 8542、opengame 6985、clipy 3966。今日是 29905、8725、7055、3993。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`pierridotite/mobile-agent-testers` 创建于 `2026-11-16T19:11:44Z`，窗口起点移到 2026-11-17 之后已经出窗，昨日搜索总 star 是 4719，不猜它现在的总 star。`covex-neuron` 重新进入返回的 5 条。2026-12-16 的报告转述 2026-12-15 的搜索总 star 是 3471；2026-12-16 当天它不在前 5，不猜那天的总 star。本次搜索是 3471。两处都是总 star。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6；同一张表另写 12.2K 上下文 134.8 tok/s。00 行的体积列这次没有写出字节数。04 到 06 行表格里写了体积，正文不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（780，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-17 stars:>2`。HTTP 200。`total_count=9`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 25。`total_count=9`，接口只给了前 5 条，第 6 到第 9 条未猜测。昨日 `total_count` 也是 9。规则留下的 `slashsci-library` 经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 最高，其次是 6 星的 `SicuWave/SicuSDK`。其余三条都是 4 星：`SicTerm/sicterm`、`sichmesh/sich-firmware`、`SlashSci/slashsci-library`。脚本把命中和未命中拆开保存，三条 4 星的接口先后没有保留，未补查。昨日搜索里这五条也是 19、6、4、4、4。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`created_at` 为 `2026-11-22T15:54:05Z`。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，搜索描述是便携游戏脚本，与碳化硅无关）、`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-17 stars:>2`。HTTP 200。`total_count=99`，返回 5，规则保留 0，未命中 3，另有 2 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（344）、`rileydeacon/s5-unlocker`（172）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（135）、`Mut9u/dcent-os`（110）、`gibletto/cvs2-naomi-dc`（100）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-16 移到 2026-11-17。昨日搜索总 star 是 Luminol 338、s5-unlocker 166、lumix 132、dcent-os 110、cvs2-naomi-dc 98。今日是 344、172、135、110、100。这是两次搜索的总 star，没有 24 小时新增字段。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（344）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。`rileydeacon/s5-unlocker`（172）是 Lumix DC-S5 / DC-S5D 的 WebUSB 解锁工具，描述里的 DC-S5 同样不等于 `dc-dc`。`gibletto/cvs2-naomi-dc`（100）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（135；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。`Mut9u/dcent-os`（110；搜索描述是替换矿机原厂固件并按本地遥测自动调芯片。名称里的 dc 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。刷写和调参步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-17 stars:>2`。HTTP 200。`total_count=97`，返回 5，规则保留 2，未命中 3。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（780）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）。`lingbot-map-v2` 昨日搜索是 777，本次是 780。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（780）、`Patchsite8/klevgrand-slammer`（162）、`go2-rule-based-inspection-navigation`（69）、`Sixxxb/Afterfield`（62）、`tum-vision/OrthoSLAM`（51）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-16 移到 2026-11-17。`Barnabe-Zihan-Ding/8051-stepper-motor-controller` 在 2026-12-16 的报告里记录 `created_at` 为 `2026-12-07T18:21:30Z`，仍在本次窗口内，但不在返回的 5 条里。那份报告没有给出 2026-12-16 的总 star，只转述再前一天的搜索总 star 是 51。不猜它现在的总 star。`ChengJiaAI/FluxScope` 在同一份报告里记录 `created_at` 为 `2026-11-16T15:17:35Z`，并转述再前一天的搜索总 star 是 46。这个创建日早于本次窗口起点 2026-11-17，已经出窗。不猜它现在的总 star。`Afterfield` 昨日搜索是 61，本次是 62。`OrthoSLAM` 昨日搜索是 51，本次仍是 51。`klevgrand-slammer` 昨日搜索是 105，本次是 162。这些都是搜索总 star，没有 24 小时字段。`total_count` 昨日是 101，本次是 97。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 162；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 62；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 51；名称 `OrthoSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述以 OrthoSLAM 开头，没有单独的 slam）。正文不收。

### C. 领域常青（`pushed:>=2026-12-10 stars:>3`，`sort=stars`，`per_page=5`，`page=4`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-10 stars:>3`。HTTP 200。`total_count=1458`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=4`、`per_page=5`，本页是总结果里按总 star 排序后的第 16 到第 20 条。本查询正文：`francescopace/espectre`（9999）、`platformio/platformio-core`（9699）、`crosspoint-reader/crosspoint-reader`（9277）、`meshtastic/firmware`（8747）、`BruceDevices/firmware`（7688）。上次第 4 页写在 2026-12-13 的报告里，当时推送窗口是 `pushed:>=2026-12-06`，正文是 platformio-core 9682、crosspoint-reader 9223、meshtastic/firmware 8727、BruceDevices/firmware 7638、FastLED 7544。`FastLED/FastLED` 这次不在本页，不猜它现在的总 star。`espectre` 重新进入本页。2026-12-13 的报告转述 2026-12-09 第 4 页时，espectre 的搜索总 star 是 9950；2026-12-16 的报告转述 2026-12-12 第 3 页时是 9969。那两处和今天的 9999 都是总 star，没有 24 小时字段，不把差值写成今日新增。同一批里仍在本页的 platformio-core、crosspoint-reader、meshtastic、Bruce 也是两处总 star。`platformio` 的话题 `zephyr-rtos` 按词边界计入 zephyr。`BruceDevices/firmware` 的话题 `esp32-c5`、`esp32-s3` 按词边界计入 esp32，功能清单和烧录命令不写入正文。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-10 stars:>3`。HTTP 200。`total_count=10773`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `pytorch/pytorch`（106051）、`vllm-project/vllm`（98963）、`unclecode/crawl4ai`（89081）、`OpenMontageInc/OpenMontage`（89028）。按总 star，本页顺序是 pytorch、vllm、crawl4ai、OpenMontage、career-ops。`page=4` 是总结果里的第 16 到第 20 条。`pytorch` 靠仓库名。`vllm` 的名称不等于 `llm`，描述里的 LLMs 也不等于 `llm`，靠话题 `llm`、`pytorch` 与 `transformer`。`crawl4ai` 靠话题 `llm` 与 `ai-agents`。`OpenMontage` 靠话题 `stable-diffusion`。上次第 4 页（2026-12-13，推送窗口更早）的正文是 pytorch 105947、vllm 98739、OpenMontage 87211、ruflo 84181，未命中的 career-ops 是 88118。`ruvnet/ruflo` 这次不在本页，不猜它现在的总 star。`crawl4ai` 新进入本页。pytorch、vllm、OpenMontage、career-ops 两处都是总 star，没有 24 小时字段。`OpenMontage` 本次搜索描述没有写流水线条数；README 写 10 条以上，表格 11 行。另有 1 条一行来自自动控制常青：`MRPT/mrpt`（2184，话题含 computer-vision）。它不在本查询本页。
  - 未命中：`career-ops-hq/career-ops`（总 star 88998；描述是 “Open-source AI job search agent and job finder ... Runs locally in Claude Code, Codex and other AI CLIs”。空格写法 “AI job search agent” 和 “AI CLIs” 都不等于 `ai-agents`，也没有 `llm`）。它的总 star 排在 OpenMontage 后面。2026-12-13 第 4 页它是 88118，当时夹在 vllm 和 OpenMontage 之间。两处都是总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-10 stars:>3`。HTTP 200。`total_count=37`，返回 5，规则保留 0，排除清单 1，未命中 4。剩余配额 24。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条，不是失败。返回的 5 条都在丢弃列表里，顺序按接口原样保留：`SickGear/SickGear.Docker`（13）、`linuxserver/docker-sickgear`（12）、`w0lfv/SickEaseOverlay`（12）、`feddelegrand7/sicher`（12）、`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（11）。三条 12 星按这个先后，不另猜测。上次第 4 页（2026-12-13，推送窗口 `pushed:>=2026-12-06`）返回的是技能镜像 11、MuSicX 9、两条 7 星和 SICKAG 6，`total_count` 是 33。`ufoptg/MuSicX`、`sadhub10/SIC-2026-Aulas-Pa-C-y-Pa-D`、`SICKAG/sick_safevisionary_base` 这次不在返回的 5 条里，不猜它们现在的总 star。技能镜像两次都是 11。这是总 star，没有 24 小时字段。剔除和未命中之后，本页没有以功率器件为最贴近领域的完整条目。
  - 名称词边界未命中：`SickGear/SickGear.Docker`（13；名称 `Sick` 后面还有字母，不等于 `sic`。搜索描述是 SickGear 容器）、`linuxserver/docker-sickgear`（12；名称同样是 sickgear，搜索描述为空）、`w0lfv/SickEaseOverlay`（12；名称 `Sick` 后面还有字母。搜索描述是减轻 3D 晕动的游戏画面叠层，不是碳化硅器件）、`feddelegrand7/sicher`（12；名称 `sicher` 里 sic 后面还有字母。搜索描述是 R 的运行时类型检查）。
  - 清单类排除：`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（11；仓库名含 awesome。搜索描述为空。脚本已标成清单类。本次没有读取 README）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-10 stars:>3`。HTTP 200。`total_count=458`，返回 5，规则保留 1，未命中 4。剩余配额 22。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条。本查询完整条目是 `fl4p/batmon-ha`（541）。按总 star，本查询本页顺序是 batmon-ha（541）、`hashicorp/consul-replicate`（525）、`dcnetio/web-dc-api`（510）、`dcm4che/dcm4chee-arc-light`（509）、`3dcitydb/3dcitydb`（492）。星数各不相同，顺序由总 star 决定。上次第 4 页（2026-12-13）的完整条目是 batpred 393 和 BMS_BLE-HA 385，当时本页另外三条是 3dcitydb 491、dcs-bios 444、dcmjs 359。`springfall2008/batpred`、`patman15/BMS_BLE-HA`、`DCS-Skunkworks/dcs-bios`、`dcmjs-org/dcmjs` 这次不在本页，不猜它们现在的总 star。`3dcitydb` 2026-12-13 第 4 页是 491，本次是 492。两处都是总 star，没有 24 小时字段。2026-12-16 第 3 页的 batmon-ha 是 540、consul-replicate 是 525。那一页和今天的 541、525 都是总 star。
  - 名称和搜索描述未命中电力电子：`consul-replicate`（525；名称里没有 `dc-dc`，描述是 Consul 的跨数据中心键值复制）、`web-dc-api`（510；名称里的 dc 不等于 `dc-dc`，描述是去中心化 Web 开发 SDK）、`dcm4chee-arc-light`（509；名称里的 dc 不等于 `dc-dc`，描述是 DICOM 归档）、`3dcitydb`（492；名称里的 dc 不等于 `dc-dc`，描述是 CityGML 数据库）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-10 stars:>3`。HTTP 200。`total_count=296`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。正文保留 `MRPT/mrpt`（2184）、`ROBOTIS-GIT/turtlebot3`（2116）、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`（1986）。按总 star，本查询本页顺序是 mrpt、awesome-NeRF-and-3DGS-SLAM、turtlebot3、AutonomousVehicleControlBeginnersGuide、cuVSLAM。`page=4` 是总结果里的第 16 到第 20 条。上次第 4 页（2026-12-13）是 turtlebot3 2115、教材 1983、mujoco_mpc 1794，未命中的 cuVSLAM 是 1944，人工剔除的 visual-slam-roadmap 是 1842。`google-deepmind/mujoco_mpc` 与 `changh95/visual-slam-roadmap` 这次不在本页，不猜它们现在的总 star。`MRPT` 重新进入本页。2026-12-16 第 3 页的 MRPT 也是 2184。turtlebot3、教材、cuVSLAM 两处都是总 star，没有 24 小时字段。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 清单类排除：`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM`（总 star 2173；仓库名含 awesome，话题含 `slam`。搜索描述写的是 NeRF 与 3D Gaussian Splatting 论文清单。脚本已标成清单类，正文不收，也不在别的领域留一行。本次没有读取 README）。
  - 未命中：`nvidia-isaac/cuVSLAM`（总 star 1949；名称 `cuVSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述是 “CUDA-accelerated visual odometry and SLAM library ...”。“SLAM” 是空格写法，不在强特征描述词里）。它的总 star 排在教材后面。2026-12-13 第 4 页它是 1944。两处都是总 star，没有 24 小时字段。

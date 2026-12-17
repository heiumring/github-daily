# GitHub 领域日报 · 2026-12-18

生成时间：2026-12-18 07:39（北京时间）。数据拉取开始于 2026-12-18 07:33:08（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-18（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-11 及之后有推送、总 star > 3。轮换页 `page = (当年第 352 天 mod 4) + 1 = 1`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 1 到第 5 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) 在自己的电脑上把一句描述写成整首歌，边生成边出声，不必把歌曲生成只留在云端。领域：AI。总 star 3749，没有 24 小时新增数据。它是本次 AI 新项目前 5 里新进来的仓库。
2. [M-Abozaid/airusb](https://github.com/M-Abozaid/airusb) 用一块 ESP32-S3 把打印机、扫描仪这类 USB 设备接到 Wi-Fi 上，电脑仍用原来的驱动，不必再买专用打印服务器。领域：嵌入式 Embedded。总 star 225，没有 24 小时新增数据。
3. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替编程代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender。领域：AI。总 star 31247，没有 24 小时新增数据。它仍是近 30 天新项目里星数最高的命中仓库。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)，stars today 1432；描述写成自主黑客代理，没有 `llm`，也不等于 `ai-agents`。其次是 [mattpocock/skills](https://github.com/mattpocock/skills)，stars today 1341；描述是工程师用的技能目录，没有 `llm`。窗口起点从 2026-11-17 移到 2026-11-18。昨日嵌入式新项目里的 [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo) 与 [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub) 的 `created_at` 都是 2026-11-17，已经出窗。昨日搜索总 star 分别是 302 和 227，不猜它们现在的总 star。

## A. 今日热度

Trending 页面解析到 11 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 0 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 11 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次仍写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案；16 张手绘图来自 CGHD，17 张计算机绘图用 Proteus、KiCad、EasyEDA 和 Tinkercad 一类软件画成，来自 Wikimedia Commons、GitHub 和 OSHWLab。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、105 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证写的是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：320
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；Play 菜单里有三款游戏。VirusTotal 徽章仍写 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。设置里的语言是英语或土耳其语。话题含 `esp32` 与 `esp32-s3`。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：306
- [cyyself/freeEUICC-HW](https://github.com/cyyself/freeEUICC-HW)
  - 说明：把一块 ESP32-S3 或 ESP32-C6 做成测试用的 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上，让本机配置文件管理器按 eSIM 的流程下载、启用、停用和删除配置，启用后的配置仍按普通 UICC 工作。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 开头写这个项目以前叫 esp32-euicc。规范写的是 GSMA SGP.22 v2.2.2，卡上带的是公开的 SGP.26 测试证书；运营商的生产 SM-DP+ 不接受这张卡，所以装不上运营商发给普通 eSIM 手机的正式配置。要求写的是 ESP-IDF v6.1，并写 ESP32 只有 3.3 V。许可证是 MIT。话题为空，靠描述里的 `esp32` 计入。接线、烧录和身份配置不写入正文。`created_at` 为 `2026-11-29T17:10:29Z`。
  - 领域：嵌入式 Embedded
  - 总 star：254
- [M-Abozaid/airusb](https://github.com/M-Abozaid/airusb)
  - 说明：用一块大约 5 美元的 ESP32-S3 把打印机、扫描仪、标签机这类 USB 设备变成 Wi-Fi 上的 USB/IP 设备，同一网络里的 Windows 或 Linux 电脑用厂家原驱动直接用，不必再装一套专用打印服务器软件。搜索描述写的是打印机、扫描仪或 U 盘，以及 400–700 KB/s。README 写 ESP32-S3 只有全速 USB，没有 480 Mbit/s 的高速；测过的机器包括 Epson L3210 的打印和扫描、Xprinter XP-420B，音频和低速 HID 标成实验。徽章写 ESPHome 2026.3 及以上、协议 USB/IP、许可证 GPL-3.0。公开仓库从 2026 年 12 月 4 日开始，README 写在此之前的无线打印从 2026 年 4 月做起。现成商品里的手机配网、爱普生手机打印和一键 Windows 程序不在这个开源树里。话题含 `esp32-s3`，按词边界计入 `esp32`。接线和烧录步骤不写入正文。`created_at` 为 `2026-12-04T15:52:55Z`。
  - 领域：嵌入式 Embedded
  - 总 star：225
- [chukwudiwhite/platformio](https://github.com/chukwudiwhite/platformio)
  - 说明：这不是 PlatformIO Labs 的代码仓库，而是一份自称独立、不获 PlatformIO Labs 认可的 Windows 参考页，用若干菜谱复述怎样为 ESP32 新建工程、加库、上传和做单元测试。搜索描述写成 “PlatformIO; cross-platform embedded development environment”。README 末尾写 PlatformIO 由 PlatformIO Labs 开发，本页是独立指南。页首徽章的类型是 Reference。搜索接口的语言字段是 Rust。话题含 `esp32` 与 `stm32`，所以按规则留下。菜谱和烧录步骤不写入正文。`created_at` 为 `2026-12-13T02:22:42Z`。
  - 领域：嵌入式 Embedded
  - 总 star：191
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：8855。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token、通过率和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：31247
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；同一张表把 12.2K 上下文写成 134.8 tok/s，并写 11.3K 上下文是 121.7 tok/s。64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行这次表格里写了体积，正文不展开这三行。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：8855
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。许可证徽章写 Apache 2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：7116
- [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)
  - 说明：边录屏幕边说话，把转录、关键时刻和截图交给 Claude Code、Codex 或 Cursor 这一类编程代理，让它们能对着一段录像回答，而不必只靠文字描述。搜索描述是 “Open-source, AI-native screen recorder”。README 写 AREC 是开放格式、版本 1.4，许可证徽章是 Apache-2.0。自托管一节写录制、转录、截图和 AREC 留在本机目录。桌面应用那一节写需要 Rust 1.88 或更新、Node.js 20.19 或更新；另一处命令行说明写 Node.js 18.17 或更新。话题含 `ai-agents`。话题里的 `mcp-server` 不是本次 AI 关键词，不另计。安装命令不写入正文。`created_at` 为 `2026-11-22T16:08:49Z`。
  - 领域：AI
  - 总 star：4014
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B，24 层按前奏、循环块、尾声排成 32 层，中间 8 层默认对每个 token 走两遍；后面接一个 20 亿参数的 DiT 和卷积解码器。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。配图替代文字写 2026 年 12 月 3 日 Artificial Analysis 人声榜上，托管的 ACE Music v1 排第一、Elo 1158。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：3749
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：781。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：对着一路陆续进来的彩色图像，在线估计相机位姿和稠密几何，用来压长轨迹上的漂移，而不必先把整段视频收齐再离线重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 写本仓库给的是技术报告里的几何流式基座模型，不含 GCR，按因果在线流式训练。新闻写 2026-11-21 放出了流式推理代码。和 V1 比的表用的是技术报告表 2 的序列平均、Sim(3) 对齐 ATE（米，越低越好）：KITTI 上 V1 是 24.07、2.0 在线是 17.56；VBR 上 V1 是 31.12、2.0 是 17.01；Oxford Spires 上 V1 是 8.25、2.0 是 6.17。表注写这是 11 条 KITTI、7 条 VBR、10 条 Oxford Spires 全时段轨迹。这些是 README 转述的报告数字，不是本次实测。许可证徽章是 CC BY-NC 4.0。arXiv 编号 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。运行命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：781
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：给 Unitree Go2 EDU 一条按规则走的室内外巡检路线，用已经测过的地图选观察点，并留下当时的轨迹和照片。搜索描述是 “Rule-based navigation for indoor and outdoor quadruped inspection”。README 写监督流程用的是测得的 LIO-SAM 地图、两层几何约束和 Dijkstra 路线。页首徽章写现场栈是 ROS 2 Humble。同一段室内回放写，把 IMU 轴旋转和横滚俯仰融合权重一起改掉之后，估计轨迹的垂直跨度从 5.97 米降到 0.89 米；这段对照用的是同一段 1040 秒室内记录。室内回放的标题写 22/22 次采集；室外仿真的标题写 8/8 个巡检停靠并返回。这些是 README 的说法，不是本次实测。许可证文件写的是权利与署名说明，并写它不授予修改或再分发这些材料的一般权利。话题含 `slam`。路线参数和运行步骤不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 1 页，本页是各查询按总 star 排序后的第 1 到第 5 条。

### 嵌入式 Embedded

- [ruvnet/RuView](https://github.com/ruvnet/RuView)
  - 说明：用普通 Wi-Fi 的反射做不用摄像头的空间感知，用来判断房间里有没有人、粗看姿态和生命体征，而不是再装一套视频监控。搜索描述写的是把商品 Wi-Fi 信号变成实时空间智能、生命体征和存在检测。README 写一张 9 美元的 ESP32 读反射，存在检测用的 v2 编码器是留出时间三元组准确率 82.3%；旧的 100% presence 是单类录音，已经撤回。设备端第一版姿态模型写 PCK@20 为 3.0%，并写实时路径仍是 `confidence=0` 的占位；MM-Fi 上的躯干 PCK@20 写单模型 82.69%、三模型集成 83.59%，README 写这是另一份已发布的基准，不是这块板上正在跑的模型。这些是 README 的数字，不是本次实测。话题含 `esp32` 与 `firmware`。话题里的 `mcp` 是裸 mcp，不是本次 AI 关键词。烧录和标定步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：107661
- [raysan5/raylib](https://github.com/raysan5/raylib)
  - 说明：给游戏和图形原型提供一个小的 C 库，让嵌入式和教学项目不用先搭一套完整引擎就能画图、处理输入。搜索描述是 “A simple and easy-to-use library to enjoy videogames programming”。README 写它适合原型、工具、图形应用、嵌入式系统和教学。话题含 `embedded` 与 `esp32`。话题里的 `riscv` 不等于 `risc-v`。提交徽章指向的标签是 6.2。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：36014
- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
  - 说明：在 ESP32 上做一只语音聊天机器人，把说话接到大模型，并用 MCP 去控别的端，而不是只在手机 App 里对话。搜索描述是 “An MCP-based chatbot”。README 点名 Qwen 和 DeepSeek，要求 ESP-IDF v6.0.1 或更新，推荐 `release/v6.1`，并写 5.x 不再支持；矩阵是 138 个板级目录、171 个变体，ESP32-S31 要 IDF 6.1。这些模型名不在搜索描述和话题里，话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题含 `esp32`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：34759
- [lvgl/lvgl](https://github.com/lvgl/lvgl)
  - 说明：给小 MCU 和带 3D 能力的 MPU 做一套免费的嵌入式界面库，用来在自己的板上画控件，而不必为每块屏重写一套 UI。搜索描述写可以直接用 C，也可以用 LVGL XML 做声明式界面。README 写一个典型界面大约要 100 kB RAM 和 200–300 kB 闪存，这些是 README 的说法，不是本次实测。话题含 `embedded-ui`（按词边界计入 `embedded`）、`esp32`、`stm32` 与 `zephyr`。集成步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25409
- [arendst/Tasmota](https://github.com/arendst/Tasmota)
  - 说明：给 ESP8266 和 ESP32 的现成智能家居设备换一套本地固件，用网页、定时器和规则做自动化，而不把控制交到云上。搜索描述写的就是网页配置、OTA、MQTT、HTTP、串口或 KNX。README 写了 Modbus，搜索话题没有 `modbus`，不另开一节。话题含 `esp32` 与 `firmware`。刷写步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25087
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13428。这条来自自动控制常青检索，不在嵌入式本查询前 5。

### AI

- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)
  - 说明：给编程代理加一条技能，让它先看仓库里已经有的东西、少写新代码，而不是为每个需求再铺一层新实现。搜索描述是 “Makes your AI agent think like the laziest senior dev in the room.” README 写 Ponytail 5 是一条提示词，紧凑版放在 `AGENTS.md`。页首图注写相对无技能基线少 53% 代码、41% 时间、26% 费用、45% token；对照图把 Ponytail 5 的代码量写成基线的 47%、输出 token 写成 55%。这些是 README 的说法，不是本次实测。话题含 `llm` 与 `ai-agents`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：215399
- [huggingface/transformers](https://github.com/huggingface/transformers)
  - 说明：用同一套模型定义去加载、推理和训练文本、视觉、音频和多模态模型，免得每个新模型都重写一遍训练和推理脚手架。搜索描述写的就是这个框架。README 写每个模型在 PyTorch 里定义一次，训练和推理都用这份定义。话题含 `llm`、`pytorch` 与 `transformer`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：169973
- [langgenius/dify](https://github.com/langgenius/dify)
  - 说明：把智能体工作流、模型接入和工具调用放在一个可以自托管的工作台里，让原型不用推倒重来就能接到生产。搜索描述写的是在云、VPC 或自托管环境里搭工作流。话题含 `llm`。话题里的 `mcp` 不是额外的 AI 关键词。描述里的 RAG 不参与归类。安装步骤不写入正文。
  - 领域：AI
  - 总 star：163246
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)
  - 说明：用节点图把扩散模型的推理和生成串起来，让图像、视频、音频和三维的每一步参数都能单独换，而不是只给一个黑盒按钮。搜索描述写它是模块化的扩散模型界面和后端。README 写节点图覆盖图像、视频、三维、音频和文本。话题含 `pytorch` 与 `stable-diffusion`（按词边界计入 `diffusion`）。安装步骤不写入正文。
  - 领域：AI
  - 总 star：151771

### 功率器件 Power Devices

本页没有以功率器件为归类的完整条目。

### 电力电子电源 Power Supply

本页没有可写入正文的仓库。

### 自动控制 Control

- [AtsushiSakai/PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics)
  - 说明：用可运行的 Python 示例配一本在线教材，把定位、建图、SLAM、路径规划和路径跟踪这些机器人算法放在一起对照，而不是只给公式。搜索描述是 “Python sample codes and textbook for robotics algorithms.”。这是算法示例加教材，不是公开课清单，正文保留。README 写本地安装要求 Python 3.13.x，许可证一节写 MIT。话题含 `slam`。话题里单独的 `control` 不等于 `control-systems`。运行步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：31132
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己打印、自己装的扫地机器人，用二维激光建图并在家里自己走，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能装出来，今天只能在仿真里跑，组装说明要等第一份物料单在真机上核对之后；清单里已经有一份粗略物料单。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。组装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13428
- [betaflight/betaflight](https://github.com/betaflight/betaflight)
  - 说明：给竞速、花飞、影视、长航时、微型机和固定翼这些无人机提供开源飞控固件，让不同厂家的飞控板用同一套飞控逻辑。搜索描述是 “Open Source Flight Controller Firmware”。README 写支持 STM32 F4、F7、G4、H5 和 H7，另有开发者预览的 C5 和 N6，以及 AT32F435、APM32、RP2350，还有实验性的 ESP32 和 X32。搜索话题没有这些词，不跨到嵌入式。话题含 `flight-controller`。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：11920
- [MichaelGrupp/evo](https://github.com/MichaelGrupp/evo)
  - 说明：用一个 Python 包去对齐、量误差和对照里程计与 SLAM 吐出来的轨迹，免得每换一个数据集就重写一套评测脚本。搜索描述是 “Python package for the evaluation of odometry and SLAM”。README 写支持 TUM 轨迹、KITTI 位姿、EuRoC 的 csv，以及带位姿或里程计话题的 ROS 和 ROS 2 bag；并写它不是某一个数据集协议的一对一复刻。要求 Python 3.11 及以上。话题含 `ros2` 与 `slam`。安装命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：4388

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和三笔仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式新项目一行）、lingbot-map-v2（自动控制完整，AI 新项目一行）、oomwoo（自动控制完整，嵌入式常青一行）。同一领域不再写第二行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200：`boraiks/circuitplan.com`、`melihkoray/phosphor`、`cyyself/freeEUICC-HW`、`M-Abozaid/airusb`、`chukwudiwhite/platformio`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`clipy-recorder/clipy`、`ACE-Music/ACE-Music-V1-Flash`、`Robbyant/lingbot-map-v2`、`vinodsite8596/melodics-ultimate`、`walmfml88886666/go2-rule-based-inspection-navigation`、`ruvnet/RuView`、`raysan5/raylib`、`78/xiaozhi-esp32`、`lvgl/lvgl`、`arendst/Tasmota`、`DietrichGebert/ponytail`、`huggingface/transformers`、`langgenius/dify`、`Comfy-Org/ComfyUI`、`AtsushiSakai/PythonRobotics`、`makerspet/oomwoo`、`betaflight/betaflight`、`Aleksoid1978/MPC-BE`、`MichaelGrupp/evo`、`SlashSci/slashsci-library`、`Finbuckle/Finbuckle.MultiTenant`。另三次仓库 API 读取 `Robbyant/lingbot-map`、`syssi/esphome-jk-bms`、`DCMTK/dcmtk`，都是 HTTP 200。`freeEUICC-HW` 的接线、烧录和身份配置未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`airusb` 的接线和烧录、`chukwudiwhite/platformio` 的菜谱、`ACE-Music` 的安装命令未写入正文。`circuitplan`、`phosphor`、`sculta`、`opengame`、`clipy`、`lingbot-map-v2`、`go2`、`RuView`、`raylib`、`xiaozhi`、`lvgl`、`Tasmota`、`ponytail`、`transformers`、`dify`、`ComfyUI`、`PythonRobotics`、`oomwoo`、`betaflight`、`evo` 的烧录、安装、装配、配网或运行步骤未写入正文。`LumiMod/Luminol`、`rileydeacon/s5-unlocker`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`Mut9u/dcent-os`、`gibletto/cvs2-naomi-dc`、`glacierbasil1835/fake-sick-script-portable`、`SicuWave/SicuSDK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`、`SickChill/sickchill`、`source-academy/sicp`、`SickGear/SickGear`、`microsoft/Sico`、`siconos/siconos`、`dalathegreat/Battery-Emulator`、`huangserva/3DCellForge`、`tbnobody/OpenDTU`、`dcm4che/dcm4che`、`langflow-ai/langflow`、`Patchsite8/klevgrand-slammer`、`Sixxxb/Afterfield` 未读取 README，按搜索描述和名称词边界判断。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 11 条，规则命中 0 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 11 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 11 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`openai/plugins` 11202→11204，`mattpocock/skills` 350812→350815，`shanraisshan/claude-code-best-practice` 72464→72469，`google-gemini/gemini-skills` 5927→5932，`gofiber/fiber` 40958→40960，`commaai/openpilot` 65293→65297，`aquasecurity/trivy` 40796→40797，`BitterSecurity/Decepticon` 19130→19135，`obra/superpowers` 339766→339768。`danieldaeschle/rusty-teams`（3047，669）和 `Zaneris/passenger`（2150，388）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 11 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`BitterSecurity/Decepticon`（19130，1432；描述写成自主黑客代理，没有 `llm`，也不等于 `ai-agents`；手法不写入正文）、`mattpocock/skills`（350812，1341；工程师用的技能目录，没有 `llm`，也不等于 `ai-agents`）、`shanraisshan/claude-code-best-practice`（72464，1270；“agentic engineering” 不等于 `ai-agents`，没有 `llm`）、`openai/plugins`（11202，1238；OpenAI Plugins，没有 `llm`）、`danieldaeschle/rusty-teams`（3047，669；本机的 Microsoft Teams 聊天客户端）、`obra/superpowers`（339766，576；“agentic skills framework” 不等于 `ai-agents`，没有 `llm`）、`gofiber/fiber`（40958，388；Go 的 Web 框架）与 `Zaneris/passenger`（2150，388；C# / .NET 的开源 IDE。两者 stars today 都是 388，并列；页面上 fiber 出现在 passenger 之前。passenger 描述末尾的 “coding agent” 不等于 `ai-agents`）、`aquasecurity/trivy`（40796，366；容器和代码仓库的漏洞扫描）、`commaai/openpilot`（65293，264；描述是给机器人用的操作系统，并写它给 300 款以上的车升级驾驶辅助。名称和描述都没有 `ros2`、`slam`、`mpc`、`pid` 或 `flight-controller`）、`google-gemini/gemini-skills`（5927，242；Gemini API 的技能目录。“model/agent interactions” 不等于 `ai-agents`，没有 `llm`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-18 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-18 stars:>2`。HTTP 200。`total_count=476`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`boraiks/circuitplan.com`（320）、`melihkoray/phosphor`（306）、`cyyself/freeEUICC-HW`（254）、`M-Abozaid/airusb`（225）、`chukwudiwhite/platformio`（191）。窗口起点从 2026-11-17 移到 2026-11-18。昨日这 5 条里，circuitplan、phosphor、freeEUICC-HW 的 `created_at` 都不早于 2026-11-18，仍在结果里。昨日搜索总 star 是 circuitplan 315、phosphor 304、freeEUICC-HW 252。今日是 320、306、254。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`sunsky007007-tech/sky-memo` 的 `created_at` 为 `2026-11-17T03:23:46Z`，`zacharyinserra/deskhub` 为 `2026-11-17T16:57:49Z`，都早于本次窗口起点，已经出窗。昨日搜索总 star 是 sky-memo 302、deskhub 227，不猜它们现在的总 star。`airusb` 与 `chukwudiwhite/platformio` 新进入返回的 5 条。`chukwudiwhite/platformio` 的 README 写它是独立指南，不是 PlatformIO Labs 的仓库。另有 1 条一行：`alesha-pro/llm.asm`（8855，话题含 bare-metal，来自 AI 检索）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-18 stars:>2`。HTTP 200。`total_count=3034`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（31247）、`alesha-pro/llm.asm`（8855）、`nexu-io/opengame`（7116）、`clipy-recorder/clipy`（4014）、`ACE-Music/ACE-Music-V1-Flash`（3749）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 sculta 29905、llm.asm 8725、opengame 7055、clipy 3993。今日是 31247、8855、7116、4014。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`Covex-Code/covex-neuron` 昨日在前 5，搜索总 star 是 3471；本次不在返回的 5 条里，不猜它现在的总 star。`ACE-Music/ACE-Music-V1-Flash` 新进入返回的 5 条，`created_at` 为 `2026-12-11T04:21:45Z`。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6；同一张表另写 12.2K 上下文 134.8 tok/s。00 行的体积列这次没有写出字节数。04 到 06 行表格里写了体积，正文不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（781，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-18 stars:>2`。HTTP 200。`total_count=9`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 25。`total_count=9`，接口只给了前 5 条，第 6 到第 9 条未猜测。昨日 `total_count` 也是 9。规则留下的 `slashsci-library` 经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 最高，其次是 6 星的 `SicuWave/SicuSDK`。其余三条都是 4 星：`SicTerm/sicterm`、`sichmesh/sich-firmware`、`SlashSci/slashsci-library`。脚本把命中和未命中拆开保存，三条 4 星的接口先后没有保留，未补查。昨日搜索里这五条也是 19、6、4、4、4。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`created_at` 为 `2026-11-22T15:54:05Z`。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，搜索描述是便携游戏脚本，与碳化硅无关）、`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-18 stars:>2`。HTTP 200。`total_count=103`，返回 5，规则保留 0，未命中 3，另有 2 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（350）、`rileydeacon/s5-unlocker`（175）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（140）、`Mut9u/dcent-os`（110）、`gibletto/cvs2-naomi-dc`（102）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-17 移到 2026-11-18。昨日搜索总 star 是 Luminol 344、s5-unlocker 172、lumix 135、dcent-os 110、cvs2-naomi-dc 100。今日是 350、175、140、110、102。这是两次搜索的总 star，没有 24 小时新增字段。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（350）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。`rileydeacon/s5-unlocker`（175）是 Lumix DC-S5 / DC-S5D 的 WebUSB 解锁工具，描述里的 DC-S5 同样不等于 `dc-dc`。`gibletto/cvs2-naomi-dc`（102）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（140；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。`Mut9u/dcent-os`（110；搜索描述是替换矿机原厂固件并按本地遥测自动调芯片。名称里的 dc 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。刷写和调参步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-18 stars:>2`。HTTP 200。`total_count=103`，返回 5，规则保留 3，未命中 2。剩余配额 21。规则留下的 `melodics-ultimate` 经人工剔除后，正文保留 `Robbyant/lingbot-map-v2`（781）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）。`lingbot-map-v2` 昨日搜索是 780，本次是 781。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（781）、`Patchsite8/klevgrand-slammer`（190）、`vinodsite8596/melodics-ultimate`（119）、`go2-rule-based-inspection-navigation`（69）、`Sixxxb/Afterfield`（62）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-17 移到 2026-11-18。`tum-vision/OrthoSLAM` 昨日搜索是 51，本次不在返回的 5 条里，不猜它现在的总 star。`Afterfield` 昨日搜索是 62，本次仍是 62。`klevgrand-slammer` 昨日搜索是 162，本次是 190。这些都是搜索总 star，没有 24 小时字段。`total_count` 昨日是 97，本次是 103。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 119；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录，并写 Melodics 是 Melodics Limited 的商标、本页是独立参考页。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 190；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 62；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-11 stars:>3`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-11 stars:>3`。HTTP 200。`total_count=1505`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=1`、`per_page=5`，本页是总结果里按总 star 排序后的第 1 到第 5 条。本查询正文：`ruvnet/RuView`（107661）、`raysan5/raylib`（36014）、`78/xiaozhi-esp32`（34759）、`lvgl/lvgl`（25409）、`arendst/Tasmota`（25087）。上次第 1 页写在 2026-12-14 的报告里，当时推送窗口是 `pushed:>=2026-12-07`，正文是 RuView 107300、raylib 35979、xiaozhi-esp32 34573、lvgl 25384、Tasmota 25082。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`RuView` 的设备端姿态模型仍写 PCK@20 为 3.0%，并写实时路径仍是 `confidence=0` 的占位；82.69% 与 83.59% 仍标明是 MM-Fi 上的另一份基准。`raylib` 的话题 `riscv` 不等于 `risc-v`。`lvgl` 的话题 `embedded-ui` 按词边界计入 `embedded`。`xiaozhi-esp32` 的话题 `mcp` 不是 AI 关键词，README 里的模型名不跨到 AI。`Tasmota` 的 README 写了 Modbus，搜索话题没有 `modbus`，不另开节。另有 1 条一行来自自动控制常青：`makerspet/oomwoo`（13428，话题含 esp32）。它不在本查询前 5。2026-12-14 第 1 页给它的一行是 13383，那也是当时的搜索总 star。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-11 stars:>3`。HTTP 200。`total_count=10853`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `DietrichGebert/ponytail`（215399）、`huggingface/transformers`（169973）、`langgenius/dify`（163246）、`Comfy-Org/ComfyUI`（151771）。按总 star，本页顺序是 ponytail、transformers、dify、langflow、ComfyUI。`page=1` 是总结果里的第 1 到第 5 条。`ponytail` 靠话题 `llm` 与 `ai-agents`。`transformers` 靠话题 `llm`、`pytorch` 与 `transformer`。`dify` 靠话题 `llm`。`ComfyUI` 靠话题 `pytorch` 与 `stable-diffusion`。上次第 1 页（2026-12-14，推送窗口更早）的正文是 ponytail 211891、transformers 169794、dify 162992、ComfyUI 151188，未命中的 langflow 是 157249。同一批仓库，两处都是总 star，没有 24 小时字段。`ponytail` 的页首图注仍是少 53% 代码、41% 时间、26% 费用、45% token；对照图仍把代码量写成基线的 47%、输出 token 写成 55%。
  - 未命中：`langflow-ai/langflow`（总 star 157358；描述是 “AI-powered agents and workflows”，不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 dify 和 ComfyUI 之间。2026-12-14 第 1 页它是 157249。两处都是总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-11 stars:>3`。HTTP 200。`total_count=37`，返回 5，规则保留 0，未命中 4，另有 1 条只命中 AI。剩余配额 24。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条，不是失败。返回的 5 条按总 star 是 `SickChill/sickchill`（2448）、`source-academy/sicp`（1026）、`SickGear/SickGear`（810）、`microsoft/Sico`（336）、`siconos/siconos`（189）。星数各不相同，顺序由总 star 决定。名称词边界都没有命中 `sic`，本页没有以功率器件为最贴近领域的完整条目。上次第 1 页（2026-12-14，推送窗口 `pushed:>=2026-12-07`）返回的是 sickchill 2449、sicp 1026、SickGear 809、Sico 328、`Yuri-NagaSaki/SICK` 256，`total_count` 是 40。`SICK` 这次不在返回的 5 条里，不猜它现在的总 star。`siconos` 新进入返回的 5 条。sickchill、sicp、SickGear、Sico 两处都是总 star，没有 24 小时字段。
  - 名称词边界未命中：`sickchill`（2448；名称 `SickChill` 不等于 `sic`。搜索描述是 “Less rage, more chill.”）、`sicp`（1026；名称 `sicp` 里 sic 后面还有字母，不等于 `sic`。搜索描述是 SICP 教材的 XML 源）、`SickGear`（810；名称 `SickGear` 不等于 `sic`。搜索描述是 Sick-Beard 的电视自动化分支）、`siconos`（189；名称 `siconos` 里 sic 后面还有字母，不等于 `sic`。搜索描述是非光滑动力系统的仿真框架）。
  - 只命中 AI、不在 AI 常青前 5，不跨节：`microsoft/Sico`（336；名称 `Sico` 不等于 `sic`。搜索描述是企业数字工人平台。话题含 `llm`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-11 stars:>3`。HTTP 200。`total_count=451`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 22。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条。规则留下的 `Finbuckle.MultiTenant` 经人工剔除后，本页没有可写入正文的仓库。按总 star，本查询本页顺序是 `dalathegreat/Battery-Emulator`（3087）、`huangserva/3DCellForge`（2720）、`tbnobody/OpenDTU`（2222）、`Finbuckle/Finbuckle.MultiTenant`（1638）、`dcm4che/dcm4che`（1470）。星数各不相同，顺序由总 star 决定。上次第 1 页（2026-12-14）剔除 Finbuckle 之后的完整条目是 `syssi/esphome-jk-bms`（1071），当时本页另外是 Battery-Emulator 3081、OpenDTU 2221、Finbuckle 1637、`DCMTK/dcmtk` 922。`3DCellForge` 与 `dcm4che` 新进入返回的 5 条。Battery-Emulator、OpenDTU、Finbuckle 两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`Finbuckle/Finbuckle.MultiTenant`（总 star 1638）。搜索描述末尾是 “Finbuckle LLC”，不是谐振变换器。README 版本标记是 11.0.3，并写本发行支持 .NET 11。正文不收。`pushed_at` 为 `2026-12-17T19:56:35Z`。
  - 名称和搜索描述未命中电力电子：`Battery-Emulator`（3087；描述里的 `inverters` 是复数，不等于 `inverter`。描述写的是把电动车电池包配太阳逆变器做固定储能）、`3DCellForge`（2720；名称里没有 `dc-dc`，描述是交互式三维模型生成）、`dcm4che`（1470；名称里的 dc 不等于 `dc-dc`，描述是 Java 的 DICOM 实现）。`OpenDTU`（2222；描述里的 `Inverters` 是复数，不等于 `inverter`。话题含 `esp32`，描述里的 ESP32 也计入嵌入式，但不在嵌入式常青前 5，不跨节）。
  - 不在本页的上一页条目：仓库 API 读取 `syssi/esphome-jk-bms`，`pushed_at` 为 `2026-12-14T09:10:02Z`，仍晚于本次 `pushed:>=2026-12-11`，`stargazers_count` 是 1078。本页最低的搜索总 star 是 dcm4che 的 1470，1078 低于这一档，所以不在第 1 页的 5 条里。2026-12-14 的搜索总 star 是 1071。1078 是仓库 API 的计数，1071 是当时的搜索总 star，来源不同，不把差值写成 24 小时新增。`DCMTK/dcmtk` 的仓库 API `pushed_at` 为 `2026-12-17T13:15:54Z`，`stargazers_count` 是 924，同样低于本页最低的 1470。2026-12-14 的搜索总 star 是 922。两处来源不同，不把差值写成今日新增。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-11 stars:>3`。HTTP 200。`total_count=295`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。人工剔除播放器之后，正文保留 `AtsushiSakai/PythonRobotics`（31132）、`makerspet/oomwoo`（13428）、`betaflight/betaflight`（11920）、`MichaelGrupp/evo`（4388）。按总 star，本查询本页顺序是 PythonRobotics、oomwoo、betaflight、MPC-BE、evo。`page=1` 是总结果里的第 1 到第 5 条。上次第 1 页（2026-12-14）的正文是 PythonRobotics 31103、lingbot-map 19623、oomwoo 13383、betaflight 11894，人工剔除的 MPC-BE 是 4826。`MichaelGrupp/evo` 新进入本页。PythonRobotics、oomwoo、betaflight、MPC-BE 两处都是总 star，没有 24 小时字段。`oomwoo` 同时命中嵌入式的 esp32，完整条目在这里。`Robbyant/lingbot-map` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-10T03:25:30Z`，早于本次 `pushed:>=2026-12-11`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 19652，话题仍含 `slam` 与 `computer-vision`。2026-12-14 的搜索总 star 是 19623。两处来源不同，不把差值写成 24 小时新增，也不在 AI 常青留一行。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Aleksoid1978/MPC-BE`（总 star 4848；名称命中 `mpc`）。搜索描述写的是 Windows 上的通用音视频播放器。README 正文是 Media Player Classic - Black Edition，许可证写 GPL v3。这不是模型预测控制。正文不收。

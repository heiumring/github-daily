# GitHub 领域日报 · 2026-12-22

生成时间：2026-12-22 07:40（北京时间）。数据拉取开始于 2026-12-22 07:34:55（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-22（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-15 及之后有推送、总 star > 3。轮换页 `page = (当年第 356 天 mod 4) + 1 = 1`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 1 到第 5 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [NVIDIA/garak](https://github.com/NVIDIA/garak) 用来检查接了大模型的应用会不会以不想要的方式失败，覆盖幻觉、数据泄漏和提示注入这类问题。领域：AI。总 star 11852，24 小时新增 star 647。它是今日热度里星数新增最高的领域命中。
2. [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell) 把只服务一部手机、只打开一个本地网页的 LTE 基站做到一块 ESP32-S31 上，不必再外接软件无线电和单独的核心网。领域：嵌入式 Embedded。总 star 524，没有 24 小时新增数据。README 写测试只在屏蔽实验室里做过，发射受当地频谱规定约束。
3. [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) 用大模型给自选股做每日分析，把结论、评分和风险推到看板上，覆盖多地股票和 ETF。领域：AI。总 star 78112，24 小时新增 star 110。

今日热度页解析到 15 条，领域命中 2 条。页面上 24 小时新增最高的是 [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)，stars today 1919；描述是编程代理导演的发布影片，没有 `llm`，也不等于 `ai-agents`。其次是 [google/GNM](https://github.com/google/GNM)，stars today 1826。新项目窗口起点从 2026-11-21 移到 2026-11-22，常青推送窗口从 2026-12-14 移到 2026-12-15，常青页从第 4 页换回第 1 页。昨日嵌入式新项目里的 [cyyself/freeEUICC-HW](https://github.com/cyyself/freeEUICC-HW) 的 `created_at` 是 `2026-11-29T17:10:29Z`，仍在窗口内，但不在本次返回的前 5，昨日搜索总 star 是 265，不猜它现在的总 star。[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 昨日搜索总 star 是 7552，今日是 9478。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成今日新增。

## A. 今日热度

Trending 页面解析到 15 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 2 条。清单类排除 0 条。

### AI

- [NVIDIA/garak](https://github.com/NVIDIA/garak)
  - 说明：检查一个接了大模型的应用会不会以不想要的方式失败，从裸模型测到带护栏和工具的完整应用。搜索描述是 “the LLM vulnerability scanner”。README 写它是生成式 AI 的红队和评估套件，探针超过 190 个，覆盖幻觉、数据泄漏、提示注入、虚假信息、有毒输出和越狱等失败类型；静态、动态和自适应探针可以组合。许可证徽章是 Apache 2.0。arXiv 徽章指向 2406.11036。页面没有 topics，靠描述里的 `llm` 计入。探针用法不写入正文。
  - 领域：AI
  - 总 star：11852
  - 24 小时新增 star：647
- [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)
  - 说明：用大模型给自选股做每日分析，把核心结论、评分、趋势和风险警报收成决策看板，并推到企业微信、飞书、Telegram、Discord、Slack 或邮箱，免得自己拼行情和新闻。搜索描述写的是多市场行情、实时新闻、决策看板和自动推送，并写可以零成本定时运行。README 写覆盖 A 股、港股、美股、日股、韩股、台股、澳股和 ETF，内置 20 种策略问股；默认用 AkShare、Baostock、YFinance 等免费行情源，并写免费源受上游限流、接口变动和网络波动影响，稳定性不保证。许可证徽章是 MIT。Python 徽章是 3.10+。arXiv 徽章指向 2608.26990。页面没有 topics，靠描述里的 `llm` 计入。部署步骤不写入正文。
  - 领域：AI
  - 总 star：78112
  - 24 小时新增 star：110

嵌入式、功率器件、电力电子电源、自动控制在这 15 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的 UDP 和 TCP。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 写任意 ESP32-S3 都应能用，框架是 ESP-IDF 6.1.1；默认固件是只收的扫描器，构建会检查它不含发射代码。接入网络那一侧，README 写最近一轮 24 次里 24 次都用 SoftSIM 签入、拿到运营商地址，并做了 DNS、UDP 和 TCP；射频一侧始终是接到运营商核心网的实验室小区，不是公共基站。同一页写 LTE 频率是许可频段，未经许可发射几乎到处都违法，发射默认关闭，支持的用法是屏蔽实验室里接到有权使用的测试小区。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：9478
- [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)
  - 说明：把「一部手机打开一个网页」所需的 LTE 基站收到一块 ESP32-S31 上：同一块芯片发 LTE、给测试 SIM 做鉴权，并提供那个网页，演示不需要外接软件无线电和单独的核心网。搜索描述是 “A single-chip LTE base station on ESP32-S31.”，并写在屏蔽实验室里用 iPhone 16 和 vivo S17t 测过。README 的警告写：烧录、上电或复位即使没有测试用户也可能开始发射；一部已经响应的手机可以让板子一直发射；测试是在射频屏蔽环境里做的，要遵守当地频谱规定、取得所需授权，并避免干扰其他用户。同一页写默认演示只提供这一页本地网页，语音、短信、普通寻呼和多用户调度都不支持；并写两部手机在各自关掉 Wi-Fi 的屏蔽测试里都通过 LTE 登记、打开了板子上的页面。屏蔽测试表写 iPhone 16 在开播后 7.6 秒登记，板子在 14.0 秒收到首页请求，其中包含人工操作时间。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题为空，靠描述里的 `esp32` 计入。README 把 NoModem 列为手机一侧的相关项目。频率、烧录、鉴权和接入步骤不写入正文。`created_at` 为 `2026-12-21T10:00:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：524
- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次仍写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、105 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证写的是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：363
- [TKasperczyk/jarvis-arc](https://github.com/TKasperczyk/jarvis-arc)
  - 说明：给一块 Waveshare ESP32-S3 圆屏徽章准备固件和配套研究笔记，用来做语音交互和桌面侧的参考实现，而不是一份装上就能用的成品。搜索描述是 “ESP32-S3 voice & USB Windows overtake firmware + OpenAI Skydive protocol research and WebRTC tooling”。README 写仓库里有徽章固件、Windows 辅助脚本、Hyprland/Sway 上的电脑操作接口，以及一份协议研究笔记和可运行的语音概念验证；并写个人家用语音后端和主机侧协调程序不在这个仓库里，应把它当作参考代码。同一页写只应在自己拥有或获准控制的机器上使用。许可证写原创代码和研究笔记是 MIT。话题为空，靠描述里的 `esp32` 计入。描述里的 MCP 不是本次 AI 关键词，不跨到 AI。烧录、接管和接入步骤不写入正文。`created_at` 为 `2026-12-16T17:27:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：275
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：9337。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token、通过率和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：35247
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；同一张表把 12.2K 上下文写成 134.8 tok/s，并写 11.3K 上下文是 121.7 tok/s。64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行和 04 到 06 行的体积列这次不展开。许可证徽章是 MITNC-1.0。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：9337
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上。许可证徽章写 Apache 2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：7392
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B，24 层按前奏、循环块、尾声排成 32 层，中间 8 层默认对每个 token 走两遍；后面接一个 20 亿参数的 DiT 和卷积解码器。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。配图替代文字写 2026 年 12 月 3 日 Artificial Analysis 人声榜上，托管的 ACE Music v1 排第一、Elo 1158。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：7083
- [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)
  - 说明：录下屏幕和讲解，把转写、关键时刻和截图交给编程代理，这样复现一个界面问题时不用再把操作一步步写成文字。搜索描述是 “Open-source, AI-native screen recorder. Record your screen and talk; AI agents like Claude Code, Codex and Cursor get the transcript, key moments and screenshots.” README 写有 macOS 和 Windows 应用，转写在本机做：macOS 用 Apple speech，也可以用 Parakeet 或 Whisper。许可证徽章是 Apache-2.0。话题含 `ai-agents`。话题里的 `mcp-server` 是裸 mcp，不另计。安装步骤不写入正文。`created_at` 为 `2026-11-22T16:08:49Z`。
  - 领域：AI
  - 总 star：4949
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：824。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：从连续进来的彩色图像里在线估计相机位姿和稠密几何，用来边走边建三维，并压低长轨迹上的漂移。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 写本仓库提供技术报告里的几何流式基座模型，不含 GCR，按因果在线流式训练。对照表写序列平均、按 Sim(3) 对齐的绝对轨迹误差：KITTI 上 V1 流式 24.07 米、2.0 在线流式 17.56 米；VBR 是 31.12 对 17.01；Oxford Spires 是 8.25 对 6.17。表注写这些数来自技术报告表 2，覆盖全部 11 条 KITTI、7 条 VBR 和 10 条 Oxford Spires 全时长轨迹。这些是 README 的数字，不是本次实测。许可证徽章是 CC BY-NC 4.0。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。推理命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：824

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 1 页，本页是各查询按总 star 排序后的第 1 到第 5 条。

### 嵌入式 Embedded

- [ruvnet/RuView](https://github.com/ruvnet/RuView)
  - 说明：用普通 Wi-Fi 的反射做不用摄像头的空间感知，用来判断房间里有没有人、粗看姿态和生命体征，而不是再装一套视频监控。搜索描述写的是把商品 Wi-Fi 信号变成实时空间智能、生命体征和存在检测。README 写一张 9 美元的 ESP32 读反射，存在检测用的 v2 编码器是留出时间三元组准确率 82.3%；旧的 100% presence 是单类录音，已经撤回。设备端第一版姿态模型写 PCK@20 为 3.0%，并写实时路径仍是 `confidence=0` 的占位；MM-Fi 上的躯干 PCK@20 写单模型 82.69%、三模型集成 83.59%，README 写这是另一份已发布的基准，不是这块板上正在跑的模型。这些是 README 的数字，不是本次实测。话题含 `esp32` 与 `firmware`。话题里的 `mcp` 是裸 mcp，不是本次 AI 关键词。烧录和标定步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：108278
- [raysan5/raylib](https://github.com/raysan5/raylib)
  - 说明：给游戏和图形原型提供一个小的 C 库，让嵌入式和教学项目不用先搭一套完整引擎就能画图、处理输入。搜索描述是 “A simple and easy-to-use library to enjoy videogames programming”。README 写它适合原型、工具、图形应用、嵌入式系统和教学。许可证是未经修改的 zlib/libpng。话题含 `embedded` 与 `esp32`。话题里的 `riscv` 不等于 `risc-v`。提交徽章指向的标签是 6.2。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：36070
- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
  - 说明：在 ESP32 上做一只语音聊天机器人，把说话接到大模型，并用 MCP 去控别的端，而不是只在手机 App 里对话。搜索描述是 “An MCP-based chatbot”。README 点名 Qwen 和 DeepSeek，要求 ESP-IDF v6.0.1 或更新，推荐 `release/v6.1`，并写 5.x 不再支持；矩阵是 138 个板级目录、171 个变体，ESP32-S31 要 IDF 6.1。这些模型名不在搜索描述和话题里，话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题含 `esp32`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：34901
- [lvgl/lvgl](https://github.com/lvgl/lvgl)
  - 说明：给小 MCU 和带 3D 能力的 MPU 做一套嵌入式界面库，用来在自己的板上画控件，而不必为每块屏重写一套 UI。搜索描述写可以直接用 C，也可以用 LVGL XML 做声明式界面。README 写一个典型界面大约要 100 kB RAM 和 200–300 kB 闪存，库本身按 MIT 分发；并写 LVGL Pro 的商业使用要另付许可。这些是 README 的说法，不是本次实测。话题含 `embedded-ui`（按词边界计入 `embedded`）、`esp32`、`stm32` 与 `zephyr`。集成步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25438
- [arendst/Tasmota](https://github.com/arendst/Tasmota)
  - 说明：给 ESP8266 和 ESP32 的现成智能家居设备换一套本地固件，用网页、定时器和规则做自动化，而不把控制交到云上。搜索描述写的就是网页配置、OTA、MQTT、HTTP、串口或 KNX。README 写了 Modbus，也写 ESP32 可以不经 MQTT 直接做 Matter。搜索话题没有 `modbus`，不另开一节。许可证写 GPL-3.0-only。话题含 `esp32` 与 `firmware`。刷写步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：25102
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13456。这条来自自动控制常青检索，不在嵌入式本查询前 5。

### AI

- [huggingface/transformers](https://github.com/huggingface/transformers)
  - 说明：用同一套模型定义去加载、推理和训练文本、视觉、音频和多模态模型，免得每个新模型都重写一遍训练和推理脚手架。搜索描述写的就是这个框架。README 写每个模型在 PyTorch 里定义一次，训练和推理都用这份定义。话题含 `llm`、`pytorch` 与 `transformer`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：170099
- [langgenius/dify](https://github.com/langgenius/dify)
  - 说明：把智能体工作流、模型接入和工具调用放在一个可以自托管的工作台里，让原型不用推倒重来就能接到生产。搜索描述写的是在云、VPC 或自托管环境里搭工作流。话题含 `llm`。话题里的 `mcp` 不是额外的 AI 关键词。描述里的 RAG 不参与归类。安装步骤不写入正文。
  - 领域：AI
  - 总 star：163476
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)
  - 说明：用节点图把扩散模型的推理和生成串起来，让图像、视频、音频和三维的每一步参数都能单独换，而不是只给一个黑盒按钮。搜索描述写它是模块化的扩散模型界面和后端。README 写节点图覆盖图像、视频、三维、音频和文本，并写重点是本地消费级硬件。搜索描述里的 “fastest” 和 README 里的 “most optimized” 都是仓库自己的说法，不是本次实测。话题含 `pytorch` 与 `stable-diffusion`（按词边界计入 `diffusion`）。安装步骤不写入正文。
  - 领域：AI
  - 总 star：152357

### 功率器件 Power Devices

本页没有以功率器件为归类的完整条目。

### 电力电子电源 Power Supply

本页没有可写入正文的仓库。

### 自动控制 Control

- [AtsushiSakai/PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics)
  - 说明：用可运行的 Python 示例配一本在线教材，把定位、建图、SLAM、路径规划和路径跟踪这些机器人算法放在一起对照，而不是只给公式。搜索描述是 “Python sample codes and textbook for robotics algorithms.”。这是算法示例加教材，不是公开课清单，正文保留。README 写本地安装要求 Python 3.13.x，License 一节写 MIT。话题含 `slam`。话题里单独的 `control` 不等于 `control-systems`。运行步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：31164
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己打印、自己装的扫地机器人，用二维激光建图并在家里自己走，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能装出来，今天只能在仿真里跑，组装说明要等第一份物料单在真机上核对之后；清单里已经有一份粗略物料单。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。组装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13456
- [betaflight/betaflight](https://github.com/betaflight/betaflight)
  - 说明：给竞速、花飞、影视、长航时、微型机和固定翼这些无人机提供开源飞控固件，让不同厂家的飞控板用同一套飞控逻辑。搜索描述是 “Open Source Flight Controller Firmware”。README 写支持 STM32 F4、F7、G4、H5 和 H7，另有开发者预览的 C5 和 N6，以及 AT32F435、APM32、RP2350，还有实验性的 ESP32 和 X32。搜索话题没有这些词，不跨到嵌入式。许可证徽章是 GPL v3。话题含 `flight-controller`。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：11933
- [MichaelGrupp/evo](https://github.com/MichaelGrupp/evo)
  - 说明：用一个 Python 包去对齐、量误差和对照里程计与 SLAM 吐出来的轨迹，免得每换一个数据集就重写一套评测脚本。搜索描述是 “Python package for the evaluation of odometry and SLAM”。README 写支持 TUM 轨迹、KITTI 位姿、EuRoC 的 csv，以及带位姿或里程计话题的 ROS 和 ROS 2 bag；并写它不是某一个数据集协议的一对一复刻。要求 Python 3.11 及以上。许可证写 GPL-3.0 或更新。话题含 `ros2` 与 `slam`。安装命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：4389

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式新项目一行）、lingbot-map-v2（自动控制完整，AI 新项目一行）、oomwoo（自动控制完整，嵌入式常青一行）。同一领域不再写第二行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200：`NVIDIA/garak`、`ZhuLinsen/daily_stock_analysis`、`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`boraiks/circuitplan.com`、`TKasperczyk/jarvis-arc`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`ACE-Music/ACE-Music-V1-Flash`、`clipy-recorder/clipy`、`Robbyant/lingbot-map-v2`、`ruvnet/RuView`、`raysan5/raylib`、`78/xiaozhi-esp32`、`lvgl/lvgl`、`arendst/Tasmota`、`huggingface/transformers`、`langgenius/dify`、`Comfy-Org/ComfyUI`、`AtsushiSakai/PythonRobotics`、`makerspet/oomwoo`、`betaflight/betaflight`、`MichaelGrupp/evo`、`noahrojas/corel-particleshop`、`Manas-H13/SIC-Ecommerce-MVK`、`MONader30NK/SICXE_OnePass_Assembler`、`Finbuckle/Finbuckle.MultiTenant`、`Aleksoid1978/MPC-BE`、`vinodsite8596/melodics-ultimate`。另五次仓库 API 读取都是 HTTP 200：`DietrichGebert/ponytail`、`SickChill/sickchill`、`microsoft/Sico`、`AtsushiSakai/PythonRobotics`、`Aleksoid1978/MPC-BE`。`NoModem` 的烧录、扫频和接入步骤未写入正文。`ChipCell` 的频率、烧录、鉴权和接入步骤未写入正文。`jarvis-arc` 的烧录、接管和接入步骤未写入正文。`llm.asm` 的 00 行和 04 到 06 行体积未展开。`garak` 的探针用法未写入正文。`circuitplan`、`sculta`、`opengame`、`ACE-Music`、`clipy`、`lingbot-map-v2`、`RuView`、`raylib`、`xiaozhi-esp32`、`lvgl`、`Tasmota`、`transformers`、`dify`、`ComfyUI`、`PythonRobotics`、`oomwoo`、`betaflight`、`evo`、`daily_stock_analysis` 的安装、烧录、装配、配网或运行步骤未写入正文。`SicuWave/SicuSDK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`、`LumiMod/Luminol`、`rileydeacon/s5-unlocker`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`Mut9u/dcent-os`、`gibletto/cvs2-naomi-dc`、`source-academy/sicp`、`SickGear/SickGear`、`siconos/siconos`、`hexlet-volunteers/hexlet-sicp`、`DavidVentura/motion-sickness-app`、`dalathegreat/Battery-Emulator`、`huangserva/3DCellForge`、`tbnobody/OpenDTU`、`dcm4che/dcm4che`、`msitarzewski/agency-agents`、`langflow-ai/langflow`、`Patchsite8/klevgrand-slammer`、`Sixxxb/Afterfield`、`tum-vision/OrthoSLAM` 未读取 README，按搜索描述和名称词边界判断。`dcent-os` 的刷写和调参未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 15 条，规则命中 2 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 15 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 15 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`Leonxlnx/cinetic` 8759→8760，`google/GNM` 6539→6544，`openhackai/OpenHack` 4036→4038，`debpalash/VoiceStudio` 133094→133097，`fastrepl/anarlog` 12503→12504，`HKUDS/Vibe-Trading` 41670→41672，`NVIDIA/garak` 11852→11855，`scenario-labs/skills` 5651→5652，`HuskerMinion/techo5` 1704→1705，`HiveForensics-AI/knolo-core` 1179→1180，`ZhuLinsen/daily_stock_analysis` 78112→78113，`MengTo/Skills` 12396→12398。`affaan-m/ECC`（326291，605）、`1jehuang/jcode`（23417，454）、`deepseek-ai/3FS`（11575，482）两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 15 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`Leonxlnx/cinetic`（8759，1919；编程代理导演的发布影片，没有 `llm`，也不等于 `ai-agents`）、`google/GNM`（6539，1826；参数化人体模型和感知栈）、`debpalash/VoiceStudio`（133094，1738；本机语音工作室，描述里没有 `llm`）、`openhackai/OpenHack`（4036，1189；开源渗透测试框架，没有领域关键词。手法不写入正文）、`fastrepl/anarlog`（12503，791；本机会议笔记，描述里的 AI 是弱词）、`affaan-m/ECC`（326291，605；编程代理的技能和记忆框架，没有 `llm`，也不等于 `ai-agents`）、`MengTo/Skills`（12396，550；给设计和建造用的代理技能。“AI coding agents” 不等于 `ai-agents`，没有 `llm`）、`deepseek-ai/3FS`（11575，482；面向 AI 训练和推理的分布式文件系统，描述里没有 `llm`）、`HiveForensics-AI/knolo-core`（1179，471；“AI agents” 是空格写法，不等于 `ai-agents`。描述里的 MCP 不是本次关键词）、`1jehuang/jcode`（23417，454；Rust 写的编程代理外壳，“coding agent” 不等于 `ai-agents`）、`HKUDS/Vibe-Trading`（41670，302；“Trading Agent” 不等于 `ai-agents`，没有 `llm`）、`HuskerMinion/techo5`（1704，158；Echo Show 5 的替代固件。描述里的 firmware 不是强特征词，名称也没有 `esp32`）、`scenario-labs/skills`（5651，102；给代理准备图像、视频、音频和三维素材的技能。“AI agent” 不等于 `ai-agents`，没有 `llm`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-22 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-22 stars:>2`。HTTP 200。`total_count=485`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `corel-particleshop` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（9478）、`whstudio123/ChipCell`（524）、`boraiks/circuitplan.com`（363）、`TKasperczyk/jarvis-arc`（275）。窗口起点从 2026-11-21 移到 2026-11-22。昨日这几条里，NoModem、circuitplan、jarvis-arc 的 `created_at` 都不早于 2026-11-22，仍在结果里。昨日搜索总 star 是 NoModem 7552、circuitplan 346、jarvis-arc 251。今日是 9478、363、275。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`cyyself/freeEUICC-HW` 的 `created_at` 为 `2026-11-29T17:10:29Z`，仍在窗口内，昨日搜索总 star 是 265，本次不在返回的 5 条里，不猜它现在的总 star。`ChipCell` 新进入返回的 5 条，`created_at` 为 `2026-12-21T10:00:52Z`。另有 1 条一行：`alesha-pro/llm.asm`（9337，话题含 bare-metal，来自 AI 检索）。它不在本查询前 5。
  - 人工剔除：`noahrojas/corel-particleshop`（总 star 394；话题含 `esp32`）。搜索描述是 Windows 上给照片编辑器用的粒子笔刷插件。README 标题是 Corel Particleshop，写的是 PaintShop Pro 和 Photoshop 一类宿主里的笔刷，页首类型徽章是 Reference。全文没有 ESP32。话题里同时堆了 `arkit`、`gps-data`、`skyhook`，和正文对不上。话题里的 `esp32` 是话题堆砌。正文不收。`created_at` 为 `2026-12-15T23:08:59Z`。昨日搜索总 star 是 393，本次是 394。两处都是搜索总 star，没有 24 小时字段。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-22 stars:>2`。HTTP 200。`total_count=3133`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（35247）、`alesha-pro/llm.asm`（9337）、`nexu-io/opengame`（7392）、`ACE-Music/ACE-Music-V1-Flash`（7083）、`clipy-recorder/clipy`（4949）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 sculta 34039、llm.asm 9216、opengame 7326、ACE-Music 6237。今日是 35247、9337、7392、7083。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`clipy-recorder/clipy` 昨日不在返回的 5 条里，昨日搜索总 star 是 4262；它的 `created_at` 是 `2026-11-22T16:08:49Z`，仍在窗口内，本次以 4949 回到前 5。两处都是搜索总 star，没有 24 小时字段。`sai2fast/zword` 昨日在返回的 5 条里，搜索总 star 是 4516，未命中；本次不在返回的 5 条里，不猜它现在的总 star。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6；同一张表另写 12.2K 上下文 134.8 tok/s。00 行和 04 到 06 行的体积列这次不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（824，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-22 stars:>2`。HTTP 200。`total_count=6`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 25。`total_count=6`，接口只给了前 5 条，第 6 条未猜测。昨日 `total_count` 是 8。规则留下的 `SIC-Ecommerce-MVK` 和 `SICXE_OnePass_Assembler` 经人工剔除后，正文无新项目。按总 star，6 星的 `SicuWave/SicuSDK` 最高。三条都是 4 星：`Manas-H13/SIC-Ecommerce-MVK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`。`MONader30NK/SICXE_OnePass_Assembler` 是 3 星。脚本把命中和未命中拆开保存，三条 4 星的接口先后没有完整保留，未补查。昨日返回的 5 条是 fake-sick 19、SicuSDK 6、sicterm 4、sich-firmware 4、SIC-Ecommerce-MVK 4。`glacierbasil1835/fake-sick-script-portable` 这次不在返回的 5 条里，昨日搜索总 star 是 19，不猜它现在的总 star。SicuSDK、sicterm、sich-firmware、SIC-Ecommerce-MVK 两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 人工剔除：`MONader30NK/SICXE_OnePass_Assembler`（总 star 3；描述命中 `sic`）。搜索描述是 “One-pass SIC/XE assembler in Python”。README 标题是 One-Pass SIC/XE Assembler，写的是教学用 SIC/XE 机器的一遍汇编器，不是碳化硅器件。描述里的 `SIC/XE` 按词边界撞上 `sic`。正文不收。`created_at` 为 `2026-12-07T20:16:06Z`。话题含 `sicxe`，`sicxe` 不等于 `sic`，命中来自描述而不是这个话题。
  - 名称词边界未命中：`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-22 stars:>2`。HTTP 200。`total_count=100`，返回 5，规则保留 0，未命中 3，另有 2 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（378）、`rileydeacon/s5-unlocker`（183）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（156）、`Mut9u/dcent-os`（111）、`gibletto/cvs2-naomi-dc`（103）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-21 移到 2026-11-22。昨日搜索总 star 是 Luminol 373、s5-unlocker 181、lumix 152、dcent-os 110、cvs2-naomi-dc 103。今日是 378、183、156、111、103。这是两次搜索的总 star，没有 24 小时新增字段。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（378）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。`rileydeacon/s5-unlocker`（183）是 Lumix DC-S5 / DC-S5D 的 WebUSB 解锁工具，描述里的 DC-S5 同样不等于 `dc-dc`。`gibletto/cvs2-naomi-dc`（103）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（156；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。`Mut9u/dcent-os`（111；搜索描述是替换矿机原厂固件并按本地遥测自动调芯片。名称里的 dc 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。刷写和调参步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-22 stars:>2`。HTTP 200。`total_count=93`，返回 5，规则保留 2，未命中 3。剩余配额 21。规则留下的 `melodics-ultimate` 经人工剔除后，正文保留 `Robbyant/lingbot-map-v2`（824）。`lingbot-map-v2` 昨日搜索是 793，本次是 824。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（824）、`vinodsite8596/melodics-ultimate`（387）、`Patchsite8/klevgrand-slammer`（190）、`Sixxxb/Afterfield`（63）、`tum-vision/OrthoSLAM`（53）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-21 移到 2026-11-22。昨日 `total_count` 是 95。昨日搜索总 star 是 melodics-ultimate 387、klevgrand-slammer 190、Afterfield 62、OrthoSLAM 52。今日是 387、190、63、53。这是两次搜索的总 star，没有 24 小时字段。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 387；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录，并写 Melodics 是 Melodics Limited 的商标、本页是独立参考页。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 387，本次仍是 387。两处都是搜索总 star，没有 24 小时字段。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 190；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 63；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 53；名称 `OrthoSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述是 “OrthoSLAM: Aerial Localization and Mapping without a Surface Model”，同样没有独立的 `slam` 词。描述里的 SLAM 是空格写法，不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-15 stars:>3`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-15 stars:>3`。HTTP 200。`total_count=1526`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=1`、`per_page=5`，本页是总结果里按总 star 排序后的第 1 到第 5 条。本查询正文：`ruvnet/RuView`（108278）、`raysan5/raylib`（36070）、`78/xiaozhi-esp32`（34901）、`lvgl/lvgl`（25438）、`arendst/Tasmota`（25102）。上次第 1 页写在 2026-12-18 的报告里，当时推送窗口是 `pushed:>=2026-12-11`，正文是 RuView 107661、raylib 36014、xiaozhi-esp32 34759、lvgl 25409、Tasmota 25087。同一批仓库，两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`RuView` 的设备端姿态模型仍写 PCK@20 为 3.0%，并写实时路径仍是 `confidence=0` 的占位；82.69% 与 83.59% 仍标明是 MM-Fi 上的另一份基准。`raylib` 的话题 `riscv` 不等于 `risc-v`。`lvgl` 的话题 `embedded-ui` 按词边界计入 `embedded`。README 这次写库本身是 MIT，LVGL Pro 的商业使用要另付许可。`xiaozhi-esp32` 的话题 `mcp` 不是 AI 关键词，README 里的模型名不跨到 AI。`Tasmota` 的 README 写了 Modbus，也写了 Matter；搜索话题没有 `modbus`，不另开节。另有 1 条一行来自自动控制常青：`makerspet/oomwoo`（13456，话题含 esp32）。它不在本查询前 5。2026-12-18 第 1 页给它的一行是 13428，那也是当时的搜索总 star。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-15 stars:>3`。HTTP 200。`total_count=10971`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 26。正文保留 `huggingface/transformers`（170099）、`langgenius/dify`（163476）、`Comfy-Org/ComfyUI`（152357）。按总 star，本页顺序是 agency-agents、transformers、dify、langflow、ComfyUI。`page=1` 是总结果里的第 1 到第 5 条。`transformers` 靠话题 `llm`、`pytorch` 与 `transformer`。`dify` 靠话题 `llm`。`ComfyUI` 靠话题 `pytorch` 与 `stable-diffusion`。上次第 1 页（2026-12-18，推送窗口 `pushed:>=2026-12-11`）的正文是 ponytail 215399、transformers 169973、dify 163246、ComfyUI 151771，未命中的 langflow 是 157358。transformers、dify、ComfyUI、langflow 两处都是总 star，没有 24 小时字段。`DietrichGebert/ponytail` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-14T17:44:57Z`，早于本次 `pushed:>=2026-12-15`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 217775，话题仍含 `llm` 与 `ai-agents`。2026-12-18 的搜索总 star 是 215399。两处来源不同，不把差值写成 24 小时新增，也不在 AI 常青留一行。
  - 未命中：`msitarzewski/agency-agents`（总 star 177174；名称 `agency-agents` 不等于 `ai-agents`，描述是 “A complete AI agency”，没有 `llm`）。它的总 star 排在本页第一。2026-12-10 第 1 页它是 173877。两处都是总 star，没有 24 小时字段。`langflow-ai/langflow`（总 star 157415；描述是 “AI-powered agents and workflows”，不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 dify 和 ComfyUI 之间。2026-12-18 第 1 页它是 157358。两处都是总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-15 stars:>3`。HTTP 200。`total_count=30`，返回 5，规则保留 0，未命中 5。剩余配额 24。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条，不是失败。返回的 5 条按总 star 是 `source-academy/sicp`（1026）、`SickGear/SickGear`（811）、`siconos/siconos`（189）、`hexlet-volunteers/hexlet-sicp`（113）、`DavidVentura/motion-sickness-app`（79）。星数各不相同，顺序由总 star 决定。名称词边界都没有命中 `sic`，本页没有以功率器件为最贴近领域的完整条目。上次第 1 页（2026-12-18，推送窗口 `pushed:>=2026-12-11`）返回的是 sickchill 2448、sicp 1026、SickGear 810、Sico 336、siconos 189，`total_count` 是 37。`total_count` 本次是 30。sicp、SickGear、siconos 两处都是总 star，没有 24 小时字段。`hexlet-sicp` 与 `motion-sickness-app` 新进入返回的 5 条。
  - 名称词边界未命中：`sicp`（1026；名称 `sicp` 里 sic 后面还有字母。搜索描述是 SICP 教材的 XML 源）、`SickGear`（811；名称 `Sick` 里 sic 后面还有字母。搜索描述是电视剧管理）、`siconos`（189；名称 `siconos` 里 sic 后面还有字母。搜索描述是非光滑动力系统仿真）、`hexlet-sicp`（113；名称里的 sicp 不等于 `sic`。搜索描述是 SICP 学习进度服务）、`motion-sickness-app`（79；名称 `sickness` 里 sic 后面还有字母。搜索描述是 “stop motion sickness”）。
  - 未进入本次返回的 5 条：`SickChill/sickchill` 的仓库 API `pushed_at` 是 `2026-12-21T16:59:50Z`，`stargazers_count` 是 2448，话题里没有 `sic`。它满足推送窗口和星数门槛，但本次搜索前 5 的最高总 star 是 sicp 的 1026，返回里没有它。2026-12-18 的搜索总 star 是 2448。搜索结果和仓库 API 不一致，正文不收，也不把 API 星数写进常青列表。`microsoft/Sico` 的仓库 API `pushed_at` 是 `2026-12-12T17:13:35Z`，早于本次 `pushed:>=2026-12-15`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 338，话题含 `llm`，但不在 AI 常青前 5，不跨节。2026-12-18 的搜索总 star 是 336。两处来源不同，不把差值写成 24 小时新增。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-15 stars:>3`。HTTP 200。`total_count=436`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 22。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条。规则留下的 `Finbuckle.MultiTenant` 经人工剔除后，本页没有可写入正文的仓库。按总 star，本查询本页顺序是 `dalathegreat/Battery-Emulator`（3092）、`huangserva/3DCellForge`（2718）、`tbnobody/OpenDTU`（2222）、`Finbuckle/Finbuckle.MultiTenant`（1638）、`dcm4che/dcm4che`（1470）。星数各不相同，顺序由总 star 决定。上次第 1 页（2026-12-18）剔除 Finbuckle 之后也没有完整条目，当时本页是 Battery-Emulator 3087、3DCellForge 2720、OpenDTU 2222、Finbuckle 1638、dcm4che 1470。同一批仓库，两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`Finbuckle/Finbuckle.MultiTenant`（总 star 1638）。搜索描述末尾是 “Finbuckle LLC”，不是谐振变换器。README 版本标记是 11.0.3，并写本发行支持 .NET 11。正文不收。`pushed_at` 为 `2026-12-21T22:53:55Z`。
  - 名称和搜索描述未命中电力电子：`Battery-Emulator`（3092；描述里的 “solar inverters” 是复数，词边界不等于 `inverter`。它是把电动车电池包转去配光伏逆变器做固定储能的软件，规则未计入）、`3DCellForge`（2718；描述里的 AI 是弱词，没有 `llm`，也没有电力电子词）、`OpenDTU`（2222；描述 “Inverters” 是复数，不等于 `inverter`。脚本匹配是嵌入式的 `topic:esp32` 与 `desc:esp32`，不在嵌入式常青前 5，不跨节）、`dcm4che`（1470；名称里的 dc 不等于 `dc-dc`，描述是 Java 的 DICOM 实现）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-15 stars:>3`。HTTP 200。`total_count=302`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。人工剔除播放器之后，正文保留 `AtsushiSakai/PythonRobotics`（31164）、`makerspet/oomwoo`（13456）、`betaflight/betaflight`（11933）、`MichaelGrupp/evo`（4389）。按总 star，本查询本页顺序是 PythonRobotics、oomwoo、betaflight、MPC-BE、evo。`page=1` 是总结果里的第 1 到第 5 条。上次第 1 页（2026-12-18）的正文是 PythonRobotics 31132、oomwoo 13428、betaflight 11920、evo 4388，人工剔除的 MPC-BE 是 4848。同一批仓库，两处都是总 star，没有 24 小时字段。`oomwoo` 同时命中嵌入式的 esp32，完整条目在这里。仓库 API 的 PythonRobotics `stargazers_count` 是 31164，与本次搜索一致，`pushed_at` 是 `2026-12-21T20:02:15Z`；API 的 `license.spdx_id` 是 NOASSERTION，README 的 License 一节写 MIT，正文以 README 为准。仓库 API 的 MPC-BE `stargazers_count` 是 4863，与本次搜索一致。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Aleksoid1978/MPC-BE`（总 star 4863；名称命中 `mpc`）。搜索描述写的是 Windows 上的通用音视频播放器。README 正文是 Media Player Classic - Black Edition，并写代码许可证是 GPL v3。这不是模型预测控制。正文不收。

# GitHub 领域日报 · 2026-12-21

生成时间：2026-12-21 07:36（北京时间）。数据拉取开始于 2026-12-21 07:32:15（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-21（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-14 及之后有推送、总 star > 3。轮换页 `page = (当年第 355 天 mod 4) + 1 = 4`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 16 到第 20 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 用一块大约 5 美元的 ESP32-S3，在没有调制解调器芯片和实体 SIM 卡的情况下，把板上的 Wi-Fi 射频做成软件无线电，去接 LTE。领域：嵌入式 Embedded。总 star 7552，没有 24 小时新增数据。它仍是本次嵌入式新项目前 5 里星数最高的仓库。
2. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替编程代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender。领域：AI。总 star 34039，没有 24 小时新增数据。它是本次新项目检索里星数最高的命中仓库。
3. [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) 在自己的电脑上把一句描述写成整首歌，边生成边出声，不必把歌曲生成只留在云端。领域：AI。总 star 6237，没有 24 小时新增数据。

今日热度页没有命中领域关键词的仓库。页面上 24 小时新增最高的是 [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)，stars today 1368；描述是编程代理导演的发布影片，没有 `llm`，也不等于 `ai-agents`。其次是 [google/GNM](https://github.com/google/GNM)，stars today 1241；描述是参数化人体模型和感知栈。窗口起点从 2026-11-20 移到 2026-11-21。昨日嵌入式新项目里的 [melihkoray/phosphor](https://github.com/melihkoray/phosphor) 的 `created_at` 是 `2026-11-20T00:25:22Z`，早于本次窗口起点，因此不在本次检索里，昨日搜索总 star 是 307，不猜它现在的总 star。昨日 AI 新项目里的 [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) 仍在窗口内，但不在本次返回的前 5，昨日搜索总 star 是 4262，不猜它现在的总 star。

## A. 今日热度

Trending 页面解析到 14 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 0 条。清单类排除 1 条。

嵌入式、AI、功率器件、电力电子电源、自动控制在这 14 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的 UDP 和 TCP。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 写任意 ESP32-S3 都应能用，框架是 ESP-IDF 6.1.1；默认固件是只收的扫描器，构建会检查它不含发射代码。接入网络那一侧，README 写最近一轮 24 次里 24 次都用 SoftSIM 签入、拿到运营商地址，并做了 DNS、UDP 和 TCP；射频一侧始终是接到运营商核心网的实验室小区，不是公共基站。同一页写 LTE 频率是许可频段，未经许可发射几乎到处都违法，发射默认关闭，支持的用法是屏蔽实验室里接到有权使用的测试小区。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：7552
- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次仍写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、105 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证写的是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：346
- [cyyself/freeEUICC-HW](https://github.com/cyyself/freeEUICC-HW)
  - 说明：把一块 ESP32-S3 或 ESP32-C6 做成测试用的 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上，让本机配置文件管理器按 eSIM 的流程下载、启用、停用和删除配置，启用后的配置仍按普通 UICC 工作。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 开头写这个项目以前叫 esp32-euicc。规范写的是 GSMA SGP.22 v2.2.2，卡上带的是公开的 SGP.26 测试证书；运营商的生产 SM-DP+ 不接受这张卡，所以装不上运营商发给普通 eSIM 手机的正式配置。要求写的是 ESP-IDF v6.1，并写 ESP32 只有 3.3 V。许可证是 MIT。话题为空，靠描述里的 `esp32` 计入。接线、烧录和身份配置不写入正文。`created_at` 为 `2026-11-29T17:10:29Z`。
  - 领域：嵌入式 Embedded
  - 总 star：265
- [TKasperczyk/jarvis-arc](https://github.com/TKasperczyk/jarvis-arc)
  - 说明：给一块 Waveshare ESP32-S3 圆屏徽章准备固件和配套研究笔记，用来做语音交互和桌面侧的参考实现，而不是一份装上就能用的成品。搜索描述是 “ESP32-S3 voice & USB Windows overtake firmware + OpenAI Skydive protocol research and WebRTC tooling”。README 写仓库里有徽章固件、Windows 辅助脚本、Hyprland/Sway 上的电脑操作接口，以及一份协议研究笔记和可运行的语音概念验证；并写个人家用语音后端和主机侧协调程序不在这个仓库里，应把它当作参考代码。同一页写只应在自己拥有或获准控制的机器上使用。许可证写原创代码和研究笔记是 MIT。话题为空，靠描述里的 `esp32` 计入。描述里的 MCP 不是本次 AI 关键词，不跨到 AI。烧录、接管和接入步骤不写入正文。`created_at` 为 `2026-12-16T17:27:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：251
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：9216。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token、通过率和内存数字都是 README 的说法，不是本次实测。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：34039
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；同一张表把 12.2K 上下文写成 134.8 tok/s，并写 11.3K 上下文是 121.7 tok/s。64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行的体积列没有写出字节数。04 到 06 行这次表格里写了体积，正文不展开这三行。许可证徽章是 MITNC-1.0。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：9216
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上。许可证徽章写 Apache 2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：7326
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B，24 层按前奏、循环块、尾声排成 32 层，中间 8 层默认对每个 token 走两遍；后面接一个 20 亿参数的 DiT 和卷积解码器。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。配图替代文字写 2026 年 12 月 3 日 Artificial Analysis 人声榜上，托管的 ACE Music v1 排第一、Elo 1158。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：6237
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：793。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：对着一路陆续进来的彩色图像，在线估计相机位姿和稠密几何，用来压长轨迹上的漂移，而不必先把整段视频收齐再离线重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 写本仓库给的是技术报告里的几何流式基座模型，不含 GCR，按因果在线流式训练。新闻写 2026-11-21 放出了流式推理代码。许可证徽章是 CC BY-NC 4.0。arXiv 编号 2611.36099。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。运行命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：793

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 4 页，本页是各查询按总 star 排序后的第 16 到第 20 条。推送窗口是 2026-12-14 及之后，和 2026-12-17 那次第 4 页用的 2026-12-10 不是同一批候选。

### 嵌入式 Embedded

- [francescopace/espectre](https://github.com/francescopace/espectre)
  - 说明：把一块 ESP32 变成只在本地判断有没有人走动的传感器，依据是人走动时 Wi-Fi 信道状态信息会变，不必再加摄像头、麦克风或雷达。搜索描述写的是 ESP32 上的 Wi-Fi 运动感知平台，带 C++ SDK、ESPHome、原生和 Matter 前端。README 写支持 ESP32-C6、ESP32-C5、ESP32-C3、ESP32-S3、ESP32-S2 和经典 ESP32，网络是 2.4 GHz 的 Wi-Fi 4。它写明一块板覆盖一个区域，检测的是无线电环境变化，不识别人、不数人数、也不证明房间是空的。Matter 一节写配对和占用更新在 Google Home、Apple Home 和 Home Assistant 上试过，Amazon Alexa 和 Samsung SmartThings 还没测。许可证写一方代码是 GPLv3，闭源固件可以另谈商业许可，但 ESPHome 前端仍只按 GPLv3。话题含 `embedded`，描述里有 `esp32`。话题 `esp-32` 中间有连字符，不等于 `esp32`，不另计。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：10021
- [platformio/platformio-core](https://github.com/platformio/platformio-core)
  - 说明：给嵌入式固件一套跨平台的构建、调试和库管理入口，让同一套工程不必为每一种单片机再手写一套工具链脚本。搜索描述是 “Your Gateway to Embedded Software Development Excellence”。README 写许可证是 Apache 2.0，并写遥测默认打开。话题含 `embedded`、`esp32`、`firmware`、`risc-v`；`zephyr-rtos` 按词边界计入 `zephyr`，也计入 `rtos`。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9714
- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader)
  - 说明：给几款墨水屏阅读器换上一套可改的开源固件，用来读 EPUB、做划线和词典查询，而不被原厂功能表卡住。搜索描述是 “Open-source e-reader firmware”。README 写目前跑在基于 ESP32-C3 的 Xteink X4 和 X3、基于 ESP32-S3 的 X4Pro、X4Classic、Seeed reTerminal Sticky、M5PaperMono 等板子，以及基于 ESP32-C61 的 OnePage Reader。阅读引擎写了 EPUB 2/3，界面语言写了 34 种。话题含 `esp32` 与 `firmware`。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：9333
- [meshtastic/firmware](https://github.com/meshtastic/firmware)
  - 说明：给不靠蜂窝网和互联网的远距离通信准备设备固件，让一群 LoRa 节点自己组网传文字、位置和遥测。搜索描述是 Meshtastic 的官方固件。README 写支持 ESP32、nRF52、RP2040/RP2350 和基于 Linux 的设备。话题含 `esp32` 与 `stm32`，仓库名含 `firmware`。烧录步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：8765

### AI

- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
  - 说明：把 Gemini 放进终端，当作一个开源的命令行代理来用；仓库现在把维护范围收在企业版代码助手上。搜索描述仍是 “An open-source AI agent that brings the power of Gemini directly into your terminal”。README 写免费的个人访问和 Google AI Pro / Ultra 已在 2026-06-18 转到 Antigravity CLI，并写本仓库面向持有 Gemini Code Assist Standard / Enterprise 或 Code Assist for GitHub 的组织。同一页还写它没有按 Gemini 4 系列调过，也不要用它给模型做基准测试。许可证写 Apache 2.0。话题含 `ai-agents`。话题里的 `mcp-client` 与 `mcp-server` 不是本次 AI 关键词。安装命令不写入正文。
  - 领域：AI
  - 总 star：110141
- [pytorch/pytorch](https://github.com/pytorch/pytorch)
  - 说明：给 Python 一套能在 GPU 上算张量、又能按计算磁带反传梯度的库，让研究和训练不必从自动求导写起。搜索描述是 “Tensors and Dynamic neural networks in Python with strong GPU acceleration”。README 把这两件事写成包的两项高层能力，许可证写成 BSD 风格。靠仓库名里的 `pytorch` 计入。话题里没有 `llm`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：106204
- [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)
  - 说明：在本机开一个模型网关，让多个编程工具共用同一套免费渠道、已有账号或自己的 API Key，而不必每个工具各配一遍。搜索描述写安装即可免费使用若干前沿模型，并写复用各家客户端登录态。README 标题是 Our Free Model，写匿名免费渠道无需注册或填写 API Key，并写模型是否可用、用量限制和登录要求取决于所选渠道及本机网络；已知边界又写「不限量」不等于没有速率限制，免费车道按 session 统计速率。许可证徽章是 MIT，状态徽章是 beta。话题含 `llm` 与 `ai-agents`。搜索描述里的 170+ 和「完全免费不限量」以 README 的渠道表和已知边界为准，不把搜索描述里的句子改写成实测。安装命令和账号接入步骤不写入正文。
  - 领域：AI
  - 总 star：100260
- [vllm-project/vllm](https://github.com/vllm-project/vllm)
  - 说明：把大模型推理做成可以持续接请求的服务，用分页去管注意力的键值缓存，免得每来一个请求就整段预留显存。搜索描述是 “A high-throughput and memory-efficient inference and serving engine for LLMs”。README 写 PagedAttention、连续批处理，并写支持 200 种以上的模型结构，贡献者超过 2000 人。论文链接是 arXiv 2309.06180。名称 `vllm` 里 `llm` 前面还有字母，描述里的 LLMs 后面还有 s，都不等于 `llm`；计入靠话题 `llm`、`pytorch` 与 `transformer`。安装命令不写入正文。
  - 领域：AI
  - 总 star：99206
- [OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)
  - 说明：让编程代理按一条制作流水线把一句普通话做成完整视频，从脚本、素材到配音和成片，而不是只吐回一段单独的镜头。搜索描述写的是从脚本、动画、配音、剪辑到成片。本次搜索描述没有写流水线条数。README 写 10 条以上制作流水线，流水线表有 11 行，许可证徽章是 AGPLv3。话题里的 `stable-diffusion` 按词边界计入 `diffusion`。安装步骤不写入正文。
  - 领域：AI
  - 总 star：90017
- [pypose/pypose](https://github.com/pypose/pypose) — 见下方「自动控制」完整条目。话题含 pytorch，此处不展开。领域：AI。总 star：1629。这条来自自动控制常青检索，不在 AI 本查询本页。

### 功率器件 Power Devices

- [Samarth030312/arduino-water-level-control-lab](https://github.com/Samarth030312/arduino-water-level-control-lab) — 见下方「自动控制」完整条目。话题含 mosfet，此处不展开。领域：功率器件 Power Devices。总 star：9。这条在功率器件常青本页。

### 电力电子电源 Power Supply

本页没有可写入正文的仓库。返回的 5 条里，名称和搜索描述都没有按词边界命中电力电子关键词。

### 自动控制 Control

- [google-deepmind/mujoco_mpc](https://github.com/google-deepmind/mujoco_mpc)
  - 说明：在 MuJoCo 里做实时预测控制，让人可以交互着编写并求解机器人任务，而不是只回放一段已经算好的轨迹。搜索描述是 “Real-time behaviour synthesis with MuJoCo, using Predictive Control”。README 写它由 Google DeepMind 开发，基于打靶的规划器里，要导数的方法包括 iLQG 和梯度下降，不要导数的方法包括 Predictive Sampling。论文预印本是 arXiv 2212.00541。许可证写 Apache 2.0。话题含 `mpc` 与 `motor-control`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1798
- [pypose/pypose](https://github.com/pypose/pypose)
  - 说明：在 PyTorch 上把深度感知和基于物理的优化接在一起，让机器人学习能用李群、卡尔曼滤波和调节器，而不必为每一种几何自己再包一层。搜索描述是 “A library for differentiable robotics on manifolds.”。README 写滤波器包括 EKF、UKF 和粒子滤波，并写了 LQR 和 IMU 预积分。话题含 `slam` 与 `kalman-filter`，所以完整条目放在自动控制；话题含 `pytorch`，AI 一节一行带过。话题里单独的 `control` 不等于 `control-systems`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：1629
- [Samarth030312/arduino-water-level-control-lab](https://github.com/Samarth030312/arduino-water-level-control-lab)
  - 说明：用 Arduino 给一只水箱做开关控制和比例积分控制，让水泵按液位开关，并在溢流、干转和传感器失效时停下来。搜索描述写的是超声波液位、固态继电器或 MOSFET 驱动的直流泵，以及 MATLAB 和 Simulink。README 写实验台是 Arduino Uno、HC-SR04，市电泵走固态继电器，直流泵走 MOSFET 做 PWM；并写 2026-10-26 在真台上测过四次开关控制，当时罐子还没有排水口。这些是 README 的说法，不是本次实测。许可证徽章是 MIT。话题含 `control-systems` 与 `pid`，所以完整条目放在自动控制；话题和描述都含 `mosfet`，功率器件一节一行带过。它来自功率器件常青检索，不在自动控制本查询本页。话题里的 `arduino` 不是本次嵌入式关键词，不跨到嵌入式。装配和接线步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：9

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式新项目一行）、lingbot-map-v2（自动控制完整，AI 新项目一行）、pypose（自动控制完整，AI 常青一行）、arduino-water-level-control-lab（自动控制完整，功率器件常青一行）。同一领域不再写第二行。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200：`jonathanmuller/NoModem`、`noahrojas/corel-particleshop`、`boraiks/circuitplan.com`、`cyyself/freeEUICC-HW`、`TKasperczyk/jarvis-arc`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`ACE-Music/ACE-Music-V1-Flash`、`sai2fast/zword`、`Manas-H13/SIC-Ecommerce-MVK`、`Robbyant/lingbot-map-v2`、`vinodsite8596/melodics-ultimate`、`francescopace/espectre`、`platformio/platformio-core`、`crosspoint-reader/crosspoint-reader`、`meshtastic/firmware`、`nhivp/Awesome-Embedded`、`google-gemini/gemini-cli`、`pytorch/pytorch`、`Ebony-Vinyl/dsh-our-free-model`、`vllm-project/vllm`、`OpenMontageInc/OpenMontage`、`Samarth030312/arduino-water-level-control-lab`、`google-deepmind/mujoco_mpc`、`pypose/pypose`、`Vincentqyw/cv-arxiv-daily`。`NoModem` 的烧录、扫频和接入步骤未写入正文。`freeEUICC-HW` 的接线、烧录和身份配置未写入正文。`jarvis-arc` 的烧录、接管和接入步骤未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`circuitplan`、`sculta`、`opengame`、`ACE-Music`、`lingbot-map-v2`、`espectre`、`platformio-core`、`crosspoint-reader`、`meshtastic/firmware`、`gemini-cli`、`pytorch`、`dsh-our-free-model`、`vllm`、`OpenMontage`、`mujoco_mpc`、`pypose`、水位实验的烧录、安装、装配、配网或运行步骤未写入正文。`glacierbasil1835/fake-sick-script-portable`、`SicuWave/SicuSDK`、`SicTerm/sicterm`、`sichmesh/sich-firmware`、`LumiMod/Luminol`、`rileydeacon/s5-unlocker`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`Mut9u/dcent-os`、`gibletto/cvs2-naomi-dc`、`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`、`feddelegrand7/sicher`、`ChrisBeeti/Sichere-Netzwerke-Lab`、`ufoptg/MuSicX`、`hashicorp/consul-replicate`、`dcm4che/dcm4chee-arc-light`、`3dcitydb/3dcitydb`、`dcnetio/web-dc-api`、`DCS-Skunkworks/dcs-bios`、`Patchsite8/klevgrand-slammer`、`Sixxxb/Afterfield`、`tum-vision/OrthoSLAM`、`nvidia-isaac/cuVSLAM`、`Awesome-Image-Registration-Organization/awesome-image-registration` 未读取 README，按搜索描述和名称词边界判断。`dcent-os` 的刷写和调参未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 14 条，规则命中 0 条，清单类排除 1 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 14 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 14 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`google/GNM` 4164→4165，`HiveForensics-AI/knolo-core` 784→785，`SnailSploit/Claude-Red` 12936→12935，`fastrepl/anarlog` 11740→11741，`immich-app/immich` 122937→122939，`openhackai/OpenHack` 2898→2901，`debpalash/VoiceStudio` 131433→131434。其余 7 条两次总 star 也一致。正文用第一次解析的数字。今日页面本身有 14 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。
- 清单排除：`sickn33/agentic-awesome-skills`（总 star 52741，stars today 613；名称命中 awesome，是技能合集。“AI agent skills” 也不等于 `ai-agents`）。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`Leonxlnx/cinetic`（6804，1368；编程代理导演的发布影片，没有 `llm`，也不等于 `ai-agents`）、`google/GNM`（4164，1241；参数化人体模型和感知栈）、`immich-app/immich`（122937，684；自托管照片和视频管理）、`debpalash/VoiceStudio`（131433，656；本机语音工作室，描述里没有 `llm`）、`fastrepl/anarlog`（11740，532；本机会议笔记，描述里的 AI 是弱词）、`openhackai/OpenHack`（2898，512；开源渗透测试框架，没有领域关键词。手法不写入正文）、`google-research/harness2`（30873，357；描述为空）、`HiveForensics-AI/knolo-core`（784，326；“AI agents” 是空格写法，不等于 `ai-agents`。描述里的 MCP 不是本次关键词）、`antirez/ds4`（25041，202；DeepSeek 4 的本机推理引擎。名称 `ds4` 没有 `llm`，描述也没有 `llm`）、`SnailSploit/Claude-Red`（12936，191；给 Claude 技能系统用的技能库，没有 `llm`，也不等于 `ai-agents`。手法不写入正文）、`1jehuang/jcode`（23040，180；Rust 写的编程代理外壳，“coding agent” 不等于 `ai-agents`）、`ag-ui-protocol/ag-ui`（23322，91；代理和前端之间的交互协议，没有 `llm`，也不等于 `ai-agents`）、`ZigZagBoi1/V14.00-v14.23-Research`（924，42；主机内核研究页，没有领域关键词。手法不写入正文）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-21 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-21 stars:>2`。HTTP 200。`total_count=487`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `corel-particleshop` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（7552）、`boraiks/circuitplan.com`（346）、`cyyself/freeEUICC-HW`（265）、`TKasperczyk/jarvis-arc`（251）。窗口起点从 2026-11-20 移到 2026-11-21。昨日这几条里，NoModem、circuitplan、freeEUICC-HW 的 `created_at` 都不早于 2026-11-21，仍在结果里。昨日搜索总 star 是 NoModem 5323、circuitplan 338、freeEUICC-HW 263。今日是 7552、346、265。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`melihkoray/phosphor` 的 `created_at` 为 `2026-11-20T00:25:22Z`，早于本次窗口起点，昨日搜索总 star 是 307，不猜它现在的总 star。`jarvis-arc` 新进入返回的 5 条。另有 1 条一行：`alesha-pro/llm.asm`（9216，话题含 bare-metal，来自 AI 检索）。它不在本查询前 5。
  - 人工剔除：`noahrojas/corel-particleshop`（总 star 393；话题含 `esp32`）。搜索描述是 Windows 上给照片编辑器用的粒子笔刷插件。README 标题是 Corel Particleshop，写的是 PaintShop Pro 和 Photoshop 一类宿主里的笔刷，页首类型徽章是 Reference。全文没有 ESP32。话题里同时堆了 `arkit`、`gps-data`、`skyhook`，和正文对不上。话题里的 `esp32` 是话题堆砌。正文不收。`created_at` 为 `2026-12-15T23:08:59Z`。昨日搜索总 star 是 390，本次是 393。两处都是搜索总 star，没有 24 小时字段。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-21 stars:>2`。HTTP 200。`total_count=3064`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（34039）、`alesha-pro/llm.asm`（9216）、`nexu-io/opengame`（7326）、`ACE-Music/ACE-Music-V1-Flash`（6237）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 sculta 33149、llm.asm 9018、opengame 7269、ACE-Music 5415。今日是 34039、9216、7326、6237。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`clipy-recorder/clipy` 昨日在前 5，搜索总 star 是 4262；它的 `created_at` 是 `2026-11-22T16:08:49Z`，仍在窗口内，本次不在返回的 5 条里，不猜它现在的总 star。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6；同一张表另写 12.2K 上下文 134.8 tok/s。00 行的体积列这次没有写出字节数。04 到 06 行表格里写了体积，正文不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（793，话题含 computer-vision）。它不在本查询前 5。
  - 未命中：`sai2fast/zword`（总 star 4516；搜索描述是 “The reverse engineering engine built for AI agents”。“AI agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`。README 写的是给代理用的反编译引擎，徽章写 MCP server。裸 mcp 不是本次关键词。正文不收）。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-21 stars:>2`。HTTP 200。`total_count=8`，返回 5，规则保留 1，未命中 3，另有 1 条只命中嵌入式。剩余配额 25。`total_count=8`，接口只给了前 5 条，第 6 到第 8 条未猜测。昨日 `total_count` 也是 8。规则留下的 `SIC-Ecommerce-MVK` 经人工剔除后，正文无新项目。按总 star，19 星的 `glacierbasil1835/fake-sick-script-portable` 最高，其次是 6 星的 `SicuWave/SicuSDK`。其余三条都是 4 星：`SicTerm/sicterm`、`sichmesh/sich-firmware`、`Manas-H13/SIC-Ecommerce-MVK`。脚本把命中和未命中拆开保存，三条 4 星的接口先后没有完整保留，未补查。昨日搜索里 fake-sick、SicuSDK、sicterm、sich-firmware、SIC-Ecommerce-MVK 也是 19、6、4、4、4。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 名称词边界未命中：`fake-sick-script-portable`（19；名称 `fake-sick` 不等于 `sic`，搜索描述是便携游戏脚本，与碳化硅无关）、`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
  - 只命中嵌入式、不在嵌入式新项目前 5，不跨节：`sichmesh/sich-firmware`（4；搜索描述是 SICH-S3 与 Heltec V4 的 LoRa mesh 固件，ESP32-S3。名称 `sich` 不等于 `sic`。脚本匹配是 `name:firmware` 与 `desc:esp32`）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-21 stars:>2`。HTTP 200。`total_count=100`，返回 5，规则保留 0，未命中 3，另有 2 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（373）、`rileydeacon/s5-unlocker`（181）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（152）、`Mut9u/dcent-os`（110）、`gibletto/cvs2-naomi-dc`（103）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-20 移到 2026-11-21。昨日搜索总 star 是 Luminol 365、s5-unlocker 180、lumix 145、dcent-os 110、cvs2-naomi-dc 103。今日是 373、181、152、110、103。这是两次搜索的总 star，没有 24 小时新增字段。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（373）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。`rileydeacon/s5-unlocker`（181）是 Lumix DC-S5 / DC-S5D 的 WebUSB 解锁工具，描述里的 DC-S5 同样不等于 `dc-dc`。`gibletto/cvs2-naomi-dc`（103）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Lucas-Qh-Lai/lumix-s5-all-in-one`（152；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。`Mut9u/dcent-os`（110；搜索描述是替换矿机原厂固件并按本地遥测自动调芯片。名称里的 dc 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。刷写和调参步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-21 stars:>2`。HTTP 200。`total_count=95`，返回 5，规则保留 2，未命中 3。剩余配额 21。规则留下的 `melodics-ultimate` 经人工剔除后，正文保留 `Robbyant/lingbot-map-v2`（793）。`lingbot-map-v2` 昨日搜索是 785，本次是 793。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（793）、`vinodsite8596/melodics-ultimate`（387）、`Patchsite8/klevgrand-slammer`（190）、`Sixxxb/Afterfield`（62）、`tum-vision/OrthoSLAM`（52）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-20 移到 2026-11-21。昨日 `total_count` 也是 95。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 387；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录，并写本页是独立参考页。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 380，本次是 387。两处都是搜索总 star，没有 24 小时字段。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 190；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 62；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。`tum-vision/OrthoSLAM`（总 star 52；名称 `OrthoSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述是 “OrthoSLAM: Aerial Localization and Mapping without a Surface Model”，同样没有独立的 `slam` 词。描述里的 SLAM 是空格写法，不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-14 stars:>3`，`sort=stars`，`per_page=5`，`page=4`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-14 stars:>3`。HTTP 200。`total_count=1512`，返回 5，规则保留 4，清单类排除 1，未命中 0。剩余配额 28。`page=4`、`per_page=5`，本页是总结果里按总 star 排序后的第 16 到第 20 条。本查询正文：`francescopace/espectre`（10021）、`platformio/platformio-core`（9714）、`crosspoint-reader/crosspoint-reader`（9333）、`meshtastic/firmware`（8765）。按总 star，本页顺序是 espectre、platformio-core、Awesome-Embedded、crosspoint-reader、meshtastic/firmware。上次第 4 页写在 2026-12-17 的报告里，当时推送窗口是 `pushed:>=2026-12-10`，正文是 espectre 9999、platformio-core 9699、crosspoint-reader 9277、meshtastic/firmware 8747、BruceDevices/firmware 7688。`BruceDevices/firmware` 这次不在本页，不猜它现在的总 star。`Awesome-Embedded` 新进入本页，脚本已按清单排除。同一批里仍在本页的 espectre、platformio-core、crosspoint-reader、meshtastic 两处都是总 star，没有 24 小时字段，不把差值写成今日新增。`platformio` 的话题 `zephyr-rtos` 按词边界计入 zephyr。
  - 清单类排除：`nhivp/Awesome-Embedded`（总 star 9445；名称命中 awesome。搜索描述是 “A curated list of awesome embedded programming.” README 写这是一份嵌入式资源清单。脚本已标成清单类，正文不收）。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-14 stars:>3`。HTTP 200。`total_count=10989`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 26。正文保留 `google-gemini/gemini-cli`（110141）、`pytorch/pytorch`（106204）、`Ebony-Vinyl/dsh-our-free-model`（100260）、`vllm-project/vllm`（99206）、`OpenMontageInc/OpenMontage`（90017）。`page=4` 是总结果里的第 16 到第 20 条。`gemini-cli` 靠话题 `ai-agents`。`pytorch` 靠仓库名。`dsh-our-free-model` 靠话题 `llm` 与 `ai-agents`。`vllm` 的名称不等于 `llm`，描述里的 LLMs 也不等于 `llm`，靠话题 `llm`、`pytorch` 与 `transformer`。`OpenMontage` 靠话题 `stable-diffusion`。上次第 4 页（2026-12-17）的正文是 pytorch 106051、vllm 98963、crawl4ai 89081、OpenMontage 89028。`unclecode/crawl4ai` 这次不在本页，不猜它现在的总 star。`gemini-cli` 与 `dsh-our-free-model` 新进入本页。2026-12-20 第 3 页的 gemini-cli 搜索总 star 是 110099，本次第 4 页是 110141。pytorch、vllm、OpenMontage 两处都是总 star，没有 24 小时字段。`OpenMontage` 本次搜索描述没有写流水线条数；README 写 10 条以上，表格 11 行。另有 1 条一行来自自动控制常青：`pypose/pypose`（1629，话题含 pytorch）。它不在本查询本页。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-14 stars:>3`。HTTP 200。`total_count=32`，返回 5，规则保留 1，排除清单 1，未命中 3。剩余配额 24。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条，不是失败。本页完整条目不在功率器件：`arduino-water-level-control-lab`（9）在自动控制一节完整展开，这里一行带过。按总 star，本页顺序是技能镜像与 `sicher`（都是 12）、`Sichere-Netzwerke-Lab`（11）、水位实验与 `MuSicX`（都是 9）。脚本把命中和未命中拆开保存，两条 12 星和两条 9 星的接口先后没有完整保留，未补查。上次第 4 页（2026-12-17）返回的是技能镜像 11、sicher 12、SickGear 等，`total_count` 当时是 37。`total_count` 本次是 32。剔除和未命中之后，本页没有以功率器件为最贴近领域的完整条目。
  - 清单类排除：`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（12；仓库名含 awesome。搜索描述为空。脚本已标成清单类。本次没有读取 README）。
  - 名称词边界未命中：`feddelegrand7/sicher`（12；名称 `sicher` 里 sic 后面还有字母。搜索描述是 R 的运行时类型检查）、`ChrisBeeti/Sichere-Netzwerke-Lab`（11；名称 `Sichere` 里 sic 后面还有字母。搜索描述为空）、`ufoptg/MuSicX`（9；名称 `MuSicX` 里 sic 前后都有字母。搜索描述是 YouTube Music 客户端）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-14 stars:>3`。HTTP 200。`total_count=454`，返回 5，规则保留 0，未命中 5。剩余配额 22。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条。正文无完整条目。按总 star，本查询本页顺序是 `hashicorp/consul-replicate`（526）、`dcm4che/dcm4chee-arc-light`（509）、`3dcitydb/3dcitydb`（495）、`dcnetio/web-dc-api`（469）、`DCS-Skunkworks/dcs-bios`（446）。星数各不相同，顺序由总 star 决定。上次第 4 页（2026-12-17）的完整条目是 batmon-ha 541，当时本页另外是 consul-replicate 525、web-dc-api 510、dcm4chee-arc-light 509、3dcitydb 492。`fl4p/batmon-ha` 这次不在本页，不猜它现在的总 star。`dcs-bios` 新进入本页。consul-replicate、dcm4chee、3dcitydb、web-dc-api 两处都是总 star，没有 24 小时字段。
  - 名称和搜索描述未命中电力电子：`consul-replicate`（526；名称里没有 `dc-dc`，描述是 Consul 的跨数据中心键值复制）、`dcm4chee-arc-light`（509；名称里的 dc 不等于 `dc-dc`，描述是 DICOM 归档）、`3dcitydb`（495；名称里的 dc 不等于 `dc-dc`，描述是 CityGML 数据库）、`web-dc-api`（469；名称里的 dc 不等于 `dc-dc`，描述是去中心化 Web 开发 SDK）、`dcs-bios`（446；名称里的 dc 不等于 `dc-dc`，描述是 DCS 的数据导出工具）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-14 stars:>3`。HTTP 200。`total_count=303`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。规则留下的 `cv-arxiv-daily` 经人工剔除后，正文保留 `google-deepmind/mujoco_mpc`（1798）、`pypose/pypose`（1629）。另有 1 条完整条目来自功率器件常青第 4 页：`Samarth030312/arduino-water-level-control-lab`（9，话题含 control-systems 与 pid）。它不在本查询本页。按总 star，本查询本页顺序是 cuVSLAM、mujoco_mpc、pypose、awesome-image-registration、cv-arxiv-daily。`page=4` 是总结果里的第 16 到第 20 条。上次第 4 页（2026-12-17）的正文是 MRPT 2184、turtlebot3 2116、教材 1986。`MRPT/mrpt`、`ROBOTIS-GIT/turtlebot3` 与那本教材这次不在本页，不猜它们现在的总 star。`mujoco_mpc` 与 `pypose` 重新进入本页。2026-12-13 第 4 页给 mujoco_mpc 的搜索总 star 是 1794；2026-12-09 第 4 页给 pypose 的搜索总 star 是 1628。那两处和今天的 1798、1629 都是总 star，没有 24 小时字段。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Vincentqyw/cv-arxiv-daily`（总 star 1525；话题含 `slam`。搜索描述是用 GitHub Actions 每天自动更新计算机视觉论文。README 是按年份和关键词排列的论文归档，更新标记写 2026.12.16。这是每日论文清单，不是定位建图项目。正文不收）。
  - 清单类排除：`Awesome-Image-Registration-Organization/awesome-image-registration`（总 star 1561；仓库名含 awesome，话题含 `slam`。搜索描述写的是图像配准相关的书、论文、视频和工具箱。脚本已标成清单类，正文不收。本次没有读取 README）。
  - 未命中：`nvidia-isaac/cuVSLAM`（总 star 1952；名称 `cuVSLAM` 里 slam 前面还有字母，不等于 `slam`。搜索描述是 “CUDA-accelerated visual odometry and SLAM library ...”。“SLAM” 是空格写法，不在强特征描述词里）。它的总 star 排在本页第一。2026-12-17 第 4 页它是 1949。两处都是总 star，没有 24 小时字段。

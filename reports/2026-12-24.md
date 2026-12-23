# GitHub 领域日报 · 2026-12-24

生成时间：2026-12-24 07:38（北京时间）。数据拉取开始于 2026-12-24 07:33:18（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-24（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-17 及之后有推送、总 star > 3。轮换页 `page = (当年第 358 天 mod 4) + 1 = 3`。按总 star 排序，不是今日新增。本节是各查询按总 star 排序后的第 11 到第 15 条。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [earendil-works/pi](https://github.com/earendil-works/pi) 是一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行。领域：AI。总 star 128952，24 小时新增 star 534。它是今日热度里星数新增最高的领域命中。
2. [alibaba/open-code-review](https://github.com/alibaba/open-code-review) 读 Git 差异，把改动交给可配置的大模型代理，生成能对到具体行的评审意见。领域：AI。总 star 60339，24 小时新增 star 419。
3. [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE。领域：嵌入式 Embedded。总 star 11025，没有 24 小时新增数据。它同时出现在嵌入式新项目和嵌入式常青第 3 页。README 写发射只在实验室测试小区里做，默认扫描器不含发射代码。

今日热度页解析到 23 条，领域命中 2 条。页面上 24 小时新增最高的是 [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA)，stars today 2976；描述是桌面、浏览器和终端上的计算机使用代理，没有 `llm`，也不等于 `ai-agents`。其次是 [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)，stars today 1255；描述里的 AI 是弱词。新项目窗口起点从 2026-11-23 移到 2026-11-24，常青推送窗口从 2026-12-16 移到 2026-12-17，常青页从第 2 页换到第 3 页。昨日电力电子新项目里的 [rileydeacon/s5-unlocker](https://github.com/rileydeacon/s5-unlocker) 的 `created_at` 是 `2026-11-23T23:58:52Z`，早于本次窗口起点，不在新项目检索里。昨日搜索总 star 是 185。仓库 API 的 `stargazers_count` 是 186，两处来源不同，不把差值写成今日新增。[jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) 昨日搜索总 star 是 10571，今日是 11025。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成今日新增。

## A. 今日热度

Trending 页面解析到 23 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 2 条。清单类排除 0 条。`solidjs/solid` 这一条页面没有写出 stars today，解析结果是空，不补猜。

### AI

- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：一个可改的编程代理外壳，自带统一的大模型接口、代理循环、终端界面和命令行，让工作流去适应这个外壳，而不是反过来。搜索描述是 “AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI”。README 写它默认不带子代理和计划模式，需要 Node.js 22.19 或更新。页面没有 topics，靠描述里的 LLM 计入。安装命令不写入正文。
  - 领域：AI
  - 总 star：128952
  - 24 小时新增 star：534
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
  - 说明：读 Git 差异，把改动交给可配置的大模型代理，生成能对到具体行的评审意见，用来在合入前找出缺陷，而不只看表面 diff。搜索描述写的是确定性流水线加大模型代理、精确到行的评论。README 写它来自阿里巴巴内部的代码评审助手，`ocr scan` 还可以审没有有意义差异的整份文件。许可证写 Apache-2.0。页面没有 topics，靠描述里的 LLM 计入。安装和扫描命令不写入正文。
  - 领域：AI
  - 总 star：60339
  - 24 小时新增 star：419

嵌入式、功率器件、电力电子电源、自动控制在这 23 条里都没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE，并以软件 SIM 配置文件接入移动网络，拿到 IP 之后走普通的 UDP 和 TCP。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.”，并写了只收不发的小区扫描。README 写任意 ESP32-S3 都应能用，框架是 ESP-IDF 6.1.1；默认固件是只收的扫描器，构建会检查它不含发射代码。接入网络那一侧，README 写最近一轮 24 次里 24 次都用 SoftSIM 签入、拿到运营商地址，并做了 DNS、UDP 和 TCP；射频一侧始终是接到运营商核心网的实验室小区，不是公共基站。同一页写 LTE 频率是许可频段，未经许可发射几乎到处都违法，发射默认关闭，支持的用法是屏蔽实验室里接到有权使用的测试小区。这些是 README 的说法，不是本次实测。许可证徽章是 AGPL-3.0。话题为空，靠描述里的 `esp32` 计入。烧录、扫频和接入步骤不写入正文。完整条目也出现在下方嵌入式常青；两处总 star 都是 11025，常青节不写 24 小时新增。`created_at` 为 `2026-12-17T08:51:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：11025
- [whstudio123/ChipCell](https://github.com/whstudio123/ChipCell)
  - 说明：把「一部手机打开一个网页」所需的 LTE 基站收到一块 ESP32-S31 上：同一块芯片发 LTE、给测试 SIM 做鉴权，并提供那个网页，演示不需要外接软件无线电和单独的核心网。搜索描述是 “A single-chip LTE base station on ESP32-S31.”，并写在屏蔽实验室里用 iPhone 16 和 vivo S17t 测过。README 的警告写：烧录、上电或复位即使没有测试用户也可能开始发射；一部已经响应的手机可以让板子一直发射；测试是在射频屏蔽环境里做的，要遵守当地频谱规定、取得所需授权，并避免干扰其他用户。同一页写默认演示只提供这一页本地网页，语音、短信、普通寻呼和多用户调度都不支持；并写两部手机在各自关掉 Wi-Fi 的屏蔽测试里都通过 LTE 登记、打开了板子上的页面。屏蔽测试表写 iPhone 16 在开播后 7.6 秒登记，板子在 14.0 秒收到首页请求，其中包含人工操作时间。这些是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题为空，靠描述里的 `esp32` 计入。README 把 NoModem 列为手机一侧的相关项目。频率、烧录、鉴权和接入步骤不写入正文。`created_at` 为 `2026-12-21T10:00:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1065
- [boraiks/circuitplan.com](https://github.com/boraiks/circuitplan.com)
  - 说明：把一张原理图照片、或已有的电路文件，变成可以在面包板上一步步搭出来的布局，并在通电前指出接反、缺电阻这类会烧零件的错误。搜索描述是 “Snap your schematic. Build it on a breadboard, step by step.” README 写电路文件在浏览器里读、不用 AI；照片交给 AI 读，每个零件都要对照照片确认之后才进入下一步。零件表写 466 种。微控制器写了 Arduino Uno、Arduino Nano、Raspberry Pi Pico 和两块 ESP32。通电前检查写的是发光二极管或电解电容接反、发光二极管没有电阻、芯片没有供电。关于照片读取得准不准，README 这次仍写 2026 年 12 月在读者没见过的 33 张图上量过，手绘和计算机绘图都大约 97%。展开表里，零件认对的 F1 是手绘 95.5%、计算机绘图 97.0%；连线认对的 F1 是手绘 98.1%、计算机绘图 96.6%。文中写这个大约 97% 是两列 F1 的平均，对照的是第一次读取之前手写的答案。这些是 README 的数字，不是本次实测。Hacker News 徽章的替代文字写 2026 年 12 月 11 日上了首页、108 分，另有一枚 FabScene 徽章写 2026 年 12 月 6 日。许可证写的是 AGPL-3.0-only。话题含 `esp32`。话题里的 `mcp` 不是本次 AI 关键词，不跨到 AI。话题里的 `ltspice` 不等于 `spice`，不跨到功率器件。接线步骤不写入正文。`created_at` 为 `2026-12-02T18:56:07Z`。
  - 领域：嵌入式 Embedded
  - 总 star：397
- [TKasperczyk/jarvis-arc](https://github.com/TKasperczyk/jarvis-arc)
  - 说明：给一块 Waveshare ESP32-S3 圆屏徽章准备固件和配套研究笔记，用来做语音交互和桌面侧的参考实现，而不是一份装上就能用的成品。搜索描述是 “ESP32-S3 voice & USB Windows overtake firmware + OpenAI Skydive protocol research and WebRTC tooling”。README 写仓库里有徽章固件、Windows 辅助脚本、Hyprland/Sway 上的电脑操作接口，以及一份协议研究笔记和可运行的语音概念验证；并写个人家用语音后端和主机侧协调程序不在这个仓库里，应把它当作参考代码。同一页写只应在自己拥有或获准控制的机器上使用。许可证写原创代码和研究笔记是 MIT。话题为空，靠描述里的 `esp32` 计入。描述里的 MCP 不是本次 AI 关键词，不跨到 AI。烧录、接管和接入步骤不写入正文。`created_at` 为 `2026-12-16T17:27:52Z`。
  - 领域：嵌入式 Embedded
  - 总 star：303
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：9442。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述为 “A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token、通过率和内存数字都是 README 的说法，不是本次实测。许可证写 GPL-3.0-or-later。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：36824
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；同一张表把 12.2K 上下文写成 134.8 tok/s，并写 11.3K 上下文是 121.7 tok/s。64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s。这些是 README 的说法，不是本次实测。同一页的表格里，较小的 CPU 部分仍是：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。00 行和 04 到 06 行的体积列这次不展开。许可证徽章是 MITNC-1.0。话题含 `llm` 与 `transformer`，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：9442
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。平台那一句的括号里点了 TapTap、CrazyGames、微信、抖音、QQ、小红书、Telegram 和 itch.io。要求 Node.js 22.18 及以上。许可证徽章写 Apache 2.0。话题含 `ai-agents`。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：7540
- [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - 说明：在本机把一段描述和可选歌词生成整首歌，生成过程中就能听到声音，用来做本地的歌曲草稿，而不是只调用云端的音乐接口。搜索描述写的是循环的 20 亿参数语言模型、一个 DiT 和一个音频解码器，跑在 MLX、PyTorch/vLLM 和 C++ 上。README 写语言模型是改成循环结构的 Qwen3.5 2B，24 层按前奏、循环块、尾声排成 32 层，中间 8 层默认对每个 token 走两遍；后面接一个 20 亿参数的 DiT 和卷积解码器。能力一节写最长约 10 分钟、48 kHz 立体声、30 种语言或纯器乐。速度一节写 RTX 5090 上 4.4 秒出第一段声音、M5 Max 上 10.7 秒，一首 3 分 40 秒的歌 55 秒写完。评测写 WildSongBench 上开放权重模型里 SongBench 6.582、提示遵循 Q3O 4.791、综合指数 83.28；对照写 YuE2 的 SongBench 是 6.494，Mureka 9 的综合指数是 83.94 但要 16 秒才开始。配图替代文字写 2026 年 12 月 3 日 Artificial Analysis 人声榜上，托管的 ACE Music v1 排第一、Elo 1158。这些都是 README 的数字，不是本次实测。源代码写 Apache-2.0，权重另有社区许可。话题含 `looped-transformer`，按词边界计入 `transformer`。描述里的 PyTorch 与 vLLM 不在强特征词里，话题也没有 `llm` 或 `pytorch`，不另计。安装命令不写入正文。`created_at` 为 `2026-12-11T04:21:45Z`。
  - 领域：AI
  - 总 star：6941
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：834。这条来自自动控制新项目检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：从连续进来的彩色图像里在线估计相机位姿和稠密几何，用来边走边建三维，并压低长轨迹上的漂移。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 写本仓库提供技术报告里的几何流式基座模型，不含 GCR，按因果在线流式训练。对照表写序列平均、按 Sim(3) 对齐的绝对轨迹误差：KITTI 上 V1 流式 24.07 米、2.0 在线流式 17.56 米；VBR 是 31.12 对 17.01；Oxford Spires 是 8.25 对 6.17。表注写这些数来自技术报告表 2，覆盖全部 11 条 KITTI、7 条 VBR 和 10 条 Oxford Spires 全时长轨迹。这些是 README 的数字，不是本次实测。许可证徽章是 CC BY-NC 4.0。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。推理命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：834

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

轮换页是第 3 页，本页是各查询按总 star 排序后的第 11 到第 15 条。推送窗口是 2026-12-17 及之后，和 2026-12-20 那次第 3 页用的 2026-12-13 不是同一批候选。

### 嵌入式 Embedded

- [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder)
  - 说明：ESP32 上的一套 Wi-Fi / 蓝牙工具。搜索描述写的就是这个用途。手法不写入正文。话题含 `esp32`、`esp32-c5`、`esp32-s2` 与 `firmware`。烧录步骤不写入正文。本次没有读取它的 README。
  - 领域：嵌入式 Embedded
  - 总 star：13517
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13465。这条在嵌入式常青本页，不在自动控制本页。
- [esphome/esphome](https://github.com/esphome/esphome)
  - 说明：用一份配置文件描述 ESP32、ESP8266、BK72xx 和 RP2040 上的传感器与开关，再由 Home Assistant 远程控制，而不必为每块板另写一套固件。搜索描述写的就是这个配置系统。README 页首是项目标识和文档链接，并标了 Open Home Foundation。话题含 `esp32`。配置示例不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：12347
- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)
  - 说明：给开源语音硬件 xiaozhi-esp32 配一个后端，让设备按同一套通信协议对话，并接上声纹和知识库。搜索描述写的是帮助搭建 ESP32 设备控制服务器。README 写实现用 Python、Java 和 Vue，并写支持 MQTT+UDP 和 Websocket。许可证徽章是 MIT。话题含 `esp32`。话题里的 `mcp-server` 不是本次 AI 关键词。搜索描述和话题没有 `llm`，不跨到 AI。部署步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：11672
- [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem)
  - 说明：让一块普通 ESP32-S3 在没有调制解调器芯片、也没有实体 SIM 卡的情况下，用板上的 Wi-Fi 射频收发 LTE。搜索描述是 “LTE on a $5 ESP32-S3: no modem chip, no SIM card.” README 写默认固件是只收的扫描器，发射默认关闭。话题为空，靠描述里的 `esp32` 计入。它也出现在领域新项目，那里写了创建时间和 README 限制；本节只写总 star。烧录、扫频和接入步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：11025
- [okalachev/flix](https://github.com/okalachev/flix) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：2639。这条来自自动控制常青检索，不在嵌入式本查询本页。
- [davidrapan/ha-solarman](https://github.com/davidrapan/ha-solarman) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：570。这条来自电力电子常青检索，不在嵌入式本查询本页。

### AI

- [browser-use/browser-use](https://github.com/browser-use/browser-use)
  - 说明：给 AI 代理一套能自己开网页、点按钮、填表的浏览器环境，让代理按人的方式把网站上的步骤做完。搜索描述仍写 90.5%，并写 Stealth Bench V2 上 7 家里排第一。README 这次写 2026-12-08 的 Stealth Bench V2 是 97.6%，并写 BrowserArena 91%、ComputeSDK 受保护站点 97%。安装仍钉 `browser-use==1.0.12`。这些是 README 的数字，不是本次实测。话题含 `llm` 与 `ai-agents`。绕过检测的做法不写入正文。
  - 领域：AI
  - 总 star：124213
- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
  - 说明：在编程代理旁边再跑一个记笔记的代理，把这次会话里做过的事压成下次还能用的上下文，免得新开会话又从零读文件。搜索描述写它压缩会话并在之后的会话里注入相关上下文。README 写它适用于 Claude Code、Codex、Cursor、OpenCode，以及另外 11 个代理；并写 Copilot CLI、Goose、Roo Code、Warp、Zed 和 Amp 只能搜索记忆，它们的会话不会被记录。版本徽章这次是 17.20.0。Node.js 要求写 20.x 这条线要 20.19 或更新，或者 22.12 或更新。话题含 `ai-agents`。话题里的 `rag` 不是本次关键词。安装命令不写入正文。
  - 领域：AI
  - 总 star：123972
- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
  - 说明：给编程代理一条命令行，让它去读和搜索自己原本打不开的几个网站，而不必为每个站点单独接一家收费接口。搜索描述写的是 Twitter、Reddit、YouTube、GitHub、Bilibili 和 XiaoHongShu，并写零 API 费用。README 中文标题写的是让代理读懂小红书、B 站、YouTube 和 Reddit。要求写 Python 3.10 及以上，许可证徽章是 MIT。话题是 `llm-tools`，按词边界计入 `llm`，不是单独的 `llm` 话题；话题里的 `ai-agent` 是单数，不等于 `ai-agents`。话题里的 mcp 不是本次关键词。采集和绕过站点限制的做法不写入正文。
  - 领域：AI
  - 总 star：123204
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  - 说明：这本书的配套代码，用 PyTorch 从头实现一个类似 GPT 的模型，并带上预训练和微调。搜索描述写的就是一步步实现。README 写 ISBN 9781633437166。这是一本书自己的代码仓库，不是外部公开课清单，正文保留。话题含 `llm` 与 `pytorch`。
  - 领域：AI
  - 总 star：110430
- [MRPT/mrpt](https://github.com/MRPT/mrpt) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：2189。这条来自自动控制常青检索，不在 AI 本查询本页。

### 功率器件 Power Devices

本页没有以功率器件为归类的完整条目。

### 电力电子电源 Power Supply

- [AndyShaman/BYDMate](https://github.com/AndyShaman/BYDMate)
  - 说明：在比亚迪 DiLink 车机上直接读电池管理系统的数据，把行车电脑低估的电耗补成实际消耗，并记下行程和充电。搜索描述写分屏、仪表导航、盲区摄像头，以及真实的 BMS 消耗。README 写原厂电脑把消耗低估 10% 到 30%，BYDMate 从 BMS 的 energydata 读数；并写从 3.0.0 起直接走车辆系统服务，不再需要第三方应用 D+。SoH 写明在豹 3 和 DiLink 3.0（元 UP）上确认过，其它车型的健康卡片没有这个字段。搜索描述里的 “voice AI agent” 是空格写法，不等于 `ai-agents`。话题里的 `ai` 不是本次关键词，不跨到 AI。靠描述里的 `bms` 计入。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：616
- [davidrapan/ha-solarman](https://github.com/davidrapan/ha-solarman)
  - 说明：让 Home Assistant 经 Solarman 棒状记录器读到逆变器一侧的发电数据，而不必先把各品牌的采集棒拆开各写一套。搜索描述是 “Solarman Stick Logger integration for Home Assistant”。README 写它建立在异步的 pysolarmanv5 上，并支持 Modbus TCP。话题含 `inverter`，所以完整条目放在电力电子；话题含 `modbus`，嵌入式一节一行带过。安装步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：570
- [fl4p/batmon-ha](https://github.com/fl4p/batmon-ha)
  - 说明：让 Home Assistant 通过蓝牙连上 JK、JBD、Daly、ANT、SOK 等电池管理系统，在家里看电芯和电流，而不必为每一种表再写一个集成。搜索描述写的就是这个蓝牙连接。README 开头写用主机自己的蓝牙，不另加 USB、串口、RS485 或 ESP32；后文又写一部分 BMS 可以改走 USB 转 RS485。搜索话题没有 `esp32`，不跨到嵌入式。话题含 `bms` 以及多条带 `bms` 的话题名。接线步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：540

### 自动控制 Control

- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己组装的家用扫地机器人，用二维激光雷达建图并自己导航，日常功能不依赖云。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能按物料单装出来，今天只能跑仿真，组装说明要等第一份物料单在真机上核对之后。许可证徽章是 Apache-2.0。话题含 `ros2` 与 `slam`，所以完整条目放在自动控制；话题含 `esp32`，嵌入式一节一行带过。它来自嵌入式常青检索，不在自动控制本页。装配步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13465
- [okalachev/flix](https://github.com/okalachev/flix)
  - 说明：用通用零件从零做一台基于 ESP32 的四旋翼，给飞行控制的教学和研究一个能飞的最小系统。搜索描述是 “Making an ESP32-based quadcopter from scratch”。README 写固件大约 2000 行 Arduino，通信用 MAVLink，走 Wi-Fi 或 ESP-NOW；机架文件名是 flix-frame-1.1，写明用 3D 打印。话题含 `flight-controller`，所以完整条目放在自动控制；话题含 `esp32` 与 `firmware`，嵌入式一节一行带过。物料表里写了 MOSFET，分类不看 README 正文，搜索描述和话题都没有 `mosfet`，不跨到功率器件。焊接和接线不写入正文。
  - 领域：自动控制 Control
  - 总 star：2639
- [MRPT/mrpt](https://github.com/MRPT/mrpt)
  - 说明：给移动机器人提供一套定位、建图和运动估计的 C++ 库，让研究代码不必从粒子滤波和地图结构写起。搜索描述是 “The Mobile Robot Programming Toolkit (MRPT)”。README 写 MRPT 3 用现代 C++17，平台表里列了 ROS 2 Humble、Jazzy、Kilted、Lyrical 和 Rolling。搜索话题没有 `ros2`。话题含 `slam`，所以完整条目放在自动控制；话题含 `computer-vision`，AI 一节一行带过。编译步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2189
- [ROBOTIS-GIT/turtlebot3](https://github.com/ROBOTIS-GIT/turtlebot3)
  - 说明：TurtleBot3 的 ROS 软件包，给这台教学用移动机器人提供底盘、仿真和导航相关的现成代码。搜索描述是 “ROS packages for Turtlebot3”。README 列出相关仓库和官方文档入口，没有另写一段功能说明。话题含 `slam`。安装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2122
- [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
  - 说明：用一套可以换算法的 Python 仿真和一本公开教材，把定位、建图、规划和跟踪串成同一辆自学车，而不是每个算法各看各的例子。搜索描述写的就是按章长出来的自动驾驶系统。README 写定位一节已经能让 EKF、UKF 和粒子滤波在同一条路线上并排跑，本地安装要求 Python 3.14.x。DOI 徽章是 10.5281/zenodo.24722072。许可证写的是 MIT。话题含 `slam` 与 `kalman-filter`。话题里的 `model-predictive-control` 不等于 `mpc`，不另计。这是一套仿真加教材，不是外部公开课清单，正文保留。运行命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：1994

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、README 读取和仓库元数据读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式新项目一行）、lingbot-map-v2（自动控制完整，AI 新项目一行）、oomwoo（自动控制完整，嵌入式常青一行）、flix（自动控制完整，嵌入式常青一行）、MRPT（自动控制完整，AI 常青一行）、ha-solarman（电力电子完整，嵌入式常青一行）。同一领域不再写第二行。`jonathanmuller/NoModem` 同时出现在嵌入式新项目和嵌入式常青，两处都是嵌入式，不另开领域节。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，请求头 `Accept: application/vnd.github.raw`，下列仓库全部 HTTP 200：`earendil-works/pi`、`alibaba/open-code-review`、`jonathanmuller/NoModem`、`whstudio123/ChipCell`、`boraiks/circuitplan.com`、`noahrojas/corel-particleshop`、`TKasperczyk/jarvis-arc`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`ACE-Music/ACE-Music-V1-Flash`、`Manas-H13/SIC-Ecommerce-MVK`、`MONader30NK/SICXE_OnePass_Assembler`、`Robbyant/lingbot-map-v2`、`vinodsite8596/melodics-ultimate`、`linhhidayat/zed-rules`、`makerspet/oomwoo`、`esphome/esphome`、`xinnan-tech/xiaozhi-esp32-server`、`browser-use/browser-use`、`thedotmack/claude-mem`、`Panniantong/Agent-Reach`、`rasbt/LLMs-from-scratch`、`AndyShaman/BYDMate`、`davidrapan/ha-solarman`、`fl4p/batmon-ha`、`okalachev/flix`、`MRPT/mrpt`、`ROBOTIS-GIT/turtlebot3`、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`、`nexu-io/open-design`。另十三次仓库 API 读取都是 HTTP 200：`flipperdevices/flipperzero-firmware`、`google-gemini/gemini-cli`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset`、`wkcollis1-eng/DIY-LiFePO4-UPS`、`SteveMacenski/slam_toolbox`、`cyyself/freeEUICC-HW`、`NVIDIA/garak`、`DietrichGebert/ponytail`、`syssi/esphome-jk-bms`、`clipy-recorder/clipy`、`justcallmekoko/ESP32Marauder`、`rileydeacon/s5-unlocker`。`NoModem` 的烧录、扫频和接入步骤未写入正文。`ChipCell` 的频率、烧录、鉴权和接入步骤未写入正文。`jarvis-arc` 的烧录、接管和接入步骤未写入正文。`llm.asm` 的 00 行和 04 到 06 行体积未展开。`open-code-review`、`circuitplan`、`sculta`、`opengame`、`ACE-Music`、`lingbot-map-v2`、`esphome`、`xiaozhi-esp32-server`、`browser-use`、`claude-mem`、`Agent-Reach`、`LLMs-from-scratch`、`pi`、`BYDMate`、`ha-solarman`、`batmon-ha`、`oomwoo`、`flix`、`mrpt`、`turtlebot3`、教材仓库的安装、烧录、装配、配网或运行步骤未写入正文。`justcallmekoko/ESP32Marauder`、`sai2fast/zword`、`SicuWave/SicuSDK`、`SicTerm/sicterm`、`plushcollard/Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC`、`LumiMod/Luminol`、`Lucas-Qh-Lai/lumix-s5-all-in-one`、`Mut9u/dcent-os`、`gibletto/cvs2-naomi-dc`、`Lida-V/3DCharaMakeStudio`、`Patchsite8/klevgrand-slammer`、`Sixxxb/Afterfield`、`SickGear/SickGear.Docker`、`linuxserver/docker-sickgear`、`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`、`ChrisBeeti/Sichere-Netzwerke-Lab`、`ufoptg/MuSicX`、`ciribob/DCS-SimpleRadioStandalone`、`dcm4che/dcm4chee-arc-light`、`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM` 未读取 README，按搜索描述和名称词边界判断。`ESP32Marauder` 的手法未写入正文。`dcent-os` 的刷写和调参未写入正文。`Sickly-Days` 那条的解锁和资源步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 23 条，规则命中 2 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 23 条后，另一次 GET 同一 URL 仍是 HTTP 200，用同一解析器得到 23 条，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`mlflow/mlflow` 29394→29393，`pydantic/pydantic` 30098→30097，`nextlevelbuilder/ui-ux-pro-max-skill` 168484→168483，`kalil0321/reverse-api-engineer` 8544→8543，`NVIDIA/NOCA` 11120→11119。正文用第一次解析的数字。今日页面本身有 23 条，不是解析丢条。页面顺序不是严格按 stars today 降序，下面的未命中列表按 stars today 降序重排。`solidjs/solid` 在两次解析里都没有 stars today。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`NVIDIA/NOCA`（11120，2976；计算机使用代理，没有 `llm`，也不等于 `ai-agents`）、`nextlevelbuilder/ui-ux-pro-max-skill`（168484，1255；界面设计技能，描述里的 AI 是弱词）、`kalil0321/reverse-api-engineer`（8544，851；把网站收成带类型的接口客户端，没有领域关键词）、`ruvnet/RuView`（110028，676；Wi-Fi 空间感知，页面没有 topics，名称和描述都没有领域词）、`mrdoob/three.js`（122260，149；三维库）、`n8n-io/n8n`（215102，137；工作流平台，描述里的 AI 是弱词）、`vllm-project/vllm`（99407，55；推理引擎，描述里的 LLMs 不等于 `llm`）、`golang/go`（138409，45）、`electron/electron`（124493，43）、`appwrite/appwrite`（59198，34；描述里的 agents 不等于 `ai-agents`）、`pydantic/pydantic`（30098，32）、`keycloak/keycloak`（38562，24）、`mongodb/mongo`（28783，23）、`sveltejs/svelte`（90248，18）、`mlflow/mlflow`（29394，14；描述里的 LLMs 不等于 `llm`）、`gohugoio/hugo`（90843，14）、`apache/kafka`（34442，11）、`dmlc/xgboost`（29147，5）、`eslint/eslint`（27766，4）、`evanw/esbuild`（40298，4）。`solidjs/solid`（37173；页面没有 stars today，不补猜）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。昨日热度里的 `NVIDIA/garak` 这次不在这 23 条里。仓库 API 的 `stargazers_count` 是 12912，昨日 Trending 总 star 是 12501，两处来源不同，不把差值写成今日新增。

### B. 领域新项目（`created:>=2026-11-24 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-24 stars:>2`。HTTP 200。`total_count=486`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。规则留下的 `corel-particleshop` 经人工剔除后，正文保留 `jonathanmuller/NoModem`（11025）、`whstudio123/ChipCell`（1065）、`boraiks/circuitplan.com`（397）、`TKasperczyk/jarvis-arc`（303）。窗口起点从 2026-11-23 移到 2026-11-24。昨日这几条里，NoModem、ChipCell、circuitplan、jarvis-arc 的 `created_at` 都不早于 2026-11-24，仍在结果里。昨日搜索总 star 是 NoModem 10571、ChipCell 927、circuitplan 380、jarvis-arc 291。今日是 11025、1065、397、303。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`cyyself/freeEUICC-HW` 的 `created_at` 为 `2026-11-29T17:10:29Z`，仍在窗口内，本次不在返回的 5 条里。仓库 API 的 `stargazers_count` 是 278，昨日仓库 API 是 274，两处都是仓库 API，不把差值写成今日新增，也不猜它现在的搜索总 star。另有 1 条一行：`alesha-pro/llm.asm`（9442，话题含 bare-metal，来自 AI 检索）。它不在本查询前 5。
  - 人工剔除：`noahrojas/corel-particleshop`（总 star 394；话题含 `esp32`）。搜索描述是 Windows 上给照片编辑器用的粒子笔刷插件。README 标题是 Corel Particleshop，写的是 PaintShop Pro 和 Photoshop 一类宿主里的笔刷，页首类型徽章是 Reference。全文没有 ESP32。话题里同时堆了 `arkit`、`gps-data`、`skyhook`，和正文对不上。话题里的 `esp32` 是话题堆砌。正文不收。`created_at` 为 `2026-12-15T23:08:59Z`。昨日搜索总 star 是 394，本次仍是 394。两处都是搜索总 star，没有 24 小时字段。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-24 stars:>2`。HTTP 200。`total_count=3279`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（36824）、`alesha-pro/llm.asm`（9442）、`nexu-io/opengame`（7540）、`ACE-Music/ACE-Music-V1-Flash`（6941）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日搜索总 star 是 sculta 36070、llm.asm 9398、opengame 7472、ACE-Music 7648。今日是 36824、9442、7540、6941。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`opengame` 今日总 star 高于 `ACE-Music`，排序对调。`clipy-recorder/clipy` 的 `created_at` 是 `2026-11-22T16:08:49Z`，早于本次窗口起点，不在新项目检索里。仓库 API 的 `stargazers_count` 是 5216，话题仍含 `ai-agents`。`sculta` 的搜索描述仍写 1.2 MB；README 标题仍写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`llm.asm` 的 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6；同一张表另写 12.2K 上下文 134.8 tok/s。00 行和 04 到 06 行的体积列这次不展开。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（834，话题含 computer-vision）。它不在本查询前 5。
  - 未命中：`sai2fast/zword`（总 star 6094；描述是 “The reverse engineering engine built for AI agents”。“AI agents” 是空格写法，不等于 `ai-agents`，也没有 `llm`）。逆向步骤不写入正文。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-24 stars:>2`。HTTP 200。`total_count=5`，返回 5，规则保留 2，未命中 3。剩余配额 25。规则留下的 `SIC-Ecommerce-MVK` 和 `SICXE_OnePass_Assembler` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `SicuWave/SicuSDK`（6）、`Manas-H13/SIC-Ecommerce-MVK`（4）、`SicTerm/sicterm`（4）、`MONader30NK/SICXE_OnePass_Assembler`（3）、`plushcollard/Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC`（3）。两条 4 星和两条 3 星各自星数相同，脚本把命中和未命中拆开保存，同星条目的接口先后没有完整保留，未补查。昨日 `total_count` 是 6，本次是 5。昨日返回的 5 条里有 `sichmesh/sich-firmware`，本次不在返回的 5 条里，不猜它现在的总 star。SicuSDK、sicterm、SIC-Ecommerce-MVK、SICXE 两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；名称命中 `sic`，搜索描述为空）。README 标题是 E-Commerce Sales Analysis & Recommendation Dashboard，写的是 Streamlit 销售分析和推荐看板，不是碳化硅器件。名称里的 `sic` 是撞名。正文不收。`created_at` 为 `2026-12-03T06:07:33Z`。
  - 人工剔除：`MONader30NK/SICXE_OnePass_Assembler`（总 star 3；描述命中 `sic`）。搜索描述是 “One-pass SIC/XE assembler in Python”。README 标题是 One-Pass SIC/XE Assembler，写的是教学用 SIC/XE 机器的一遍汇编器，不是碳化硅器件。描述里的 `SIC/XE` 按词边界撞上 `sic`。正文不收。`created_at` 为 `2026-12-07T20:16:06Z`。话题含 `sicxe`，`sicxe` 不等于 `sic`，命中来自描述而不是这个话题。
  - 名称词边界未命中：`SicuSDK`（6；名称 `Sicu` 后面还有字母，不等于 `sic`。搜索描述是 “SicuWave AI API SDK”，不是碳化硅器件。本次没有另读 README）、`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）、`Sickly-Days-and-Summer-Traces-3D-Mod-Unlimited-Resources-PC`（3；名称 `Sickly` 里 sic 后面还有字母，不等于 `sic`。搜索描述是一款游戏的模组页，与碳化硅无关。解锁步骤不写入正文）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-24 stars:>2`。HTTP 200。`total_count=109`，返回 5，规则保留 0，未命中 3，另有 2 条只命中嵌入式。剩余配额 23。正文无新项目。按总 star，本页顺序是 `LumiMod/Luminol`（389）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（163）、`Mut9u/dcent-os`（111）、`gibletto/cvs2-naomi-dc`（103）、`Lida-V/3DCharaMakeStudio`（74）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-23 移到 2026-11-24。昨日搜索总 star 是 Luminol 383、lumix 160、dcent-os 111、cvs2-naomi-dc 103。今日是 389、163、111、103。这是两次搜索的总 star，没有 24 小时新增字段。`rileydeacon/s5-unlocker` 昨日在返回的 5 条里，搜索总 star 是 185；它的 `created_at` 是 `2026-11-23T23:58:52Z`，早于本次 `created:>=2026-11-24`，所以不在本次新项目结果里。仓库 API 的 `stargazers_count` 是 186。两处来源不同，不把差值写成 24 小时新增。`3DCharaMakeStudio` 新进入本页。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`LumiMod/Luminol`（389）是松下 Lumix DC-S5 的功能增强套件，描述里的 DC-S5 是相机型号，不等于 `dc-dc`。`gibletto/cvs2-naomi-dc`（103）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Lida-V/3DCharaMakeStudio`（74）是三维角色制作工具，名称和描述都没有电力电子关键词。`Lucas-Qh-Lai/lumix-s5-all-in-one`（163；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。描述里的 AI AF 是弱词。脚本匹配只有嵌入式的 `topic:embedded` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节）。`Mut9u/dcent-os`（111；搜索描述是替换矿机原厂固件并按本地遥测自动调芯片。名称里的 dc 不等于 `dc-dc`。脚本匹配是嵌入式的 `topic:esp32` 与 `topic:firmware`，不在嵌入式新项目前 5，不跨节。刷写和调参步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-24 stars:>2`。HTTP 200。`total_count=95`，返回 5，规则保留 3，未命中 2。剩余配额 21。规则留下的 `melodics-ultimate` 和 `zed-rules` 经人工剔除后，正文保留 `Robbyant/lingbot-map-v2`（834）。`lingbot-map-v2` 昨日搜索是 828，本次是 834。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（834）、`vinodsite8596/melodics-ultimate`（387）、`Patchsite8/klevgrand-slammer`（233）、`Sixxxb/Afterfield`（65）、`linhhidayat/zed-rules`（62）。星数各不相同，顺序由总 star 决定。窗口起点从 2026-11-24。昨日 `total_count` 是 96。昨日搜索总 star 是 melodics-ultimate 387、klevgrand-slammer 190、Afterfield 65。今日是 387、233、65。这是两次搜索的总 star，没有 24 小时字段。`tum-vision/OrthoSLAM` 昨日在返回的 5 条里，搜索总 star 是 53；本次不在返回的 5 条里，不猜它现在的总 star。
  - 人工剔除：`vinodsite8596/melodics-ultimate`（总 star 387；话题含 `slam`）。搜索描述是 Windows 上的节奏训练应用。README 写的是鼓垫和键盘的跟练、groove 练习和技能记录，并写 Melodics 是 Melodics Limited 的商标。全文没有定位建图。话题里同时堆了 `drone`、`gazebo`、`ros`、`jetson-nano`，和正文对不上。话题里的 `slam` 是撞名，不是 SLAM。正文不收。`created_at` 为 `2026-12-15T22:28:08Z`。昨日搜索总 star 是 387，本次仍是 387。两处都是搜索总 star，没有 24 小时字段。
  - 人工剔除：`linhhidayat/zed-rules`（总 star 62；话题含 `slam`）。搜索描述是 “Validates and applies business rule policies to datasets and workflows using Zed Rules.” README 标题是 Zed Rules - Business Rule Validation Engine on Windows 10/11，写的是物流公司里校验出货记录的规则编辑器，页首类型徽章是 Reference。全文没有定位建图，也没有 Stereolabs 的 ZED 相机。话题里同时堆了 `point-cloud`、`stereolabs`、`zed-camera`、`cursor`，和正文对不上。话题里的 `slam` 是话题堆砌。正文不收。`created_at` 为 `2026-12-22T23:44:11Z`。
  - 名称和 topics 未命中：`Patchsite8/klevgrand-slammer`（总 star 233；名称 `slammer` 里 slam 后面还有字母，不等于 `slam`。搜索描述是 Windows 上的鼓机插件，与定位建图无关）。`Sixxxb/Afterfield`（总 star 65；名称没有 `slam`。搜索描述是 “Real-time 3D Gaussian Splatting SLAM, fully on iPhone (ARKit + LiDAR + Metal)”。“SLAM” 是空格写法，不在强特征描述词里，描述命中不计入）。正文不收。

### C. 领域常青（`pushed:>=2026-12-17 stars:>3`，`sort=stars`，`per_page=5`，`page=3`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-17 stars:>3`。HTTP 200。`total_count=1537`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=3`、`per_page=5`，本页是总结果里按总 star 排序后的第 11 到第 15 条。本查询正文：`justcallmekoko/ESP32Marauder`（13517）、`makerspet/oomwoo`（13465，一行，完整条目在自动控制）、`esphome/esphome`（12347）、`xinnan-tech/xiaozhi-esp32-server`（11672）、`jonathanmuller/NoModem`（11025）。上次第 3 页写在 2026-12-20 的报告里，当时推送窗口是 `pushed:>=2026-12-13`，正文是 flipperzero-firmware 17214、ESP32Marauder 13489、oomwoo 13441、esphome 12324、xiaozhi-esp32-server 11642。`flipperdevices/flipperzero-firmware` 的仓库 API `pushed_at` 是 `2026-12-16T11:38:01Z`，早于本次 `pushed:>=2026-12-17`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 17242。2026-12-20 的搜索总 star 是 17214。两处来源不同，不把差值写成 24 小时新增。ESP32Marauder、oomwoo、esphome、xiaozhi 两处都是总 star，没有 24 小时字段。`NoModem` 新进入本页。`ESP32Marauder` 只记是 Wi-Fi/蓝牙工具，手法不写入正文，本次没有读取 README。另有 1 条一行来自自动控制常青：`okalachev/flix`（2639，话题含 esp32）。它不在本查询本页。2026-12-20 第 3 页给它的一行是 2629，那也是当时的搜索总 star。另有 1 条一行来自电力电子常青：`davidrapan/ha-solarman`（570，话题含 modbus）。它不在本查询本页。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-17 stars:>3`。HTTP 200。`total_count=11426`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `browser-use/browser-use`（124213）、`thedotmack/claude-mem`（123972）、`Panniantong/Agent-Reach`（123204）、`rasbt/LLMs-from-scratch`（110430）。按总 star，本页顺序是 browser-use、claude-mem、Agent-Reach、open-design、LLMs-from-scratch。`page=3` 是总结果里的第 11 到第 15 条。`browser-use` 靠话题 `llm` 与 `ai-agents`。`claude-mem` 靠话题 `ai-agents`。`Agent-Reach` 靠话题 `llm-tools` 的词边界。`LLMs-from-scratch` 靠话题 `llm` 与 `pytorch`。上次第 3 页（2026-12-20，推送窗口 `pushed:>=2026-12-13`）的正文是 browser-use 123926、claude-mem 123466、LLMs-from-scratch 110209、gemini-cli 110099。`google-gemini/gemini-cli` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-22T20:15:02Z`，满足本次推送窗口；`stargazers_count` 是 110207，低于本页返回的最低总 star 110430，所以不在第 11 到第 15 条里。2026-12-20 的搜索总 star 是 110099。两处来源不同，不把差值写成 24 小时新增。browser-use、claude-mem、LLMs-from-scratch 两处都是总 star，没有 24 小时字段。`Agent-Reach` 重新进入本页。2026-12-16 第 3 页给它的搜索总 star 是 120644，本次是 123204。两处都是总 star，没有 24 小时字段。`claude-mem` 的版本徽章这次是 17.20.0；2026-12-20 写的是 17.15.0。`browser-use` 的搜索描述仍写 90.5%，README 仍写 2026-12-08 的 97.6%，安装仍钉 `browser-use==1.0.12`。`DietrichGebert/ponytail` 的仓库 API `pushed_at` 是 `2026-12-14T17:44:57Z`，早于本次 `pushed:>=2026-12-17`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 218835，话题仍含 `llm` 与 `ai-agents`。另有 1 条一行来自自动控制常青：`MRPT/mrpt`（2189，话题含 computer-vision）。它不在本查询本页。
  - 未命中：`nexu-io/open-design`（总 star 113262；描述是 “The 1st Collaborative AI Design Agent Workspace”，后面还有 “with your team and AI agents”。“AI Design Agent” 和空格分开的 “AI agents” 都不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 Agent-Reach 和 LLMs-from-scratch 之间。2026-12-20 第 3 页它是 112816。两处都是总 star，没有 24 小时字段。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-17 stars:>3`。HTTP 200。`total_count=28`，返回 5，规则保留 0，未命中 4，排除清单 1。剩余配额 24。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条，不是失败。本页没有以功率器件为最贴近领域的完整条目。按总 star，本页顺序是 `SickGear/SickGear.Docker`（13）、`linuxserver/docker-sickgear`（12）、`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（12）、`ChrisBeeti/Sichere-Netzwerke-Lab`（11）、`ufoptg/MuSicX`（10）。两条 12 星的接口先后按脚本保存的 dropped 列表记录。上次第 3 页（2026-12-20，推送窗口 `pushed:>=2026-12-13`）返回的是 HuSIC 21、MESD 19、sickle 19、DIY 17、My-Web-Intelligence-v2 16，`total_count` 是 37。`total_count` 本次是 28。那 5 条这次都不在返回的 5 条里。`SJTU-YONGFU-RESEARCH-GRP/MESD-MOSFET-Electrical-Simulation-Dataset` 的仓库 API `pushed_at` 是 `2026-12-13T06:12:52Z`，早于本次窗口；`stargazers_count` 是 20。`wkcollis1-eng/DIY-LiFePO4-UPS` 的仓库 API `pushed_at` 是 `2026-12-13T22:08:46Z`，同样早于本次窗口；`stargazers_count` 是 17。两处来源不同，不把差值写成 24 小时新增。
  - 清单排除：`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（总 star 12；名称命中 awesome，是合集镜像。搜索描述为空）。
  - 名称词边界未命中：`SickGear.Docker`（13；名称 `SickGear` 里 sic 后面还有字母。搜索描述是 SickGear 容器）、`docker-sickgear`（12；名称同样不等于 `sic`。搜索描述为空）、`Sichere-Netzwerke-Lab`（11；名称 `Sichere` 里 sic 后面还有字母。搜索描述为空）、`MuSicX`（10；名称 `MuSicX` 里 sic 前后都有字母。搜索描述是 YouTube Music 客户端）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-17 stars:>3`。HTTP 200。`total_count=441`，返回 5，规则保留 3，未命中 2。剩余配额 22。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。本查询完整条目是 `AndyShaman/BYDMate`（616）、`davidrapan/ha-solarman`（570）、`fl4p/batmon-ha`（540）。按总 star，本查询本页顺序是 BYDMate（616）、`ciribob/DCS-SimpleRadioStandalone`（572）、ha-solarman（570）、batmon-ha（540）、`dcm4che/dcm4chee-arc-light`（509）。星数各不相同，顺序由总 star 决定。上次第 3 页（2026-12-20）的完整条目是 Sungrow 738、BYDMate 609。`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-23T23:17:41Z`，满足本次推送窗口；`stargazers_count` 是 742。2026-12-23 第 2 页的搜索总 star 是 741。两处来源不同，不把差值写成 24 小时新增，也不猜它现在排在第几页。BYDMate 2026-12-20 第 3 页搜索总 star 是 609，本次是 616。两处都是总 star，没有 24 小时字段。`ha-solarman` 与 `batmon-ha` 新进入本页。2026-12-16 第 3 页的 batmon-ha 搜索总 star 是 540，本次仍是 540。`syssi/esphome-jk-bms` 的仓库 API `pushed_at` 是 `2026-12-14T09:10:02Z`，早于本次窗口，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 1081。`ha-solarman` 同时命中嵌入式的 modbus，完整条目在这里。
  - 名称和搜索描述未命中电力电子：`DCS-SimpleRadioStandalone`（572；搜索描述是 DCS 的独立电台，名称里的 DC 不等于 `dc-dc`）、`dcm4chee-arc-light`（509；名称里的 dc 不等于 `dc-dc`，描述是 DICOM 归档应用）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-17 stars:>3`。HTTP 200。`total_count=302`，返回 5，规则保留 4，排除清单 1，未命中 0。剩余配额 29。正文保留 `okalachev/flix`（2639）、`MRPT/mrpt`（2189）、`ROBOTIS-GIT/turtlebot3`（2122）、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`（1994）。另有 1 条完整条目来自嵌入式常青第 3 页：`makerspet/oomwoo`（13465，话题含 ros2 与 slam）。它不在本查询本页。按总 star，本查询本页顺序是 flix、mrpt、awesome-NeRF-and-3DGS-SLAM、turtlebot3、教材。`page=3` 是总结果里的第 11 到第 15 条。上次第 3 页（2026-12-20）的正文是 slam_toolbox 2821、flix 2629、mrpt 2185、turtlebot3 2115。`SteveMacenski/slam_toolbox` 这次不在返回的 5 条里。仓库 API 的 `pushed_at` 是 `2026-12-16T20:14:28Z`，早于本次 `pushed:>=2026-12-17`，所以不在本次常青结果里。仓库 API 的 `stargazers_count` 是 2826。2026-12-20 的搜索总 star 是 2821。两处来源不同，不把差值写成 24 小时新增。flix、mrpt、turtlebot3 两处都是总 star，没有 24 小时字段。教材重新进入本页。2026-12-17 第 4 页给它的搜索总 star 是 1986，本次是 1994。两处都是总 star，没有 24 小时字段。`flix` 物料表里的 MOSFET 不跨到功率器件。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 清单排除：`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM`（总 star 2175；话题含 `slam`，但是 awesome 合集）。

# GitHub 领域日报 · 2026-12-01

生成时间：2026-12-01 07:31（北京时间）。数据拉取开始于 2026-12-01 07:31:20（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-01（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-11-24 及之后有推送、总 star > 3。轮换页 `page = (当年第 335 天 mod 4) + 1 = 4`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [jingyaogong/minimind](https://github.com/jingyaogong/minimind) 让人用自己的显卡从零训一个大约 64M 的小模型；总 star 73657，24 小时新增 star 683。这是今日热度里唯一命中领域的仓库。
2. [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) 从连续的彩色画面里估计相机怎么动、场景有多深，并且按流式往前算；创建于 2026-11-26，总 star 560，没有 24 小时新增数据。这是近 30 天新项目里自动控制星数最高的命中仓库。
3. [simplexai-labs/linger](https://github.com/simplexai-labs/linger) 在自己的电脑上跑一个私人代理，模型和记忆留在本机；总 star 5593，没有 24 小时新增数据。这是近 30 天新项目里星数最高的命中仓库。

## A. 今日热度

Trending 页面解析到 16 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 1 条。

嵌入式、功率器件、电力电子电源、自动控制在这 16 条里都没有命中。

### AI

- [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
  - 说明：把大模型的训练过程拆到个人显卡上能跑完，用来看懂预训练、微调和对齐。README 写主线最小版本大约 64M，并用 PyTorch 从零实现整条训练链路。同一段注明「2 小时」是监督微调阶段在单张 NVIDIA 3090 上跑完 1 个 epoch 的实测，「3 块钱」是这段时间的租卡费用。搜索描述里的 LLM 计入 AI。
  - 领域：AI
  - 总 star：73657
  - 24 小时新增 star：683

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面基于 LVGL，语言有英语、简体中文、俄语和西班牙语。`vendor/` 里写明 STM32CubeH7 与 LVGL 9.6.0，用 PlatformIO 构建。话题含 embedded、stm32 与 stm32h7。烧录步骤不写入正文。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：397
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；VirusTotal 徽章写的是 v2.0.2，正文另有一节 “New in v2.0.0”。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 esp32 与 esp32-s3。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：231
- [elitehomeznoida20-blip/dma-firmware-customization](https://github.com/elitehomeznoida20-blip/dma-firmware-customization)
  - 说明：仓库自称是一份硬件混淆指南，针对 LambdaConcept 的 PCIe Screamer Squirrel（Xilinx Artix-7），让主机枚举到的设备标识被改掉。搜索描述是 “Hardware Obfuscation Guide: PCIe DMA Firmware Customization for Security Research”，README 标题是 “DMA Firmware Customization Framework for Windows”。这是在总线上隐瞒设备身份，正文不写配置、构建和改写步骤。话题含 embedded 与 esp32，仓库名含 firmware，因此归入嵌入式；README 全文没有 ESP32，不把话题里的 esp32 写成这块板的主控。话题里同时有 adc、battery-monitor、hub75、oled 等和这份说明对不上的标签，也有 xilinx-vivado。`created_at` 为 `2026-11-26T21:01:17Z`。
  - 领域：嵌入式 Embedded
  - 总 star：213
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机。README 写固件是 ESP-IDF v5.5 加 LVGL，手刷示例路径里写的是 `esp-idf-v5.5.1`；屏是 4.3 英寸 B 款、800×480 电容触摸，只连 2.4 GHz Wi-Fi。Windows 上的配套程序负责把电脑数据送过来，时钟和天气在电脑关机后仍由板子自己显示。README 的页面表里还有 Codex 用量、计时器、GitHub 贡献图，以及 Plex 或 Jellyfin。描述里的 Claude Code 不是 llm，不跨到 AI。话题为空，靠描述里的 ESP32 计入。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：185
- [PopaSpinka/PopkaStudio](https://github.com/PopaSpinka/PopkaStudio)
  - 说明：在浏览器里给 ESP32 的表和屏设计界面，预览用的是板子自己的代码编译成的 WebAssembly，按下 Load 才会把刚好包含这些界面的固件写到板子上。搜索描述写的就是在浏览器里设计表盘，并在真表上一次看到结果。README 列出的板子包括 1.75 英寸圆表、7 英寸 ESP32-P4 屏、4 英寸方屏和 2.06 英寸矩形表，并写预览和手表上的字体、动画、触摸是同一套代码。它把社区板 GUITION 标成 2.9 新增，把 Windows 支持标成 2.8 新增，并写圆表和 7 英寸屏的目标是每秒 60 帧。话题含 embedded、esp32 与 esp32-s3。烧录步骤不写入正文。`created_at` 为 `2026-11-05T20:36:25Z`。
  - 领域：嵌入式 Embedded
  - 总 star：162
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：4183。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，对话不必按次送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡加 64 GB 内存上跑。图注写这个模型的 2-bit 文件是 39 GB；速度表里 RTX 3060（12 GB）那一格是 45.5 token/s。2026 年 11 月的更新另写 PolyStrata v0.2.20-poly.6 加上 Inkling 2 Mini，8 GB 笔记本显卡最高 53 token/s，12 GB 的 RTX 3060 是 68 token/s，RTX 5090 是 196 token/s。这些数字是 README 的说法，不是本次实测。话题 `local-llm` 按词边界计入 llm。`created_at` 为 `2026-11-10T03:50:38Z`。
  - 领域：AI
  - 总 star：5593
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编做大模型推理和训练，不靠 C 运行库，让人在没有常规机器学习栈的时候也能把一个小模型跑起来。搜索描述写三件东西的体积是 12 KB、22 KB、32 KB，并写全部是纯汇编、零 C。README 表格前三行现在是 15,064 B、27,164 B、33,872 B，分别对应 Qwen3-0.6B 推理、可启动的裸机系统和一个 Mini-GPT 训练器；表格一共六行，第四行的技术栈写的是 NASM 加零 libc 的 C。后三行不展开。话题含 llm 与 transformer，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。README 全文没有 ESP32。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：4183
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把已经在用的编程代理接成一个做游戏的工作室，从一个想法走到能玩的小游戏，并带一批可以改的模板。搜索描述写 100 个以上可 remix 的游戏、20 个以上编程代理。README 写的是 25 个内置可玩模板、22 个本地代理，英雄图的替代文字也是这两个数；本次读到的 README 里没有 “100+”。徽章要求 Node.js 22.18 及以上，正文写 CI 钉在 Node.js 26.11.1。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：4101
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个编程代理在 GitHub 的免费运行器上各管一台手机模拟器，并行点开同一个应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个测试员、20 台不同的手机。README 写每个测试员是一个 Claude Code 代理，配一台 iOS 模拟器或 Android 模拟器，并按人设使用应用；公开仓库的运行器不另收费，模型费用在它列出的那些运行里大约是每台手机 0.15 到 0.55 美元。演示应用故意放了 11 个问题，README 写其中一次 4 个测试员找出 9 个，这 4 个的模型费用是 0.87 美元。这些是 README 的数字，不是本次实测。话题含 llm 与 ai-agents。运行命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：2939

### 功率器件 Power Devices

本日无新项目。`total_count=4`，4 条全部返回。规则留下的那条是文献工具，话题 `sic` 不是碳化硅。详见数据源状态。

### 电力电子电源 Power Supply

本日无新项目。返回的 5 条里，名称或描述撞上 `llc` 的两条是网站域名和公司后缀，其余三条的 `dc` 也不是 `dc-dc`。详见数据源状态。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：从不断进来的彩色画面里估计相机位姿、内参、深度和置信度，用来做可以一直往前算的在线重建，而不是先把整段视频收齐再算。搜索描述写的是 LingBot-Map 2.0 的几何流式基座模型。README 写本仓库给出的是技术报告里不带 GCR 的那一版，按因果的在线流式训练。同一页的表 2 把序列平均、Sim(3) 对齐后的绝对轨迹误差写成：KITTI 上这一版 17.56 米，上一版 24.07 米；VBR 上 17.01 米对 31.12 米；Oxford Spires 上 6.17 米对 8.25 米。这些是技术报告里的数字，不是本次实测。许可证徽章是 CC BY-NC 4.0，arXiv 徽章写的是 2611.36099。新闻写 2026-11-30 在 Hugging Face Spaces 上线了交互演示。话题含 slam。话题 `3d-vision` 不等于 computer-vision，不跨到 AI。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：560
- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、走得很长的轨迹做一套离线的视觉惯性定位，补上普通流水线在野外会漂的那一块。搜索描述写的是野外长时程的第一人称 SLAM。README 写相机标定漂移和陀螺仪内参是它补上的两件物理现象，并把 LaMAria 训练集的控制点分数从 69.1 提高到 82.4；同一段写测试集上与 Aria 的 SLAM 打平，并在五类里的三类上第一次超过它，UZH-FPV 排行榜上排第二。这些是 README 的数字，不是本次实测。仓库名含 slam。运行命令不写入正文。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：168
- [ekrrems/Stereo-inertial-slam](https://github.com/ekrrems/Stereo-inertial-slam)
  - 说明：用双目相机加惯性测量做定位和建图，在同一套 C++ 程序里跟踪相机、建稀疏和稠密地图、闭合回环，并用误差状态卡尔曼滤波融合惯性测量。搜索描述写的是一套能理解和执行指定任务的空间系统。README 标题是 RigVis，写它用 C++17、Eigen、OpenCV 和 Ceres 从零实现，并在 KITTI 原始序列 `2011_10_03_drive_0027`（里程计序列 00，4544 帧，3.7 公里）上测过。同一页的表写这条序列上相对平移误差 1.20%、相对旋转误差每 100 米 0.50 度、对齐后的绝对轨迹误差 2.81 米。这些是 README 的数字，不是本次实测。仓库名含 slam。`created_at` 为 `2026-11-01T17:38:10Z`，落在本次创建窗口的第一天。
  - 领域：自动控制 Control
  - 总 star：98

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

`page = 4`，每页 5 条，本页是各查询按总 star 排序后的第 16 到第 20 条。没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [crosspoint-reader/crosspoint-reader](https://github.com/crosspoint-reader/crosspoint-reader)
  - 说明：给一批电子纸阅读器换上可改的开源固件，用来读 EPUB，而不是只能用厂家留在设备里的那套软件。搜索描述写的就是开源电子纸阅读器固件。README 写它已经跑在基于 ESP32-C3 的 Xteink X4 和 X3、基于 ESP32-S3 的 X4 Pro 与 X4 Classic，以及 Seeed reTerminal Sticky、M5PaperMono 等板上，并写阅读引擎支持 EPUB 2/3、连字、中日韩注音和 StarDict 查词。话题含 esp32 与 firmware。
  - 领域：嵌入式 Embedded
  - 总 star：9050
- [meshtastic/firmware](https://github.com/meshtastic/firmware)
  - 说明：Meshtastic 的官方设备固件，让手持设备靠 LoRa 组一个不依赖互联网和蜂窝网的网格，用来传文字、位置和遥测。搜索描述写的就是这套开源、离网的网格通信固件。README 写支持的平台包括 ESP32、nRF52、RP2040/RP2350 和基于 Linux 的设备。话题含 esp32 与 stm32。
  - 领域：嵌入式 Embedded
  - 总 star：8654
- [FreeRTOS/FreeRTOS](https://github.com/FreeRTOS/FreeRTOS)
  - 说明：FreeRTOS 的经典发行仓库，把内核和一套配套库放在一起，给微控制器一个可预期的实时系统。搜索描述写它从 SourceForge 的 SVN 克隆而来，并用子模块带上内核。话题为空，仓库名和描述里的 FreeRTOS 计入嵌入式。README 开头写的是 202411.00 这个发行，把内核和一批库更新到 202406-LTS，并把 Mbed TLS 更新到 v3.5.1。
  - 领域：嵌入式 Embedded
  - 总 star：8025
- [FastLED/FastLED](https://github.com/FastLED/FastLED)
  - 说明：用同一套库驱动各种可寻址彩灯，让 Arduino 和别的微控制器能做灯带动画，而不必为每一种灯珠各写一份驱动。搜索描述写的就是 Arduino 上的彩色 LED 动画库。README 写高端器件上可以带动 30,000 颗以上的灯，便宜的小芯片也能用。这个数字是 README 的说法，不是本次实测。话题含 embedded 与 esp32。
  - 领域：嵌入式 Embedded
  - 总 star：7541
- [BruceDevices/firmware](https://github.com/BruceDevices/firmware)
  - 说明：给 Cardputer、Stick、T-Deck 这类 ESP32 手持板准备的固件，把安全测试要用的功能收在一台能装进口袋的设备里。搜索描述是 “Predatory ESP32 Firmware”。README 写它面向可随身携带的红队操作，并支持 M5Stack、LILYGO 等板。话题含 esp32-s3 与 esp32-c5，按词边界计入 esp32。具体功能清单和烧录命令不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：7483
- [Sguan-ZhouQing/SguanFOC_Library](https://github.com/Sguan-ZhouQing/SguanFOC_Library) — 见下方「自动控制」完整条目。话题含 embedded-systems 与 mcu，此处不展开。领域：嵌入式 Embedded。总 star：1199。这条来自自动控制常青检索，不在嵌入式本查询前 5。

### AI

- [vllm-project/vllm](https://github.com/vllm-project/vllm)
  - 说明：把大模型的推理服务做成高吞吐、省显存的引擎，让同一张卡同时接住更多请求。搜索描述写的就是面向 LLM 的高吞吐、省内存推理和服务引擎。README 写它用分页管理注意力的键和值（PagedAttention），并持续合批进来的请求。仓库名 `vllm` 和描述里的 LLMs 都不等于 llm；话题含 llm、pytorch 与 transformer，因此计入 AI。
  - 领域：AI
  - 总 star：97919
- [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai)
  - 说明：给编程代理一个抓取网页的入口，把页面收成干净的 Markdown 或结构化结果，也可以自己把这套爬虫跑起来。搜索描述写官方的 Crawl4AI Cloud 是托管的抓取、抽取和搜索接口，每月 1,000 点免费额度、不需要信用卡，并写本仓库是支撑它的 Apache-2.0 爬虫，可以自己托管。话题含 llm 与 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。
  - 领域：AI
  - 总 star：88191
- [ruvnet/ruflo](https://github.com/ruvnet/ruflo)
  - 说明：给 Claude Code 和 Codex 套一层代理编排，用来把多个代理的流程、记忆和协作接到同一套工具上。README 的一句定位是 “An agent meta-harness for Claude Code and Codex”。搜索描述写的是多智能体的编排、自适应记忆，以及和 Claude Code、Codex 等的集成。话题含 ai-agents。话题里的 mcp 与 mcp-server 不是本次 AI 关键词，不另计。
  - 领域：AI
  - 总 star：82704
- [unslothai/unsloth](https://github.com/unslothai/unsloth)
  - 说明：在自己的电脑上用一个桌面程序跑和训练语言模型与扩散模型，不必先搭一套训练框架。搜索描述写本地界面支持 GGUF、MLX、Qwen3.8、DeepSeek-V4.1、MiniMax-H3、Gemma 4 和 FLUX 等。README 的标题句写它是第一个用来跑和训练模型的桌面应用。话题含 llm、stable-diffusion 与 reinforcement-learning；`stable-diffusion` 按词边界计入 diffusion。
  - 领域：AI
  - 总 star：80560

### 功率器件 Power Devices

- [SJTU-YONGFU-RESEARCH-GRP/spice_model_benchmark](https://github.com/SJTU-YONGFU-RESEARCH-GRP/spice_model_benchmark)
  - 说明：给 SPICE 器件模型做一套自动核对，用来看半导体模型放进仿真器之后还稳不稳定，而不是只看单条电流电压曲线拟合得好不好。搜索描述写重点在 MOSFET。README 引用 IEEE TCAD 2026 的 NeuralCM-QA 和 IEEE TED 2025 的基准论文，并写神经网络紧凑模型常见的问题包括雅可比病态、导数不光滑和零偏置漏电。描述里的 MOSFETs 是复数，词边界不等于 mosfet；计入靠的是仓库名 spice。安装示例仍写 `yourusername`。话题为空。
  - 领域：功率器件 Power Devices
  - 总 star：10
- [fl4p/fetlib](https://github.com/fl4p/fetlib)
  - 说明：从数据手册里抽出 MOSFET 的参数，按给定的直流变换工况估算开关损耗，用来挑开关管。搜索描述写的是按 DCDC 变换器里的功耗给场效应管排序。README 写损耗模型目前只覆盖同步降压，数据来自 TI、英飞凌、东芝、ST、安森美等厂家页面或 Digi-Key 搜索结果。话题含 mosfet，所以完整条目放在功率器件；话题含 power-supply，电力电子一节一行带过。
  - 领域：功率器件 Power Devices
  - 总 star：9

### 电力电子电源 Power Supply

- [fl4p/fetlib](https://github.com/fl4p/fetlib) — 见上方「功率器件」完整条目。话题含 power-supply，此处不展开。领域：电力电子电源 Power Supply。总 star：9。这条来自功率器件常青检索，不在电力电子本查询前 5。
- [fl4p/batmon-ha](https://github.com/fl4p/batmon-ha)
  - 说明：在 Home Assistant 里用蓝牙读电池管理系统的数据，用来核对电量计报出来的数。搜索描述写连接 JK、JBD、Daly、ANT、SOK、Supervolt 等 BMS。README 开头写的是监测并控制，并写使用主机上的蓝牙时不需要另加 USB、串口、RS485 或 ESP32；后文把 RS485 和 ESPHome 蓝牙代理列为可选。搜索话题没有 esp32，不跨到嵌入式。话题里的 jikong-bms、daly-bms 等按词边界计入 bms。
  - 领域：电力电子电源 Power Supply
  - 总 star：537

### 自动控制 Control

- [google-deepmind/mujoco_mpc](https://github.com/google-deepmind/mujoco_mpc)
  - 说明：在 MuJoCo 里做实时的模型预测控制，让人交互式地编写和求解机器人任务，而不是只回放一段已经算好的轨迹。搜索描述写的是用预测控制做实时行为合成。README 写它由 Google DeepMind 开发，基于导数的规划器包括 iLQG 和梯度下降，不基于导数的规划器包括 Predictive Sampling。话题含 mpc 与 motor-control。
  - 领域：自动控制 Control
  - 总 star：1781
- [MyoHub/myosuite](https://github.com/MyoHub/myosuite)
  - 说明：用肌肉骨骼模型在 MuJoCo 里做一组运动控制任务，用来训练和比较控制策略。搜索描述写这些环境包在 OpenAI gym API 里。README 写同一个 `env_id` 可以走 Gymnasium 的 CPU 接口、用于大规模 GPU 训练的 mjlab，以及仍在实验中的 MJX 路径。话题含 motor-control。
  - 领域：自动控制 Control
  - 总 star：1306
- [Sguan-ZhouQing/SguanFOC_Library](https://github.com/Sguan-ZhouQing/SguanFOC_Library)
  - 说明：给永磁同步电机做磁场定向控制，把位置环、速度环和电流环收成一套能在单片机上跑的库。搜索描述写它支持有传感器和无传感器，并针对嵌入式平台收过数学运算。README 的版本徽章仍是 3.1.0，平台徽章写 ARM、DSP 和任何 C 语言 MCU。话题含 foc 与 motor-control，所以完整条目放在自动控制；话题含 embedded-systems 与 mcu，嵌入式一节一行带过。
  - 领域：自动控制 Control
  - 总 star：1199

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、SguanFOC（自动控制完整，嵌入式一行）、fetlib（功率器件完整，电力电子一行）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200，文件名都是 `README.md`：`jingyaogong/minimind`、`bve/OpenOSC`、`melihkoray/phosphor`、`elitehomeznoida20-blip/dma-firmware-customization`、`zacharyinserra/deskhub`、`PopaSpinka/PopkaStudio`、`simplexai-labs/linger`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`crosspoint-reader/crosspoint-reader`、`meshtastic/firmware`、`FreeRTOS/FreeRTOS`、`FastLED/FastLED`、`BruceDevices/firmware`、`vllm-project/vllm`、`unclecode/crawl4ai`、`ruvnet/ruflo`、`unslothai/unsloth`、`SlashSci/slashsci`、`SJTU-YONGFU-RESEARCH-GRP/spice_model_benchmark`、`fl4p/fetlib`、`saltyfireball/bad-llc`、`darkfibr/artex-forensics`、`fl4p/batmon-ha`、`Robbyant/lingbot-map-v2`、`inmusic-software/mpc-plugin-builder-sdk`、`jacobvm04/slam-dunk`、`ekrrems/Stereo-inertial-slam`、`google-deepmind/mujoco_mpc`、`Vincentqyw/cv-arxiv-daily`、`MyoHub/myosuite`、`Sguan-ZhouQing/SguanFOC_Library`、`EasyNavigation/StrataSLAM`。`dma-firmware-customization` 的 README 没有 ESP32，身份改写的配置、构建和步骤未写入正文。`artex-forensics` 的漏洞细节未写入正文。`BruceDevices/firmware` 的功能清单和烧录命令未写入正文。`OpenOSC`、`PopkaStudio`、`slam-dunk` 的烧录或运行步骤未写入正文。`llm.asm` 表格后三行未展开。`mobile-agent-testers` 的运行命令未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 16 条，规则命中 1 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 命中：`jingyaogong/minimind`（73657，683；描述含 LLM）。
- 核对：脚本解析出 16 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 16 个，仓库集合和顺序相同，stars today 全部不变。总 star 全部没有增加。有变化的是减少：`Claude-BugHunter` 30121→30118，`superpowers` 330764→330759，`CLI-Anything` 68798→68796，`minimind` 73657→73656，`firecrawl` 213739→213736，`nginx` 34012→34010，`openvino` 13299→13297，`diagram-design` 76184→76181，`last30days-skill` 78199→78197，`stitch-skills` 14842→14838，`app-store-compliance` 9759→9757，`opensre` 17009→17007，`AFFiNE` 80829→80827，`Ghost-Downloader-3` 21948→21943，`autoclip` 19408→19403。`cursor/plugins`（20616，249）两次总 star 一致。正文用第一次解析的数字。今日页面本身有 16 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`elementalsouls/Claude-BugHunter`（30121，1514；技能包，描述写 85 个技能，没有 `llm`，攻击步骤和漏洞分类不写入正文）、`obra/superpowers`（330764，910；代理技能框架，没有 `llm`）、`XiaoYouChR/Ghost-Downloader-3`（21948，815）、`firecrawl/firecrawl`（213739，796；给代理做搜索和抓取，没有 `llm`）、`mvanhorn/last30days-skill`（78199，768；“AI agent skill”，没有 `llm`）、`zhouxiaoka/autoclip`（19408，737；本地 AI 剪辑，描述里的 MCP server 是裸 mcp，没有 `llm`）、`HKUDS/CLI-Anything`（68798，724；把软件做成代理能调用的命令行，没有 `llm`）、`cathrynlavery/diagram-design`（76184，685；图示设计，没有 `llm`）、`google-labs-code/stitch-skills`（14842，571；“coding agents” 与 “Stitch MCP server” 里的裸 mcp 都不计入）、`mjmirza/app-store-compliance`（9759，539；描述末尾 “a skill for AI coding agents” 是空格写法，不等于 `ai-agents`）、`toeverything/AFFiNE`（80829，535）、`Tracer-Cloud/opensre`（17009，319；CI/CD 代理，没有 `llm`）、`cursor/plugins`（20616，249；Cursor 插件规范）、`nginx/nginx`（34012，145）、`openvinotoolkit/openvino`（13299，144；“AI inference” 是弱词，没有 `llm`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-01 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-01 stars:>2`。HTTP 200。`total_count=444`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（397）、`melihkoray/phosphor`（231）、`elitehomeznoida20-blip/dma-firmware-customization`（213）、`zacharyinserra/deskhub`（185）、`PopaSpinka/PopkaStudio`（162）。窗口起点从 2026-10-31 移到 2026-11-01。昨日同页是 dma（213）、phosphor（198）、Flashduck（192）、deskhub（183）、OpenOSC（163）。Flashduck 的 `created_at` 是 `2026-10-31T05:10:09Z`，落在新窗口外，不猜 star。今日前 5 换成 OpenOSC（397，创建于 2026-11-13）排到第一，并新进 PopkaStudio（162，创建于 2026-11-05）。dma 的总 star 仍是 213，phosphor 是 231，deskhub 是 185。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`dma-firmware-customization` 的话题含 `esp32`，README 全文没有 ESP32。`phosphor` 的话题 `esp32-s3` 按词边界计入 esp32。`deskhub` 话题为空，靠描述里的 ESP32。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（4183，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-01 stars:>2`。HTTP 200。`total_count=2580`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 27。正文保留 `simplexai-labs/linger`（5593）、`alesha-pro/llm.asm`（4183）、`nexu-io/opengame`（4101）、`pierridotite/mobile-agent-testers`（2939）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日 linger 的搜索总 star 是 5425，本次是 5593；昨日 llm.asm 是 3683，本次是 4183；昨日 opengame 是 3521，本次是 4101。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`mobile-agent-testers` 是本次新进前 5 的第 4 条命中。昨日的 pinky 不在本次前 5，不猜 star。`opengame` 的搜索描述写 100 个以上游戏和 20 个以上代理，README 写 25 个模板和 22 个代理。`llm.asm` 的搜索描述仍写 12 KB、22 KB、32 KB，README 表格前三行现在是 15,064 B、27,164 B、33,872 B。昨日报告记录的第二行是 25,404 B，第三行仍是 33,872 B；表格从五行变成六行。
  - 未命中：`sarpstar/cinecode`（总 star 3283；描述是 “an AI coding agent writes the script”，空格写法不等于 `ai-agents`，也没有 `llm`）。它排在 opengame（4101）和 mobile-agent-testers（2939）之间。昨日搜索是 3252。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-01 stars:>2`。HTTP 200。`total_count=4`，返回 4，规则保留 1，未命中 3。剩余配额 25。4 条就是全部结果，不是接口少给。规则留下的 `SlashSci/slashsci`（4）经人工剔除后，正文无新项目。未命中按总 star 是 `scarlet763/fake-sick-script-hub`（176）、`EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP`（4）、`SicoKaleb/SicoAutoTerms`（3）。`slashsci` 与 `SICIP` 同为 4 星，脚本把命中和未命中分成两份列表，没有保存这两条 4 星在接口里的先后，本次不补查、不猜测。`fake-sick-script-hub` 是 176 星，排在这两条 4 星之前。
  - 人工剔除：`SlashSci/slashsci`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。
  - 名称词边界未命中：`fake-sick-script-hub`（176；名称 `fake-sick` 不等于 `sic`，搜索描述是重复的 “Fake Sick Script”，与碳化硅无关）、`DOKKHO-E_Commerce-Porject-SICIP`（4；名称 `SICIP` 不等于 `sic`，搜索描述为空）、`SicoAutoTerms`（3；`Sico` 不等于 `sic`，描述与碳化硅无关）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-01 stars:>2`。HTTP 200。`total_count=79`，返回 5，规则保留 2，未命中 3。剩余配额 23。规则留下的 `bad-llc` 和 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页是 `saltyfireball/bad-llc`（113）、`gibletto/mvc2-naomi-dc`（104）、`Statecraft-Labs/isometric-cities`（92）、`darkfibr/artex-forensics`（80）、`gibletto/cvs2-naomi-dc`（62）。`bad-llc` 昨日搜索是 109，本次是 113。`artex-forensics` 昨日搜索是 80，本次仍是 80。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。
  - 人工剔除：`saltyfireball/bad-llc`（总 star 113）。仓库名里的 `llc` 和描述里的 `bad.llc` 是网站域名，README 写这是 Bad Omen 的落地页，托管在 Cloudflare Pages，不是谐振变换器 LLC。正文不收。`darkfibr/artex-forensics`（总 star 80）。搜索描述末尾是 “Blackfish Security LLC”，README 标题也是这个公司名，不是谐振变换器。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不因 README 里出现的 LLM 跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`gibletto/mvc2-naomi-dc`（104）与 `gibletto/cvs2-naomi-dc`（62）的名称都是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（92；描述里的 DC 是华盛顿特区，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。分类按词边界没有计入。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-01 stars:>2`。HTTP 200。`total_count=116`，返回 5，规则保留 4，未命中 1。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（560）、`jacobvm04/slam-dunk`（168）、`ekrrems/Stereo-inertial-slam`（98）。`lingbot-map-v2` 创建于 2026-11-26，本次新进前 5，并排到第一。`slam-dunk` 昨日搜索是 167，本次是 168。`Stereo-inertial-slam` 昨日搜索是 98，本次仍是 98。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（560）、`mpc-plugin-builder-sdk`（260）、`slam-dunk`（168）、`StrataSLAM`（104）、`Stereo-inertial-slam`（98）。
  - 撞名剔除：`inmusic-software/mpc-plugin-builder-sdk`（总 star 260）。名称命中 `mpc`。描述和 README 写明这是给 Akai MPC 独立硬件做乐器和效果插件的 SDK，插件支持要求 MPC OS 3.10.1 或更新，不是模型预测控制，正文不收。README 还写 MPC Sample 要固件 v1.4.0 或更新，只做效果。描述里的 “AI coding agent” 是空格写法，不等于 `ai-agents`。昨日搜索是 258。
  - 名称和 topics 未命中：`EasyNavigation/StrataSLAM`（总 star 104；搜索描述为空，名称 `StrataSLAM` 里 slam 前面是字母，词边界不等于 `slam`）。README 写的是多层 ROS 2 SLAM，徽章是 ROS 2 Jazzy 和 Lyrical，状态 v0.3.1，不参与归类，正文不收。昨日搜索是 103。昨日报告记录的 README 状态是 v0.3.0，本次 README 写的是 v0.3.1。

### C. 领域常青（`pushed:>=2026-11-24 stars:>3`，`sort=stars`，`per_page=5`，`page=4`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-11-24 stars:>3`。HTTP 200。`total_count=1320`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=4`、`per_page=5`，本页是总结果里按总 star 排序后的第 16 到第 20 条。本查询正文：`crosspoint-reader/crosspoint-reader`（9050）、`meshtastic/firmware`（8654）、`FreeRTOS/FreeRTOS`（8025）、`FastLED/FastLED`（7541）、`BruceDevices/firmware`（7483）。`BruceDevices/firmware` 的话题 `esp32-c5`、`esp32-s3` 按词边界计入 esp32。另有 1 条一行来自自动控制常青检索：`Sguan-ZhouQing/SguanFOC_Library`（1199，话题含 embedded-systems 与 mcu）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-11-24 stars:>3`。HTTP 200。`total_count=9500`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `vllm-project/vllm`（97919）、`unclecode/crawl4ai`（88191）、`ruvnet/ruflo`（82704）、`unslothai/unsloth`（80560）。按总 star，本页顺序是 vllm、crawl4ai、career-ops、ruflo、unsloth。`page=4` 是总结果里的第 16 到第 20 条。`vllm` 靠话题 `llm`、`pytorch` 与 `transformer`。`crawl4ai` 靠话题 `llm` 与 `ai-agents`。`ruflo` 靠话题 `ai-agents`。`unsloth` 靠话题 `llm`、`stable-diffusion` 与 `reinforcement-learning`。
  - 未命中：`career-ops-hq/career-ops`（总 star 85775；描述是 “AI job search agent”，空格写法不等于 `ai-agents`，也没有 `llm`）。它排在 crawl4ai（88191）和 ruflo（82704）之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-11-24 stars:>3`。HTTP 200。`total_count=34`，返回 5，规则保留 2，排除清单 1，未命中 2。剩余配额 24。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条。`total_count=34`，本页 5 条不是失败。正文完整条目是 `SJTU-YONGFU-RESEARCH-GRP/spice_model_benchmark`（10）和 `fl4p/fetlib`（9）。本页另外三条是 `w0lfv/SickEaseOverlay`（11）、`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（10）、`StringBuilder777/SICSO`（8）。`spice_model_benchmark` 与 awesome 镜像同为 10 星，脚本把命中和清单排除分成两份列表，没有保存这两条 10 星在接口里的先后，本次不补查、不猜测。`SickEaseOverlay` 是 11 星，排在这两条 10 星之前；`SICSO` 是 8 星，排在 fetlib（9）之后。
  - 清单剔除：`satnamrsm/https-github.com-sickn33-antigravity-awesome-skills`（总 star 10；名称含 awesome，搜索描述为空，脚本已排除）。
  - 名称词边界未命中：`SickEaseOverlay`（11；名称 `Sick` 不等于 `sic`，描述是减轻 3D 晕动的游戏叠层）、`SICSO`（8；名称 `SICSO` 不等于 `sic`，搜索描述是思科实验的拓扑和 Packet Tracer 文件）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-11-24 stars:>3`。HTTP 200。`total_count=389`，返回 5，规则保留 1，未命中 4。剩余配额 22。`page=4` 是总结果里按总 star 排序后的第 16 到第 20 条。正文完整条目是 `fl4p/batmon-ha`（537）。按总 star，本页顺序是 batmon-ha、consul-replicate、dcm4chee-arc-light、3dcitydb、zamba-lxc-toolbox。另有 1 条一行来自功率器件常青检索：`fl4p/fetlib`（9，话题含 power-supply）。它不在本查询前 5。
  - 名称、话题和搜索描述未命中电力电子：`hashicorp/consul-replicate`（525；Consul 的跨 DC 复制，名称和描述里的 DC 不等于 `dc-dc`）、`dcm4che/dcm4chee-arc-light`（508；DICOM 归档，名称里的 dcm 不等于 `dc-dc`）、`3dcitydb/3dcitydb`（490；城市三维数据库，名称里的 3dc 不等于 `dc-dc`）、`bashclub/zamba-lxc-toolbox`（452；Proxmox 容器脚本，描述里的 active directory dc 不等于 `dc-dc`）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-11-24 stars:>3`。HTTP 200。`total_count=245`，返回 5，规则保留 4，排除清单 0，未命中 1。剩余配额 29。正文保留 `google-deepmind/mujoco_mpc`（1781）、`MyoHub/myosuite`（1306）、`Sguan-ZhouQing/SguanFOC_Library`（1199）。按总 star，本页顺序是 cuVSLAM、mujoco_mpc、cv-arxiv-daily、myosuite、SguanFOC。`cv-arxiv-daily` 经人工剔除。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`Vincentqyw/cv-arxiv-daily`（总 star 1523；话题含 slam，搜索描述是 “Automatically Update CV Papers Daily using Github Actions”）。README 首行是 “Updated on 2026.11.30”。这是每日论文清单，脚本的清单规则没有命中名称，人工剔除，正文不收。
  - 名称词边界未命中：`nvidia-isaac/cuVSLAM`（总 star 1935；名称 `cuVSLAM` 里 slam 前面是字母，词边界不等于 `slam`）。搜索描述里的 “SLAM” 是空格写法，不在强特征词里，不参与归类。它排在本页第一。

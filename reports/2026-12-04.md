# GitHub 领域日报 · 2026-12-04

生成时间：2026-12-04 07:31（北京时间）。数据拉取开始于 2026-12-04 07:31:28（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-04（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-11-27 及之后有推送、总 star > 3。轮换页 `page = (当年第 338 天 mod 4) + 1 = 3`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [jingyaogong/minimind](https://github.com/jingyaogong/minimind) 让人用自己的显卡从零训一个大约 64M 的小模型；总 star 75270，24 小时新增 star 512。这是今日热度里唯一命中领域的仓库。
2. [wrong-nebula/forma](https://github.com/wrong-nebula/forma) 用一个纯 Rust 的小程序替代理做三维建模，免得为了布尔运算和预览去拉起无界面的 Blender；总 star 4929，没有 24 小时新增数据。它创建于 2026-12-02，是近 30 天新项目里新出现的命中仓库。
3. [simplexai-labs/linger](https://github.com/simplexai-labs/linger) 在自己的电脑上跑一个私人代理，模型和记忆留在本机；总 star 6000，没有 24 小时新增数据。这是近 30 天新项目里星数最高的命中仓库。

## A. 今日热度

Trending 页面解析到 16 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 1 条。

嵌入式、功率器件、电力电子电源、自动控制在这 16 条里都没有命中。

### AI

- [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
  - 说明：把大模型的训练过程拆到个人显卡上能跑完，用来看懂预训练、微调和对齐。README 写主线最小版本大约 64M，并用 PyTorch 从零实现整条训练链路。同一段注明「2 小时」是监督微调阶段在单张 NVIDIA 3090 上跑完 1 个 epoch 的实测，「3 块钱」是这段时间的租卡费用。搜索描述里的 LLM 计入 AI。
  - 领域：AI
  - 总 star：75270
  - 24 小时新增 star：512

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言有英语、简体中文、俄语、西班牙语和乌克兰语。`vendor/` 里写明 STM32CubeH7 与 LVGL 9.6.0，并写有一个可选的 ESP32-C3 配套，用来做 Wi-Fi 和蓝牙 SCPI；搜索话题没有 esp32。烧录步骤不写入正文。话题含 embedded、stm32 与 firmware。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：857
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和三款小游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；VirusTotal 徽章写的是 v2.0.2，正文另有一节 “New in v2.0.0”。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 esp32 与 esp32-s3。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：261
- [PopaSpinka/PopkaStudio](https://github.com/PopaSpinka/PopkaStudio)
  - 说明：在浏览器里给 ESP32 的表和屏设计界面，预览用的是板子自己的代码编译成的 WebAssembly，按下 Load 才会把刚好包含这些界面的固件写到板子上。搜索描述写的就是在浏览器里设计表盘，并在真表上一次看到结果。README 列出的板子包括 1.75 英寸圆表、7 英寸 ESP32-P4 屏（标成 2.0 新增）、4 英寸方屏、2.06 英寸矩形 AMOLED 表（标成 2.8 新增），以及 1.47 英寸 ESP32-C6 屏；社区板有 3.5 英寸 WT32-SC01 Plus、GUITION 的 4 英寸方屏（标成 2.9 新增）和 1.8 英寸矩形 AMOLED。Windows 支持标成 2.8 新增，语音助手的点阵表情标成 2.7 新增。标成 3.0 新增的有 iPhone 配套应用、自己摆的快捷设置、扫地机界面，以及 2.06 英寸表上不插线的 Load 和 Live。同一段写按下 Load 之后，板子上的固件以每秒 60 帧运行。话题含 embedded、esp32 与 esp32-s3；`embedded-ui` 按词边界计入 embedded。烧录步骤不写入正文。`created_at` 为 `2026-11-05T20:36:25Z`。
  - 领域：嵌入式 Embedded
  - 总 star：201
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机。README 写固件是 ESP-IDF v5.5 加 LVGL，手刷示例路径里写的是 `esp-idf-v5.5.1`；屏是 4.3 英寸 B 款、800×480 电容触摸，只连 2.4 GHz Wi-Fi。Windows 上的配套程序负责把电脑数据送过来，时钟和天气在电脑关机后仍由板子自己显示。README 的目录里还有 Codex、Antigravity、GitHub 贡献图，以及 Plex 或 Jellyfin。描述里的 Claude Code 不是 llm，不跨到 AI。话题为空，靠描述里的 ESP32 计入。烧录步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：196
- [elitehomeznoida20-blip/dma-firmware-customization](https://github.com/elitehomeznoida20-blip/dma-firmware-customization)
  - 说明：仓库自称是一份给安全研究用的硬件混淆指南，对象是 PCIe DMA 固件。搜索描述是 “Hardware Obfuscation Guide: PCIe DMA Firmware Customization for Security Research”，README 标题是 “DMA Firmware Customization Framework for Windows”。正文不写配置、构建和改写步骤。话题含 embedded 与 esp32，仓库名含 firmware，因此归入嵌入式；README 全文没有 ESP32，不把话题里的 esp32 写成这块板的主控。话题里同时有 adc、battery-monitor、hub75、oled 等和这份说明对不上的标签，也有 xilinx-vivado。`created_at` 为 `2026-11-26T21:01:17Z`。
  - 领域：嵌入式 Embedded
  - 总 star：165
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：5534。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，对话不必按次送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡上跑。图注写这个模型的 2-bit 文件是 39 GB；常用专家留在 12 GB 显卡上，有时用到的放在 64 GB 内存，很少用到的放在固态硬盘。速度表的列是笔记本 RTX 4070（8 GB）、RTX 3060（12 GB）和 RTX 5090（32 GB）。Qwen3.8-Flash-Next 这一行，RTX 3060 是 45.5，RTX 5090 是 179，单位是表头写的每秒 token。2026 年 11 月的更新另写 PolyStrata v0.2.20-poly.6 加上 Inkling 2 Mini，8 GB 笔记本显卡最高 53 token/s，12 GB 的 RTX 3060 是 68 token/s，RTX 5090 是 196 token/s。这些数字是 README 的说法，不是本次实测。话题 `local-llm` 按词边界计入 llm。话题里的 mcp 不是本次 AI 关键词，不另计。`created_at` 为 `2026-11-10T03:50:38Z`。
  - 领域：AI
  - 总 star：6000
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编做大模型推理和训练，不靠 C 运行库，让人在没有常规机器学习栈的时候也能把一个小模型跑起来。搜索描述仍写三件东西的体积是 12 KB、22 KB、32 KB，并写全部是纯汇编、零 C。README 表格现在有七行（00 到 06）。和这三件对应的是 01、02、03：Qwen3-0.6B 推理 33,248 B，可启动的裸机系统 39,188 B，Mini-GPT 训练器 33,872 B，这三行的技术栈都写纯 x86-64 NASM。第 00 行是 528 KB 的 EFI。第 04 行的技术栈写的是 NASM 加零 libc 的 C。00 与 04 到 06 不展开。话题含 llm 与 transformer，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：5534
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把已经在用的编程代理接成一个做游戏的工作室，从一个想法走到能玩的小游戏，并带一批可以改的模板。搜索描述写 100 个以上可 remix 的游戏、20 个以上编程代理。README 写的是 25 个内置可玩模板、22 个本地代理，英雄图的替代文字也是这两个数；本次读到的 README 里没有 “100+”。徽章要求 Node.js 22.18 及以上，正文写 CI 钉在 Node.js 26.11.1。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。安装命令不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：5207
- [wrong-nebula/forma](https://github.com/wrong-nebula/forma)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述写 “A 1.2 MB pure-Rust rewrite of headless Blender”。README 标题写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token 和内存数字都是 README 的说法，不是本次实测。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-12-02T18:09:07Z`。
  - 领域：AI
  - 总 star：4929
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个编程代理在 GitHub 的免费运行器上各管一台手机模拟器，并行点开同一个应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个测试员、20 台不同的手机。README 写每个测试员是一个 Claude Code 代理，配一台 iOS 模拟器或 Android 模拟器，并按人设使用应用；公开仓库的运行器不另收费，模型费用在它列出的那些运行里大约是每台手机 0.15 到 0.55 美元。演示应用故意放了 11 个问题，README 写其中一次 4 个测试员找出 9 个，这 4 个的模型费用是 0.87 美元。这些是 README 的数字，不是本次实测。话题含 llm 与 ai-agents。运行命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：3428

### 功率器件 Power Devices

本日无新项目。

返回的 5 条里，2 条规则命中后是文献管理或电商仪表板，另外 3 条名称词边界不等于 `sic`。详见数据源状态。

### 电力电子电源 Power Supply

本日无新项目。

返回的 5 条里，2 条规则命中后是网站域名和公司名后缀，另外 3 条名称或描述里的 dc 不是 `dc-dc`。详见数据源状态。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：一边看视频一边在线重建三维场景，并在长轨迹上把漂移收回来。搜索描述写的是可再巩固的流式三维重建。README 的表把在线流式的 LingBot-Map 2.0 写成 KITTI 17.56 米、VBR 17.01 米、Oxford Spires 6.17 米，对照同表里 V1 的 24.07、31.12、8.25；脚注写这些是技术报告表 2 的序列平均 Sim(3) 对齐绝对轨迹误差，覆盖 11 条 KITTI、7 条 VBR 和 10 条 Oxford Spires。这些是 README 的数字，不是本次实测。许可证徽章是 CC BY-NC 4.0，arXiv 是 2611.36099。话题含 slam。话题 `3d-vision` 不等于 computer-vision，不跨到 AI。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：663
- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、走得很远的视频做定位和建图，用来缩小公开方法和头戴设备自带系统之间的差距。搜索描述写的是野外长轨迹的自我中心 SLAM。README 写标准视觉惯性里程计在 LaMAria 基准上和业界系统有差距，常规离线光束法平差能补上一部分，但停在较强公开提交的水平，仍低于 Aria 的 SLAM。论文链接写的是 alphaxiv 上的 `2611.slam-dunk`。话题为空，靠仓库名 slam 计入。运行命令不写入正文。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：169
- [be2rlab/ACCORD](https://github.com/be2rlab/ACCORD)
  - 说明：只用一个相机和一只惯性测量单元，在线做出带尺度的稠密地图，并靠回环把走重复的地方对齐。搜索描述写的就是这一件事。README 写 OpenVINS 跟踪相机，Depth Anything 3 给关键帧窗口出深度，窗口再按滤波器的点锚到米制尺度，放进位姿图里由回环修正。README 另有一个 ROS 2 Humble 的包装，搜索话题没有 ros2，不因此多算一个领域。话题含 slam。安装和运行命令不写入正文。`created_at` 为 `2026-11-04T15:37:22Z`，落在窗口起点当天。
  - 领域：自动控制 Control
  - 总 star：89
- [Leonhart999/slam-autonav-console](https://github.com/Leonhart999/slam-autonav-console)
  - 说明：在浏览器里看激光雷达建图、回放数据包，并在仿真里走导航、批量跑和做轨迹评估，免得每次都在终端里拼这些步骤。搜索描述写的是 FAST-LIO2 或 GLIM 建图、Nav2 导航和 evo 评估，环境是 Gazebo 与 ROS 2 Humble。README 徽章也是 ROS 2 Humble，并写 Gazebo Fortress；演示页是一段 230 米仓库建图回放，带实时点云和绝对位姿误差。话题含 ros2 与 slam。安装步骤不写入正文。`created_at` 为 `2026-11-05T19:36:17Z`。
  - 领域：自动控制 Control
  - 总 star：88

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

`page=3`、`per_page=5`，本页是各查询按总 star 排序后的第 11 到第 15 条。

### 嵌入式 Embedded

- [flipperdevices/flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware)
  - 说明：Flipper Zero 的官方固件仓库，给这台便携设备提供可编译、可刷写的系统。话题含 stm32 与 firmware，也标了红外、NFC、RFID 和 sub-GHz。README 把用户文档和开发文档分开，并写明很多想法可以做成外部应用，不必都进固件。文件名是 `ReadMe.md`。
  - 领域：嵌入式 Embedded
  - 总 star：17100
- [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder)
  - 说明：在一块 ESP32 上收齐 Wi-Fi 和蓝牙工具，用来在现场看无线环境。README 的原话是 offensive and defensive tools。话题含 esp32 与 firmware，也含 esp32-c5、esp32-s2，按词边界计入 esp32。这里只记它是什么，不写具体手法。
  - 领域：嵌入式 Embedded
  - 总 star：13327
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制 Control」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13299。
- [esphome/esphome](https://github.com/esphome/esphome)
  - 说明：用一份 YAML 配置 ESP32、ESP8266、BK72xx 和 RP2040，再从家庭自动化系统远程控制它们。搜索描述就是这件事。README 很短，把文档指到 esphome.io。
  - 领域：嵌入式 Embedded
  - 总 star：12236
- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)
  - 说明：给小智 ESP32 语音硬件配后端，让一块板子接上就能对话和控制。搜索描述写的就是这个后端。README 写用 Python、Java 和 Vue 按小智通信协议实现，支持 MQTT+UDP、WebSocket、声纹识别和知识库。话题含 esp32。话题里的 mcp-server 不是本报告的 AI 关键词，搜索描述也没有 llm，不跨到 AI。
  - 领域：嵌入式 Embedded
  - 总 star：11495
- [okalachev/flix](https://github.com/okalachev/flix) — 见下方「自动控制 Control」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：2579。这条来自自动控制常青检索，不在嵌入式本查询前 5。
- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) — 见下方「电力电子电源 Power Supply」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：726。这条来自电力电子常青检索，不在嵌入式本查询前 5。

### AI

- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
  - 说明：在终端里跑的开源编程代理，现在 README 把它收成企业版 Gemini Code Assist 的入口。重要提示写明：免费个人访问以及 Google AI Pro / Ultra 已在 2026-06-18 转到 Antigravity CLI；本仓库面向 Gemini Code Assist Standard / Enterprise，以及 Google Cloud 上的 Code Assist for GitHub，并写明没有按 Gemini 4 及以后的系列调过。话题含 ai-agents。话题里的 mcp-client 与 mcp-server 是裸 mcp，不另计。
  - 领域：AI
  - 总 star：109565
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  - 说明：陪着一本书，用 PyTorch 从零把一个类似 GPT 的模型写出来，让人看见预训练和微调里面实际在做什么。搜索描述写的就是逐步实现一个类似 ChatGPT 的 LLM。README 写这是《Build a Large Language Model (From Scratch)》的官方代码，ISBN 9781633437166。它是这本书的代码仓库，不是公开课清单。话题含 llm 与 pytorch。
  - 领域：AI
  - 总 star：109511
- [pytorch/pytorch](https://github.com/pytorch/pytorch)
  - 说明：用 Python 做带 GPU 加速的张量计算，并用磁带式自动求导搭神经网络。README 就写这两件事，也可以接着用 NumPy、SciPy 和 Cython。名称命中 pytorch。话题里没有 llm。
  - 领域：AI
  - 总 star：105941
- [vllm-project/vllm](https://github.com/vllm-project/vllm)
  - 说明：把大模型推理服务做成高吞吐、省显存的库，让自己部署模型时不必按最坏批次预留显存。README 标题是给所有人的易用、快速、便宜的语言模型服务，并写用 PagedAttention 管理注意力的键值缓存。名称 `vllm` 不等于 llm，描述里的 LLMs 也不等于 llm，靠话题 llm；话题同时有 pytorch 与 transformer。
  - 领域：AI
  - 总 star：98140
- [MRPT/mrpt](https://github.com/MRPT/mrpt) — 见下方「自动控制 Control」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：2178。这条来自自动控制常青检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS) — 见下方「电力电子电源 Power Supply」完整条目。话题含 mosfet，此处不展开。领域：功率器件 Power Devices。总 star：17。

本页没有以功率器件为最贴近领域的完整条目。`libresidfp` 是 Commodore 64 的 SID 声音芯片仿真，话题里的 mosfet 不是功率器件，已剔除。详见数据源状态。

### 电力电子电源 Power Supply

- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)
  - 说明：用 Home Assistant 经 Modbus 看阳光电源逆变器的状态。搜索描述列出 SH*RT、SHx.RS、SH*K 和 SxT 这几系列。README 在 2026-11-07 的说明里写，用来替换这套 YAML 的正式集成做在 `proper-ha-integration` 分支，目标仍是 2026 年 12 月；它会保留实体 ID，这样记录、统计和仪表板可以接着用。同一段写现在什么都不用改，这套包会继续维护，直到正式集成对齐现有功能。话题含 inverter，所以完整条目放在电力电子；话题含 modbus，嵌入式一节一行带过。
  - 领域：电力电子电源 Power Supply
  - 总 star：726
- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS)
  - 说明：给 Home Assistant 主机和一台有线调制解调器做一套 12 V 磷酸铁锂直流不间断电源，停电时先撑住，电量见底前把主机关干净。搜索描述仍写 2026-05-06 那次停电交付了 4.18 Ah / 53.3 Wh。README 写 2026-09-15 从起始到低压断开测得 2.5331 Ah / 31.821 Wh，并写明 2026 年 9 月以前、包括大约 4.18 Ah 在内的续航数字，说的是已经换掉的电池包和负载。监测板是 XIAO ESP32-C3，固件是 ESPHome V1.20；README 写 Rev 3 电路板从 2026-11-04 起使用，2026-12-02 的主人备注写保险丝座装着 2 A 保险丝，板上预留的理想二极管没有装、用跳线代替。话题含 power-supply，所以完整条目放在电力电子；话题里的 mosfet 是理想二极管，功率器件一节一行带过。搜索话题没有 esp32，不跨到嵌入式。接线不写入正文。这条来自功率器件常青检索，不在电力电子本页前 5。
  - 领域：电力电子电源 Power Supply
  - 总 star：17

### 自动控制 Control

- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：一台自己组装的开源扫地机器人，用二维激光雷达在家里建图并自己走。搜索描述写的就是这台开源扫地机。README 写它用 Raspberry Pi、3D 打印、Home Assistant、Arduino 和 ROS 2，并写明现在还不能装出来，今天只能跑仿真；组装说明要等第一份物料单在真机上核对之后。清单里另有一份标成已有的粗略物料单。话题含 ros2 与 slam，所以完整条目放在自动控制；话题含 esp32，嵌入式一节一行带过。总 star 13299 来自嵌入式常青检索。它不在自动控制本查询的 page 3 前 5。
  - 领域：自动控制 Control
  - 总 star：13299
- [okalachev/flix](https://github.com/okalachev/flix)
  - 说明：从零做一架基于 ESP32 的开源四旋翼，把飞控理论和能飞的固件放在同一个项目里。搜索描述写的就是从零做这架四旋翼。README 写固件大约两千行 Arduino，通信用 MAVLink，Gazebo 里能仿真；1.1 版是 3D 打印的机架，并且写明真的能飞。话题含 flight-controller，所以完整条目放在自动控制；话题含 esp32，嵌入式一节一行带过。README 物料表里的 MOSFET 不在搜索描述和话题里，不跨到功率器件。接线不写入正文。
  - 领域：自动控制 Control
  - 总 star：2579
- [MRPT/mrpt](https://github.com/MRPT/mrpt)
  - 说明：移动机器人编程工具箱，把定位、建图和运动估计收成一套 C++ 库。搜索描述写的就是 Mobile Robot Programming Toolkit。README 写 MRPT 3 把库拆成独立的 colcon 包，公开接口改用 C++17。同一页列出的 ROS 2 平台有 Humble、Jazzy、Kilted、Lyrical 和 Rolling；搜索话题没有 ros2，不因此多算一个领域。话题含 slam，所以完整条目放在自动控制；话题含 computer-vision，AI 一节一行带过。
  - 领域：自动控制 Control
  - 总 star：2178
- [ROBOTIS-GIT/turtlebot3](https://github.com/ROBOTIS-GIT/turtlebot3)
  - 说明：TurtleBot3 的软件包仓库，把这台小移动机器人的描述、驱动和相关示例收在一起。搜索描述写的是 ROS packages for Turtlebot3。话题含 slam，也含 ros，不含 ros2。这次读到的 README 列出相关仓库和手册链接，没有写 ROS 2，正文不把它写成 ROS 2。
  - 领域：自动控制 Control
  - 总 star：2116

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、oomwoo（自动控制完整，嵌入式一行）、flix（自动控制完整，嵌入式一行）、Sungrow（电力电子完整，嵌入式一行）、DIY-LiFePO4-UPS（电力电子完整，功率器件一行）、MRPT（自动控制完整，AI 一行）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。文件名是 `ReadMe.md` 的是 `flipperdevices/flipperzero-firmware`，其余都是 `README.md`：`jingyaogong/minimind`、`bve/OpenOSC`、`melihkoray/phosphor`、`PopaSpinka/PopkaStudio`、`zacharyinserra/deskhub`、`elitehomeznoida20-blip/dma-firmware-customization`、`simplexai-labs/linger`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`wrong-nebula/forma`、`pierridotite/mobile-agent-testers`、`google-gemini/gemini-cli`、`rasbt/LLMs-from-scratch`、`pytorch/pytorch`、`vllm-project/vllm`、`justcallmekoko/ESP32Marauder`、`makerspet/oomwoo`、`esphome/esphome`、`xinnan-tech/xiaozhi-esp32-server`、`SlashSci/slashsci`、`Manas-H13/SIC-Ecommerce-MVK`、`wkcollis1-eng/DIY-LiFePO4-UPS`、`libsidplayfp/libresidfp`、`saltyfireball/bad-llc`、`darkfibr/artex-forensics`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`be2rlab/ACCORD`、`Leonhart999/slam-autonav-console`、`okalachev/flix`、`MRPT/mrpt`、`ROBOTIS-GIT/turtlebot3`。`dma-firmware-customization` 的 README 没有 ESP32，身份改写的配置、构建和步骤未写入正文。`artex-forensics` 的漏洞细节未写入正文。`ESP32Marauder` 的具体手法未写入正文。`OpenOSC`、`PopkaStudio`、`deskhub`、`phosphor`、`slam-dunk`、`ACCORD`、`slam-autonav-console`、`lingbot-map-v2`、`mobile-agent-testers`、`opengame`、`forma`、`flix` 的烧录、安装、接线或运行步骤未写入正文。`llm.asm` 的第 00 行和第 04 到 06 行未展开。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 16 条，规则命中 1 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 命中：`jingyaogong/minimind`（75270，512；描述含 LLM）。
- 核对：脚本解析出 16 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 16 个，仓库集合和顺序相同，stars today 全部不变。总 star 有增加的是：`Claude-BugHunter` 34409→34410，`CLI-Anything` 70516→70517，`firecrawl` 216220→216222，`diagram-design` 78552→78554，`app-store-compliance` 10942→10943，`opensre` 18009→18010。`jingyaogong/minimind`（75270，512）两次一致。正文用第一次解析的数字。今日页面本身有 16 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`elementalsouls/Claude-BugHunter`（34409，1418；技能包，描述写 85 个技能、16 个斜杠命令、681 份已披露报告模式和 24 个漏洞类别，并写了企业身份和基础设施方面的矩阵，没有 `llm`，攻击步骤和矩阵内容不写入正文）、`firecrawl/firecrawl`（216220，969；给代理接网页，没有 `llm`）、`obra/superpowers`（332234，906；代理技能框架，没有 `llm`）、`XiaoYouChR/Ghost-Downloader-3`（24239，834）、`cathrynlavery/diagram-design`（78552，761；图示设计，54 种图，没有 `llm`）、`zhouxiaoka/autoclip`（21552，702；本地 AI 剪辑，描述里的 MCP server 是裸 mcp，没有 `llm`）、`mvanhorn/last30days-skill`（80203，687；“AI agent skill”，没有 `llm`）、`HKUDS/CLI-Anything`（70516，588；把软件做成代理能调用的命令行，没有 `llm`）、`google-labs-code/stitch-skills`（16102，493；“coding agents” 与 “Stitch MCP server” 里的裸 mcp 都不计入）、`toeverything/AFFiNE`（82128，448）、`mjmirza/app-store-compliance`（10942，399；描述末尾 “a skill for AI coding agents” 是空格写法，不等于 `ai-agents`）、`Tracer-Cloud/opensre`（18009，366；CI/CD 代理，没有 `llm`）、`cursor/plugins`（21359，287；Cursor 插件规范）、`openvinotoolkit/openvino`（13736，128；“AI inference” 是弱词，没有 `llm`）、`nginx/nginx`（34348，119）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-04 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-04 stars:>2`。HTTP 200。`total_count=444`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（857）、`melihkoray/phosphor`（261）、`PopaSpinka/PopkaStudio`（201）、`zacharyinserra/deskhub`（196）、`elitehomeznoida20-blip/dma-firmware-customization`（165）。窗口起点从 2026-11-03 移到 2026-11-04。这 5 个仓库的 `created_at` 都落在新窗口内。昨日搜索总 star 是 OpenOSC 775、phosphor 260、PopkaStudio 191、deskhub 195、dma 165。今日是 OpenOSC 857、phosphor 261、PopkaStudio 201、deskhub 196、dma 165。PopkaStudio 这次排到 deskhub 前面。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`dma-firmware-customization` 的话题含 `esp32`，README 全文没有 ESP32。`phosphor` 与 `PopkaStudio` 的话题 `esp32-s3` 按词边界计入 esp32。`deskhub` 话题为空，靠描述里的 ESP32。`OpenOSC` 的 README 仍写乌克兰语，并仍写可选 ESP32-C3，搜索话题没有 esp32。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（5534，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-04 stars:>2`。HTTP 200。`total_count=2666`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `simplexai-labs/linger`（6000）、`alesha-pro/llm.asm`（5534）、`nexu-io/opengame`（5207）、`wrong-nebula/forma`（4929）、`pierridotite/mobile-agent-testers`（3428）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。`forma` 的 `created_at` 为 `2026-12-02T18:09:07Z`，昨日不在前 5，本次新进入，排在 opengame 和 mobile-agent-testers 之间。昨日 linger 的搜索总 star 是 5874，本次是 6000；昨日 llm.asm 是 4959，本次是 5534；昨日 opengame 是 4924，本次是 5207；昨日 mobile-agent-testers 是 3210，本次是 3428。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`opengame` 的搜索描述写 100 个以上游戏和 20 个以上代理，README 写 25 个模板和 22 个代理。`forma` 的搜索描述写 1.2 MB，README 标题写大约 1.7 MB 本机和大约 0.8 MB WASM。`llm.asm` 的搜索描述仍写 12 KB、22 KB、32 KB；01、02、03 行仍是 33,248 B、39,188 B、33,872 B。昨日 AI 新项目前 5 里的 `sarpstar/cinecode` 本次不在前 5，不猜 star。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-04 stars:>2`。HTTP 200。`total_count=5`，返回 5，规则保留 2，未命中 3。剩余配额 25。5 条就是全部结果，不是接口少给。规则留下的 `SlashSci/slashsci`（4）和 `Manas-H13/SIC-Ecommerce-MVK`（3）经人工剔除后，正文无新项目。未命中按脚本丢弃列表的顺序是 `SicTerm/sicterm`（4）、`EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP`（4）、`SicoKaleb/SicoAutoTerms`（3）。`slashsci`、`sicterm` 与 `SICIP` 同为 4 星，`SIC-Ecommerce-MVK` 与 `SicoAutoTerms` 同为 3 星。脚本把命中和未命中分成两份列表，没有保存这五条在接口里的先后，本次不补查、不猜测。昨日 `sicterm` 的搜索总 star 是 4，本次仍是 4。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`SlashSci/slashsci`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`Manas-H13/SIC-Ecommerce-MVK`（总 star 3；搜索描述为空，名称 `SIC-Ecommerce` 里的 SIC 按词边界命中 `sic`）。README 写的是电商销售分析和推荐仪表板，大约 23 万条订单行、550 个产品和 22 个品类，不是碳化硅器件。`created_at` 为 `2026-12-03T06:07:33Z`。正文不收。
  - 名称词边界未命中：`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）、`DOKKHO-E_Commerce-Porject-SICIP`（4；名称 `SICIP` 不等于 `sic`，搜索描述为空）、`SicoAutoTerms`（3；`Sico` 不等于 `sic`，描述与碳化硅无关，原文不引用）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-04 stars:>2`。HTTP 200。`total_count=84`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 23。规则留下的 `bad-llc` 和 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页是 `saltyfireball/bad-llc`（113）、`gibletto/mvc2-naomi-dc`（106）、`Statecraft-Labs/isometric-cities`（93）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（83）、`darkfibr/artex-forensics`（80）。`bad-llc` 昨日搜索是 113，本次仍是 113。`artex-forensics` 昨日搜索是 80，本次仍是 80。`mvc2-naomi-dc` 昨日是 105，本次是 106。`lumix-s5-all-in-one` 昨日是 79，本次是 83。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`saltyfireball/bad-llc`（总 star 113）。仓库名里的 `llc` 和描述里的 `bad.llc` 是网站域名，README 写这是 Bad Omen 的落地页，托管在 Cloudflare Pages，不是谐振变换器 LLC。正文不收。`darkfibr/artex-forensics`（总 star 80）。搜索描述末尾是 “Blackfish Security LLC”，README 标题是 “ARTEX Forensics — Blackfish Security LLC”，不是谐振变换器。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不因 README 里出现的字样跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`gibletto/mvc2-naomi-dc`（106）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（93；描述里的 DC 是城市示例，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（83；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-04 stars:>2`。HTTP 200。`total_count=118`，返回 5，规则保留 4，未命中 1。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（663）、`jacobvm04/slam-dunk`（169）、`be2rlab/ACCORD`（89）、`Leonhart999/slam-autonav-console`（88）。`lingbot-map-v2` 昨日搜索是 637，本次是 663。`slam-dunk` 昨日搜索是 168，本次是 169。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（663）、`slam-dunk`（169）、`melodee-sample`（98）、`ACCORD`（89）、`slam-autonav-console`（88）。窗口起点从 2026-11-03 移到 2026-11-04。`ACCORD` 的 `created_at` 为 `2026-11-04T15:37:22Z`，落在窗口起点当天。昨日同页的 `inmusic-software/mpc-plugin-builder-sdk` 创建于 2026-11-03，落在新窗口外，本次不返回，不猜 star。昨日的 `EasyNavigation/StrataSLAM` 不在本次前 5，不猜 star。
  - 名称和 topics 未命中：`keremimo/melodee-sample`（总 star 98；搜索描述写 “Melodee groovebox for the Akai MPC Sample”，描述里的 Akai MPC 不是强特征词，名称和话题也没有 `mpc`）。正文不收。昨日搜索是 97。

### C. 领域常青（`pushed:>=2026-11-27 stars:>3`，`sort=stars`，`per_page=5`，`page=3`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-11-27 stars:>3`。HTTP 200。`total_count=1378`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=3`、`per_page=5`，本页是总结果里按总 star 排序后的第 11 到第 15 条。本查询正文：`flipperdevices/flipperzero-firmware`（17100）、`justcallmekoko/ESP32Marauder`（13327）、`esphome/esphome`（12236）、`xinnan-tech/xiaozhi-esp32-server`（11495）。`makerspet/oomwoo`（13299）更贴近自动控制，本节一行带过。`flipperzero-firmware` 的文件名是 `ReadMe.md`。`xiaozhi-esp32-server` 的话题 `mcp-server` 不是 AI 关键词。另有两行来自别的领域检索，不在本查询前 5：`okalachev/flix`（2579，话题含 esp32）、Sungrow 逆变器集成（726，话题含 modbus）。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-11-27 stars:>3`。HTTP 200。`total_count=9803`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `google-gemini/gemini-cli`（109565）、`rasbt/LLMs-from-scratch`（109511）、`pytorch/pytorch`（105941）、`vllm-project/vllm`（98140）。按总 star，本页顺序是 open-design、gemini-cli、LLMs-from-scratch、pytorch、vllm。`page=3` 是总结果里的第 11 到第 15 条。`gemini-cli` 靠话题 `ai-agents`。`LLMs-from-scratch` 靠话题 `llm` 与 `pytorch`。`pytorch` 靠仓库名。`vllm` 靠话题 `llm`，名称和描述里的 LLMs 不等于 llm。另有 1 条一行来自自动控制常青检索：`MRPT/mrpt`（2178，话题含 computer-vision）。它不在本查询前 5。
  - 未命中：`nexu-io/open-design`（总 star 110881；描述是 “AI agents”，空格写法不等于 `ai-agents`，也没有 `llm`）。它的总 star 高于本页其余四条，排在本页最前。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-11-27 stars:>3`。HTTP 200。`total_count=32`，返回 5，规则保留 2，排除清单 0，未命中 3。剩余配额 24。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。`total_count=32`，本页 5 条不是失败。按总 star，本页顺序是 `wkcollis1-eng/DIY-LiFePO4-UPS`（17）、`libsidplayfp/libresidfp`（16）、`ducroo/SICTIC-AI`（14）、`SickGear/SickGear.Docker`（13）、`linuxserver/docker-sickgear`（12）。规则留下的两条里，`libresidfp` 人工剔除，`DIY-LiFePO4-UPS` 更贴近电力电子，本节只留一行。
  - 人工剔除：`libsidplayfp/libresidfp`（总 star 16；话题含 `mosfet`，搜索描述是 “Cycle exact SID emulation”）。README 写的是 Commodore 64 的 6581 与 8580 SID 声音芯片仿真，不是功率 MOSFET。正文不收。
  - 名称词边界未命中：`SICTIC-AI`（14；名称 `SICTIC` 不等于 `sic`，描述是瑞士商业天使俱乐部 SICTIC 的引擎）、`SickGear.Docker`（13；名称 `SickGear` 不等于 `sic`，描述是 SickGear 的容器）、`docker-sickgear`（12；名称 `sickgear` 不等于 `sic`，搜索描述为空）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-11-27 stars:>3`。HTTP 200。`total_count=413`，返回 5，规则保留 1，未命中 4。剩余配额 22。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。本查询的完整条目是 `mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（726）。另有 1 条完整条目来自功率器件常青检索：`wkcollis1-eng/DIY-LiFePO4-UPS`（17，话题含 power-supply 与 mosfet）。它不在本查询本页。按总 star，本查询本页顺序是 `dcs-liberation/dcs_liberation`（806）、`decred/dcrd`（777）、`dcnetio/web-dc-api`（749）、`Sungrow`（726）、`hackthedev/dcts-shipping`（645）。
  - 名称、话题和搜索描述未命中电力电子：`dcs-liberation/dcs_liberation`（806；名称里的 dcs 不等于 `dc-dc`，描述是 DCS World 的动态战役）、`decred/dcrd`（777；名称里的 dcrd 不等于 `dc-dc`，描述是 Decred 的守护进程）、`dcnetio/web-dc-api`（749；名称里的 dc 不等于 `dc-dc`，描述是去中心化 Web 开发 SDK）、`hackthedev/dcts-shipping`（645；名称里的 dcts 不等于 `dc-dc`，描述是一个自托管软件项目）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-11-27 stars:>3`。HTTP 200。`total_count=257`，返回 5，规则保留 3，排除清单 2，未命中 0。剩余配额 29。正文保留 `okalachev/flix`（2579）、`MRPT/mrpt`（2178）、`ROBOTIS-GIT/turtlebot3`（2116）。按总 star，本页顺序是 awesome-robotics-libraries、flix、mrpt、awesome-NeRF-and-3DGS-SLAM、turtlebot3。`page=3` 是总结果里的第 11 到第 15 条。`flix` 在嵌入式一行，`mrpt` 在 AI 一行。另有 1 条完整条目来自嵌入式常青检索：`makerspet/oomwoo`（13299，话题含 ros2 与 slam）。它不在本查询前 5。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 清单类排除：`jslee02/awesome-robotics-libraries`（总 star 3129；话题含 slam，描述写 curated list）。`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM`（总 star 2167；话题含 slam，名称含 awesome，描述写 comprehensive list）。脚本已按 awesome 合集排除，正文不收。

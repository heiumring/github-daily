# GitHub 领域日报 · 2026-12-02

生成时间：2026-12-02 07:33（北京时间）。数据拉取开始于 2026-12-02 07:33:16（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-02（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-11-25 及之后有推送、总 star > 3。轮换页 `page = (当年第 336 天 mod 4) + 1 = 1`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [jingyaogong/minimind](https://github.com/jingyaogong/minimind) 让人用自己的显卡从零训一个大约 64M 的小模型；总 star 74268，24 小时新增 star 696。这是今日热度里唯一命中领域的仓库。
2. [simplexai-labs/linger](https://github.com/simplexai-labs/linger) 在自己的电脑上跑一个私人代理，模型和记忆留在本机；总 star 5725，没有 24 小时新增数据。这是近 30 天新项目里星数最高的命中仓库。
3. [bve/OpenOSC](https://github.com/bve/OpenOSC) 给 ZT703S 和 ZT706S 手持示波表换上开源固件，同一台仪器做示波器、万用表和信号发生器；总 star 634，没有 24 小时新增数据。这是近 30 天新项目里嵌入式星数最高的命中仓库。

## A. 今日热度

Trending 页面解析到 16 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 1 条。

嵌入式、功率器件、电力电子电源、自动控制在这 16 条里都没有命中。

### AI

- [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
  - 说明：把大模型的训练过程拆到个人显卡上能跑完，用来看懂预训练、微调和对齐。README 写主线最小版本大约 64M，并用 PyTorch 从零实现整条训练链路。同一段注明「2 小时」是监督微调阶段在单张 NVIDIA 3090 上跑完 1 个 epoch 的实测，「3 块钱」是这段时间的租卡费用。搜索描述里的 LLM 计入 AI。
  - 领域：AI
  - 总 star：74268
  - 24 小时新增 star：696

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言有英语、简体中文、俄语和西班牙语。`vendor/` 里写明 STM32CubeH7 与 LVGL 9.6.0，并写有一个可选的 ESP32-C3 配套；搜索话题没有 esp32。烧录步骤不写入正文。话题含 embedded、stm32 与 stm32h7。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：634
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和三款小游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；VirusTotal 徽章写的是 v2.0.2，正文另有一节 “New in v2.0.0”。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 esp32 与 esp32-s3。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：250
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机。README 写固件是 ESP-IDF v5.5 加 LVGL，手刷示例路径里写的是 `esp-idf-v5.5.1`；屏是 4.3 英寸 B 款、800×480 电容触摸，只连 2.4 GHz Wi-Fi。Windows 上的配套程序负责把电脑数据送过来，时钟和天气在电脑关机后仍由板子自己显示。README 的目录里还有 Codex、Antigravity、GitHub 贡献图，以及 Plex 或 Jellyfin。描述里的 Claude Code 不是 llm，不跨到 AI。话题为空，靠描述里的 ESP32 计入。烧录步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：190
- [PopaSpinka/PopkaStudio](https://github.com/PopaSpinka/PopkaStudio)
  - 说明：在浏览器里给 ESP32 的表和屏设计界面，预览用的是板子自己的代码编译成的 WebAssembly，按下 Load 才会把刚好包含这些界面的固件写到板子上。搜索描述写的就是在浏览器里设计表盘，并在真表上一次看到结果。README 列出的板子包括 1.75 英寸圆表、7 英寸 ESP32-P4 屏、4 英寸方屏和 2.06 英寸矩形表，社区板有 3.5 英寸 WT32-SC01 Plus，并把 GUITION 的 4 英寸方屏标成 2.9 新增；Windows 支持标成 2.8 新增，语音助手的点阵表情标成 2.7 新增。同一段写按下 Load 之后，板子上的固件以每秒 60 帧运行。话题含 embedded、esp32 与 esp32-s3。烧录步骤不写入正文。`created_at` 为 `2026-11-05T20:36:25Z`。
  - 领域：嵌入式 Embedded
  - 总 star：178
- [elitehomeznoida20-blip/dma-firmware-customization](https://github.com/elitehomeznoida20-blip/dma-firmware-customization)
  - 说明：仓库自称是一份给安全研究用的硬件混淆指南，对象是 PCIe DMA 固件。搜索描述是 “Hardware Obfuscation Guide: PCIe DMA Firmware Customization for Security Research”，README 标题是 “DMA Firmware Customization Framework for Windows”。正文不写配置、构建和改写步骤。话题含 embedded 与 esp32，仓库名含 firmware，因此归入嵌入式；README 全文没有 ESP32，不把话题里的 esp32 写成这块板的主控。话题里同时有 adc、battery-monitor、hub75、oled 等和这份说明对不上的标签，也有 xilinx-vivado。`created_at` 为 `2026-11-26T21:01:17Z`。
  - 领域：嵌入式 Embedded
  - 总 star：165
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：4580。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，对话不必按次送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡上跑。图注写这个模型的 2-bit 文件是 39 GB；常用专家留在 12 GB 显卡上，有时用到的放在 64 GB 内存，很少用到的放在固态硬盘。速度表里 RTX 3060（12 GB）那一格是 45.5 token/s，同一行 RTX 5090（32 GB）是 179。2026 年 11 月的更新另写 PolyStrata v0.2.20-poly.6 加上 Inkling 2 Mini，8 GB 笔记本显卡最高 53 token/s，12 GB 的 RTX 3060 是 68 token/s，RTX 5090 是 196 token/s。这些数字是 README 的说法，不是本次实测。话题 `local-llm` 按词边界计入 llm。`created_at` 为 `2026-11-10T03:50:38Z`。
  - 领域：AI
  - 总 star：5725
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编做大模型推理和训练，不靠 C 运行库，让人在没有常规机器学习栈的时候也能把一个小模型跑起来。搜索描述写三件东西的体积是 12 KB、22 KB、32 KB，并写全部是纯汇编、零 C。README 表格前三行现在是 15,064 B、27,164 B、33,872 B，分别对应 Qwen3-0.6B 推理、可启动的裸机系统和一个 Mini-GPT 训练器；表格一共六行，第四行的技术栈写的是 NASM 加零 libc 的 C。后三行不展开。话题含 llm 与 transformer，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。README 全文没有 ESP32。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：4580
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把已经在用的编程代理接成一个做游戏的工作室，从一个想法走到能玩的小游戏，并带一批可以改的模板。搜索描述写 100 个以上可 remix 的游戏、20 个以上编程代理。README 写的是 25 个内置可玩模板、22 个本地代理，英雄图的替代文字也是这两个数；本次读到的 README 里没有 “100+”。徽章要求 Node.js 22.18 及以上，正文写 CI 钉在 Node.js 26.11.1。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。安装命令不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：4528
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个编程代理在 GitHub 的免费运行器上各管一台手机模拟器，并行点开同一个应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个测试员、20 台不同的手机。README 写每个测试员是一个 Claude Code 代理，配一台 iOS 模拟器或 Android 模拟器，并按人设使用应用；公开仓库的运行器不另收费，模型费用在它列出的那些运行里大约是每台手机 0.15 到 0.55 美元。演示应用故意放了 11 个问题，README 写其中一次 4 个测试员找出 9 个，这 4 个的模型费用是 0.87 美元。这些是 README 的数字，不是本次实测。话题含 llm 与 ai-agents。运行命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：3013

### 功率器件 Power Devices

本日无新项目。`total_count=5`，5 条全部返回。规则留下的那条是文献工具，话题 `sic` 不是碳化硅。详见数据源状态。

### 电力电子电源 Power Supply

本日无新项目。返回的 5 条里，名称或描述撞上 `llc` 的两条是网站域名和公司后缀，其余三条的 `dc` 也不是 `dc-dc`。详见数据源状态。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：从不断进来的彩色画面里估计相机位姿、内参、深度和置信度，用来做可以一直往前算的在线重建，而不是先把整段视频收齐再算。搜索描述写的是 LingBot-Map 2.0 的可再巩固流式三维重建。README 写本仓库给出的是技术报告里不带 GCR 的那一版，按因果的在线流式训练。同一页的表 2 把序列平均、Sim(3) 对齐后的绝对轨迹误差写成：KITTI 上这一版 17.56 米，上一版 24.07 米；VBR 上 17.01 米对 31.12 米；Oxford Spires 上 6.17 米对 8.25 米。这些是技术报告里的数字，不是本次实测。许可证徽章是 CC BY-NC 4.0，arXiv 徽章写的是 2611.36099。新闻写 2026-11-30 在 Hugging Face Spaces 上线了交互演示。话题含 slam。话题 `3d-vision` 不等于 computer-vision，不跨到 AI。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：603
- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、走得很长的轨迹做一套离线的视觉惯性定位，补上普通流水线在野外会漂的那一块。搜索描述写的是野外长时程的第一人称 SLAM。README 写相机标定漂移和陀螺仪内参是它补上的两件物理现象，并把 LaMAria 训练集的控制点分数从 69.1 提高到 82.4；同一段写测试集上与 Aria 的 SLAM 打平，并在五类里的三类上第一次超过它，UZH-FPV 排行榜上排第二。这些是 README 的数字，不是本次实测。仓库名含 slam。运行命令不写入正文。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：168

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

`page = 1`，每页 5 条，本页是各查询按总 star 排序后的第 1 到第 5 条。没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [ruvnet/RuView](https://github.com/ruvnet/RuView)
  - 说明：用普通 Wi-Fi 的反射看房间里有没有人、人站在哪、呼吸和心率怎么样，而不必装摄像头。搜索描述写的就是把现成的 Wi-Fi 信号变成实时的空间感知、生命体征和存在检测。README 写一块 9 美元的 ESP32 读取房间里的无线电反射，并写预训练编码器在留出的时间三元组上的准确率是 82.3%，高于原始的 66.4%；同一段写较早的 “100% presence” 是在单类录音上测的，已经撤回。这些是 README 的数字，不是本次实测。话题含 esp32 与 firmware。话题里的 mcp 不是本次 AI 关键词，不另计。本次话题没有 awesome。
  - 领域：嵌入式 Embedded
  - 总 star：105793
- [raysan5/raylib](https://github.com/raysan5/raylib)
  - 说明：给写游戏的人一个小的 C 库，用来直接画窗口、处理输入和出声，而不必先搭一整套引擎。搜索描述写的就是一个简单的电子游戏编程库。README 的标题句也是这个意思。话题含 embedded 与 esp32，因此归入嵌入式。话题 `riscv` 不等于 risc-v。
  - 领域：嵌入式 Embedded
  - 总 star：35860
- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
  - 说明：在 ESP32 上做一个能说话的聊天机器人，把语音接到大模型，并用 MCP 去控制别的端。搜索描述写的是基于 MCP 的聊天机器人。README 点名 Qwen 和 DeepSeek，要求 ESP-IDF v6.0.1 或更新，推荐 `release/v6.1`，并写当前矩阵有 171 个变体，ESP32-S31 要 IDF 6.1 或更新。搜索描述和话题没有 llm，不因 README 里的模型名称跨到 AI。话题里的 mcp 不是本次 AI 关键词。安装步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：34079
- [lvgl/lvgl](https://github.com/lvgl/lvgl)
  - 说明：给小屏幕的微控制器和带显示的处理器做界面，用同一套控件画按钮、列表和动画。搜索描述写它是面向小型 MCU 和能做三维的 MPU 的嵌入式界面库。README 写一个典型界面大约只需要 100 kB 内存。这个数字是 README 的说法，不是本次实测。话题含 embedded-ui、esp32、stm32 与 zephyr；`embedded-ui` 按词边界计入 embedded。
  - 领域：嵌入式 Embedded
  - 总 star：25302
- [arendst/Tasmota](https://github.com/arendst/Tasmota)
  - 说明：给 ESP8266 和 ESP32 的插座、灯和传感器换一套本地固件，用网页配置，用 MQTT、HTTP 或定时规则做自动化，而不必把控制交给厂家的云。搜索描述写的就是这套替代固件，并写完全本地控制。README 写它从 ESP8266 起步，现已覆盖 ESP32 的多个型号。README 的协议表里有 Modbus，搜索话题没有 modbus，不另开节。话题含 esp32 与 firmware。
  - 领域：嵌入式 Embedded
  - 总 star：25054
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13286。这条来自自动控制常青检索，不在嵌入式本查询前 5。

### AI

- [huggingface/transformers](https://github.com/huggingface/transformers)
  - 说明：把各类模型的结构定义收成一份，让训练和推理共用同一份实现，而不必每个框架各写一遍。搜索描述写它覆盖文本、视觉、音频和多模态，既能推理也能训练。README 写每个模型只在 PyTorch 里定义一次，训练框架和推理引擎都建在这份定义上。话题含 llm、pytorch 与 transformer。README 里的 “computer vision” 是空格写法，话题没有 computer-vision，不另计。
  - 领域：AI
  - 总 star：169487
- [langgenius/dify](https://github.com/langgenius/dify)
  - 说明：给团队一个做大模型应用的工作台，把流程、检索和代理接到同一处，从原型放到自己的环境里时不必重写一整套。搜索描述写的是在一个协作工作区里搭建代理流程和 RAG 流水线，可以上云、放进 VPC 或自己托管。README 写它是开源的 LLM 应用开发平台。话题含 llm。话题里的 mcp 不是本次 AI 关键词，不另计。
  - 领域：AI
  - 总 star：162241
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)
  - 说明：用节点图把扩散模型的出图、出视频和出声音串起来，在自己的电脑上改每一步，而不必为每条流水线写脚本。搜索描述写它是模块化的扩散模型界面、接口和后端，并称自己是最快的本地推理引擎。README 写它面向要控制每一个模型和每一个参数的视觉工作，并写本地执行会管理显存和内存。话题含 pytorch 与 stable-diffusion；`stable-diffusion` 按词边界计入 diffusion。
  - 领域：AI
  - 总 star：149515
- [Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：19410。这条来自自动控制常青检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本页没有完整条目。`page = 1` 的 5 条都是名称词边界未命中，其中 `microsoft/Sico` 的话题含 llm，但不在 AI 常青前 5，不跨节。详见数据源状态。

### 电力电子电源 Power Supply

- [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms)
  - 说明：在 ESPHome 里读极空电池管理系统的数据，接到家庭自动化里看。搜索描述写的是通过 UART-TTL 或蓝牙监测并控制 JK-BMS。README 开头写的是监测，没有写控制，并写软件版本不低于 6.0 的 JK-BMS 使用这套协议。接线示例里有 ESP32 和 ESP8266，搜索话题没有 esp32，不跨到嵌入式。话题里的 jikong-bms 按词边界计入 bms。话题里还有 heltec-balancer 与 neey-balancer。
  - 领域：电力电子电源 Power Supply
  - 总 star：1059

### 自动控制 Control

- [AtsushiSakai/PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics)
  - 说明：用 Python 把机器人里的定位、建图、路径规划和控制算法做成可以跑的示例，并配一份教材，用来对照公式看代码。搜索描述写的就是机器人算法的示例代码和教材。README 的标题句也是这个意思，目录里有扩展卡尔曼滤波、粒子滤波和栅格地图。这是算法示例加教材，不是公开课清单，正文保留。话题含 slam。
  - 领域：自动控制 Control
  - 总 star：31010
- [Robbyant/lingbot-map](https://github.com/Robbyant/lingbot-map)
  - 说明：用一段不断进来的画面做流式三维重建，在同一个模型里同时处理坐标、几何和长轨迹的漂移。搜索描述写它是 ECCV 2026 最佳论文奖候选，名称是几何上下文变换器。README 写重点是几何上下文变换器，把坐标锚定、稠密几何线索和长程漂移修正放进同一个流式框架，并在开头指向 2.0 的仓库和演示。许可证徽章是 Apache-2.0，arXiv 徽章指向 2604.14141。话题含 slam，所以完整条目放在自动控制；话题含 computer-vision，AI 一节一行带过。
  - 领域：自动控制 Control
  - 总 star：19410
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己打印、自己改的扫地机，用二维激光雷达在家里建图并自己走，控制留在本地。搜索描述写的就是开源扫地机器人。README 写它用树莓派、三维打印、Home Assistant、Arduino 和 ROS 2，并写现在还不能按物料单组装，今天只能跑仿真，组装说明要等第一版物料单在真机上核对之后。话题含 ros2 与 slam，所以完整条目放在自动控制；话题含 esp32，嵌入式一节一行带过。
  - 领域：自动控制 Control
  - 总 star：13286
- [betaflight/betaflight](https://github.com/betaflight/betaflight)
  - 说明：给穿越机、花飞、远航和固定翼的飞控板提供开源固件，让不同机型共用一套飞控软件。搜索描述写的就是开源飞控固件。README 写本仓库是跑在飞控上的固件，并列出 STM32 的 F4、F7、G4、H5、H7，以及实验性的 ESP32。搜索话题没有 stm32 或 esp32，不跨到嵌入式。话题含 flight-controller。构建命令不写入正文。
  - 领域：自动控制 Control
  - 总 star：11853
- [TixiaoShan/LIO-SAM](https://github.com/TixiaoShan/LIO-SAM)
  - 说明：把激光雷达和惯性测量紧紧耦在一起做实时里程计，用平滑和图优化把局部的位姿收成一张地图。搜索描述写的就是紧耦合的激光惯性里程计。README 写系统维持两张因子图，并写可以比实时快最多 10 倍。这个倍数是 README 的说法，不是本次实测。同一页写本仓库是原来的 ROS 1 实现，ROS 2 在 `ros2` 分支。话题含 slam。
  - 领域：自动控制 Control
  - 总 star：4992

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、oomwoo（自动控制完整，嵌入式一行）、lingbot-map（自动控制完整，AI 一行）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200，文件名都是 `README.md`：`jingyaogong/minimind`、`bve/OpenOSC`、`melihkoray/phosphor`、`zacharyinserra/deskhub`、`PopaSpinka/PopkaStudio`、`elitehomeznoida20-blip/dma-firmware-customization`、`simplexai-labs/linger`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`ruvnet/RuView`、`raysan5/raylib`、`78/xiaozhi-esp32`、`lvgl/lvgl`、`arendst/Tasmota`、`huggingface/transformers`、`langgenius/dify`、`Comfy-Org/ComfyUI`、`syssi/esphome-jk-bms`、`AtsushiSakai/PythonRobotics`、`Robbyant/lingbot-map`、`makerspet/oomwoo`、`betaflight/betaflight`、`TixiaoShan/LIO-SAM`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`SlashSci/slashsci`、`saltyfireball/bad-llc`、`darkfibr/artex-forensics`、`inmusic-software/mpc-plugin-builder-sdk`、`EasyNavigation/StrataSLAM`、`Shubhamsaboo/awesome-llm-apps`、`dalathegreat/Battery-Emulator`、`mjbots/moteus`、`pnoker/iot-dc3`、`langflow-ai/langflow`、`microsoft/Sico`。`dma-firmware-customization` 的 README 没有 ESP32，身份改写的配置、构建和步骤未写入正文。`artex-forensics` 的漏洞细节未写入正文。`OpenOSC`、`PopkaStudio`、`deskhub`、`slam-dunk`、`betaflight`、`mobile-agent-testers`、`opengame`、`xiaozhi-esp32` 的烧录、安装或运行步骤未写入正文。`llm.asm` 表格后三行未展开。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 16 条，规则命中 1 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 命中：`jingyaogong/minimind`（74268，696；描述含 LLM）。
- 核对：脚本解析出 16 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 16 个，仓库集合和顺序相同，stars today 全部不变。总 star 有增加的是：`Claude-BugHunter` 31691→31693，`superpowers` 330545→330550，`CLI-Anything` 69406→69409，`minimind` 74268→74271，`firecrawl` 214492→214495，`openvino` 13467→13468，`diagram-design` 77140→77141，`last30days-skill` 78908→78909，`Ghost-Downloader-3` 22685→22686，`autoclip` 20173→20174。`cursor/plugins`（20843，231）、`nginx`（34141，145）、`stitch-skills`（15264，468）、`app-store-compliance`（10181，569）、`opensre`（17312，316）、`AFFiNE`（81284，489）两次总 star 一致。正文用第一次解析的数字。今日页面本身有 16 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`elementalsouls/Claude-BugHunter`（31691，1590；技能包，描述写 85 个技能、16 个斜杠命令、681 份已披露报告模式和 24 个漏洞类别，没有 `llm`，攻击步骤和漏洞分类不写入正文）、`obra/superpowers`（330545，1020；代理技能框架，没有 `llm`）、`cathrynlavery/diagram-design`（77140，893；图示设计，54 种图，没有 `llm`）、`XiaoYouChR/Ghost-Downloader-3`（22685，826）、`firecrawl/firecrawl`（214492，814；给代理做网页知识，没有 `llm`）、`zhouxiaoka/autoclip`（20173，796；本地 AI 剪辑，描述里的 MCP server 是裸 mcp，没有 `llm`）、`mvanhorn/last30days-skill`（78908，754；“AI agent skill”，没有 `llm`）、`HKUDS/CLI-Anything`（69406，617；把软件做成代理能调用的命令行，没有 `llm`）、`mjmirza/app-store-compliance`（10181，569；描述末尾 “a skill for AI coding agents” 是空格写法，不等于 `ai-agents`）、`toeverything/AFFiNE`（81284，489）、`google-labs-code/stitch-skills`（15264，468；“coding agents” 与 “Stitch MCP server” 里的裸 mcp 都不计入）、`Tracer-Cloud/opensre`（17312，316；CI/CD 代理，没有 `llm`）、`cursor/plugins`（20843，231；Cursor 插件规范）、`openvinotoolkit/openvino`（13467，165；“AI inference” 是弱词，没有 `llm`）、`nginx/nginx`（34141，145）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-02 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-02 stars:>2`。HTTP 200。`total_count=443`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（634）、`melihkoray/phosphor`（250）、`zacharyinserra/deskhub`（190）、`PopaSpinka/PopkaStudio`（178）、`elitehomeznoida20-blip/dma-firmware-customization`（165）。窗口起点从 2026-11-01 移到 2026-11-02。昨日同页是 OpenOSC（397）、phosphor（231）、dma（213）、deskhub（185）、PopkaStudio（162）。这 5 个仓库的 `created_at` 都落在新窗口内，前 5 的成员没有换。今日搜索总 star 是 OpenOSC 634、phosphor 250、deskhub 190、PopkaStudio 178、dma 165。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`dma-firmware-customization` 的话题含 `esp32`，README 全文没有 ESP32。`phosphor` 与 `PopkaStudio` 的话题 `esp32-s3` 按词边界计入 esp32。`deskhub` 话题为空，靠描述里的 ESP32。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（4580，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-02 stars:>2`。HTTP 200。`total_count=2643`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 27。正文保留 `simplexai-labs/linger`（5725）、`alesha-pro/llm.asm`（4580）、`nexu-io/opengame`（4528）、`pierridotite/mobile-agent-testers`（3013）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日 linger 的搜索总 star 是 5593，本次是 5725；昨日 llm.asm 是 4183，本次是 4580；昨日 opengame 是 4101，本次是 4528；昨日 mobile-agent-testers 是 2939，本次是 3013。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`opengame` 的搜索描述写 100 个以上游戏和 20 个以上代理，README 写 25 个模板和 22 个代理。`llm.asm` 的搜索描述仍写 12 KB、22 KB、32 KB，README 表格前三行仍是 15,064 B、27,164 B、33,872 B，表格仍是六行。
  - 未命中：`sarpstar/cinecode`（总 star 3302；描述是 “an AI coding agent writes the script”，空格写法不等于 `ai-agents`，也没有 `llm`）。它排在 opengame（4528）和 mobile-agent-testers（3013）之间。昨日搜索是 3283。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-02 stars:>2`。HTTP 200。`total_count=5`，返回 5，规则保留 1，未命中 4。剩余配额 25。5 条就是全部结果，不是接口少给。规则留下的 `SlashSci/slashsci`（4）经人工剔除后，正文无新项目。未命中按脚本丢弃列表的顺序是 `scarlet763/fake-sick-script-hub`（176）、`EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP`（4）、`SicoKaleb/SicoAutoTerms`（3）、`SicTerm/sicterm`（3）。`slashsci` 与 `SICIP` 同为 4 星，脚本把命中和未命中分成两份列表，没有保存这两条 4 星在接口里的先后，本次不补查、不猜测。昨日 `total_count=4`，本次多出来的是 `sicterm`（3）。`fake-sick-script-hub` 是 176 星，排在这些低星仓库之前。
  - 人工剔除：`SlashSci/slashsci`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。
  - 名称词边界未命中：`fake-sick-script-hub`（176；名称 `fake-sick` 不等于 `sic`，搜索描述是重复的 “Fake Sick Script”，与碳化硅无关）、`DOKKHO-E_Commerce-Porject-SICIP`（4；名称 `SICIP` 不等于 `sic`，搜索描述为空）、`SicoAutoTerms`（3；`Sico` 不等于 `sic`，描述与碳化硅无关）、`sicterm`（3；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-02 stars:>2`。HTTP 200。`total_count=81`，返回 5，规则保留 2，未命中 3。剩余配额 23。规则留下的 `bad-llc` 和 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页是 `saltyfireball/bad-llc`（113）、`gibletto/mvc2-naomi-dc`（104）、`Statecraft-Labs/isometric-cities`（93）、`darkfibr/artex-forensics`（80）、`gibletto/cvs2-naomi-dc`（65）。`bad-llc` 昨日搜索是 113，本次仍是 113。`artex-forensics` 昨日搜索是 80，本次仍是 80。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`saltyfireball/bad-llc`（总 star 113）。仓库名里的 `llc` 和描述里的 `bad.llc` 是网站域名，README 写这是 Bad Omen 的落地页，托管在 Cloudflare Pages，不是谐振变换器 LLC。正文不收。`darkfibr/artex-forensics`（总 star 80）。搜索描述末尾是 “Blackfish Security LLC”，不是谐振变换器。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不因 README 里出现的字样跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`gibletto/mvc2-naomi-dc`（104）与 `gibletto/cvs2-naomi-dc`（65）的名称都是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（93；描述里的 DC 是城市示例，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。分类按词边界没有计入。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-02 stars:>2`。HTTP 200。`total_count=118`，返回 5，规则保留 3，未命中 2。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（603）、`jacobvm04/slam-dunk`（168）。`lingbot-map-v2` 昨日搜索是 560，本次是 603。`slam-dunk` 昨日搜索是 168，本次仍是 168。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（603）、`mpc-plugin-builder-sdk`（265）、`slam-dunk`（168）、`StrataSLAM`（105）、`melodee-sample`（95）。窗口起点从 2026-11-01 移到 2026-11-02。昨日的 `Stereo-inertial-slam` 创建于 2026-11-01，落在新窗口外，本次前 5 没有它，不猜 star。
  - 撞名剔除：`inmusic-software/mpc-plugin-builder-sdk`（总 star 265）。名称命中 `mpc`。描述和 README 写明这是给 Akai MPC 独立硬件做乐器和效果插件的 SDK，插件支持要求 MPC OS 3.10.1 或更新，不是模型预测控制，正文不收。README 还写 MPC Sample 要固件 v1.4.0 或更新，只做效果。描述里的 “AI coding agent” 是空格写法，不等于 `ai-agents`。昨日搜索是 260。
  - 名称和 topics 未命中：`EasyNavigation/StrataSLAM`（总 star 105；搜索描述为空，名称 `StrataSLAM` 里 slam 前面是字母，词边界不等于 `slam`）。README 写的是多层 ROS 2 SLAM，徽章是 ROS 2 Jazzy 和 Lyrical，状态仍是 v0.3.1，不参与归类，正文不收。昨日搜索是 104。`keremimo/melodee-sample`（总 star 95；搜索描述写 “Melodee groovebox for the Akai MPC Sample”，描述里的 Akai MPC 不是强特征词，名称和话题也没有 `mpc`）。正文不收。

### C. 领域常青（`pushed:>=2026-11-25 stars:>3`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-11-25 stars:>3`。HTTP 200。`total_count=1340`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=1`、`per_page=5`，本页是总结果里按总 star 排序后的第 1 到第 5 条。本查询正文：`ruvnet/RuView`（105793）、`raysan5/raylib`（35860）、`78/xiaozhi-esp32`（34079）、`lvgl/lvgl`（25302）、`arendst/Tasmota`（25054）。`RuView` 本次话题没有 awesome，话题里的 mcp 不另计。`raylib` 的话题 `riscv` 不等于 risc-v。`xiaozhi-esp32` 的 README 点名 Qwen 与 DeepSeek，搜索没有 llm，不跨到 AI。`Tasmota` 的 README 写了 Modbus，搜索话题没有 modbus，不另开节。另有 1 条一行来自自动控制常青检索：`makerspet/oomwoo`（13286，话题含 esp32）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-11-25 stars:>3`。HTTP 200。`total_count=9636`，返回 5，规则保留 3，未命中 1，排除清单 1。剩余配额 26。正文保留 `huggingface/transformers`（169487）、`langgenius/dify`（162241）、`Comfy-Org/ComfyUI`（149515）。按总 star，本页顺序是 transformers、dify、langflow、ComfyUI、awesome-llm-apps。`page=1` 是总结果里的第 1 到第 5 条。`transformers` 靠话题 `llm`、`pytorch` 与 `transformer`。`dify` 靠话题 `llm`。`ComfyUI` 靠话题 `pytorch` 与 `stable-diffusion`。另有 1 条一行来自自动控制常青检索：`Robbyant/lingbot-map`（19410，话题含 computer-vision）。它不在本查询前 5。
  - 未命中：`langflow-ai/langflow`（总 star 157058；描述是 “AI-powered agents”，不等于 `ai-agents`，也没有 `llm`）。它排在 dify（162241）和 ComfyUI（149515）之间。
  - 清单剔除：`Shubhamsaboo/awesome-llm-apps`（总 star 146512；名称含 awesome，搜索描述是 “100+ AI Agents, Agent Skills and RAG Apps”，脚本已按 awesome 排除）。它排在本页最后。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-11-25 stars:>3`。HTTP 200。`total_count=35`，返回 5，规则保留 0，排除清单 0，未命中 5。剩余配额 24。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条。`total_count=35`，本页 5 条不是失败。5 条全部因名称词边界未计入，正文无完整条目。按总 star，本页顺序是 `SickChill/sickchill`（2451）、`source-academy/sicp`（1025）、`SickGear/SickGear`（808）、`microsoft/Sico`（284）、`siconos/siconos`（189）。
  - 名称词边界未命中：`sickchill`（2451；名称 `Sick` 不等于 `sic`，描述是 “Less rage, more chill.”）、`sicp`（1025；名称 `sicp` 不等于 `sic`，描述是 SICP 教材的源文件）、`SickGear`（808；名称 `Sick` 不等于 `sic`，描述是电视剧自动化）、`Sico`（284；名称 `Sico` 不等于 `sic`，描述是数字工人平台。话题含 `llm`，但不在 AI 常青前 5，不跨节）、`siconos`（189；名称 `siconos` 不等于 `sic`，描述是非光滑动力系统的仿真框架）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-11-25 stars:>3`。HTTP 200。`total_count=388`，返回 5，规则保留 1，未命中 4。剩余配额 22。`page=1` 是总结果里按总 star 排序后的第 1 到第 5 条。正文完整条目是 `syssi/esphome-jk-bms`（1059）。按总 star，本页顺序是 Battery-Emulator、dcgm-exporter、moteus、iot-dc3、esphome-jk-bms。
  - 名称、话题和搜索描述未命中电力电子：`dalathegreat/Battery-Emulator`（3058；搜索描述写 “solar inverters”，复数不等于 `inverter`。README 里出现单数 “home inverter”，搜索描述和话题没有这个词，不按 README 重新归类）、`NVIDIA/dcgm-exporter`（1947；名称里的 dcgm 不等于 `dc-dc`，描述是 NVIDIA 的 Prometheus 遥测）、`mjbots/moteus`（1405；描述是 “Brushless DC motor controller”，空格写法不等于 `motor-control`，名称里的 DC 也不等于 `dc-dc`）、`pnoker/iot-dc3`（1266；名称 `dc3` 不等于 `dc-dc`。话题含 `modbus` 与 `ai-agents`，但不在嵌入式和 AI 常青前 5，不跨节）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-11-25 stars:>3`。HTTP 200。`total_count=251`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。正文保留 `AtsushiSakai/PythonRobotics`（31010）、`Robbyant/lingbot-map`（19410）、`makerspet/oomwoo`（13286）、`betaflight/betaflight`（11853）、`TixiaoShan/LIO-SAM`（4992）。`lingbot-map` 同时命中 AI 的 computer-vision，完整条目在这里。`oomwoo` 同时命中嵌入式的 esp32，完整条目在这里。`betaflight` 的 README 写了 STM32 和实验性 ESP32，搜索话题没有这些词，不跨到嵌入式。`LIO-SAM` 的 README 写本仓库是 ROS 1，ROS 2 在 `ros2` 分支。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。

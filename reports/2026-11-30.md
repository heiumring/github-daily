# GitHub 领域日报 · 2026-11-30

生成时间：2026-11-30 07:34（北京时间）。数据拉取开始于 2026-11-30 07:34:02（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-10-31（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-11-23 及之后有推送、总 star > 3。轮换页 `page = (当年第 334 天 mod 4) + 1 = 3`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [jingyaogong/minimind](https://github.com/jingyaogong/minimind) 让人用自己的显卡从零训一个大约 64M 的小模型；总 star 72959，24 小时新增 star 355。这是今日热度里唯一命中领域的仓库。
2. [simplexai-labs/linger](https://github.com/simplexai-labs/linger) 在自己的电脑上跑一个私人代理，模型和记忆留在本机；创建于 2026-11-10，总 star 5425，没有 24 小时新增数据。这是近 30 天新项目里星数最高的命中仓库。
3. [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) 给编程代理一条命令，去读和搜索它自己打不开的网站；总 star 115908，没有 24 小时新增数据。这是本页常青里计入正文的星数最高的仓库。

## A. 今日热度

Trending 页面解析到 16 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 1 条。

嵌入式、功率器件、电力电子电源、自动控制在这 16 条里都没有命中。

### AI

- [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
  - 说明：把大模型的训练过程拆到个人显卡上能跑完，用来看懂预训练、微调和对齐。README 写主线最小版本大约 64M，并用 PyTorch 从零实现整条训练链路。同一段注明「2 小时」是监督微调阶段在单张 NVIDIA 3090 上跑完 1 个 epoch 的实测，「3 块钱」是这段时间的租卡费用。搜索描述里的 LLM 计入 AI。
  - 领域：AI
  - 总 star：72959
  - 24 小时新增 star：355

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [elitehomeznoida20-blip/dma-firmware-customization](https://github.com/elitehomeznoida20-blip/dma-firmware-customization)
  - 说明：仓库自称是一份给 PCIe DMA 板改写固件身份、让主机把它认成别的设备的说明。README 标题是 “DMA Firmware Customization Framework for Windows”，点名的板子是 LambdaConcept 的 PCIe Screamer Squirrel，芯片是 Xilinx Artix-7。这是在总线上隐瞒设备身份，正文不写配置、构建和改写步骤。话题含 embedded 与 esp32，仓库名含 firmware，因此归入嵌入式；README 全文没有 ESP32，不把话题里的 esp32 写成这块板的主控。话题里同时有 adc、battery-monitor、hub75、oled 等和这份说明对不上的标签，也有 xilinx-vivado。`created_at` 为 `2026-11-26T21:01:17Z`。
  - 领域：嵌入式 Embedded
  - 总 star：213
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；VirusTotal 徽章写的是 v2.0.2，正文另有一节 “New in v2.0.0”。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 esp32 与 esp32-s3。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：198
- [FlashCat-Jordan/Flashduck](https://github.com/FlashCat-Jordan/Flashduck)
  - 说明：一只六舵机的桌面机器鸭，让模型在运行时直接写六个关节的角度，而不是只播放写死的动作。README 写明同一套 ESP32-S3 硬件二选一刷语音版或 DuckClaw，不能同时跑，刷一套会覆盖另一套；ESP-IDF 6.0.1 起，小白用闪猫 1 号套件大约 30 分钟能拼起来。搜索描述和话题都没有 llm，话题里的 esp32-s3 按词边界计入 esp32，不跨到 AI。`created_at` 为 `2026-10-31T05:10:09Z`。
  - 领域：嵌入式 Embedded
  - 总 star：192
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机。README 写固件是 ESP-IDF v5.5 加 LVGL，手刷示例路径里写的是 `esp-idf-v5.5.1`；屏是 4.3 英寸 B 款、800×480 电容触摸，只连 2.4 GHz Wi-Fi。Windows 上的配套程序负责把电脑数据送过来，时钟和天气在电脑关机后仍由板子自己显示。README 的页面表里还有 Codex 用量、计时器、GitHub 贡献图，以及 Plex 或 Jellyfin。描述里的 Claude Code 不是 llm，不跨到 AI。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：183
- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。依赖写明 STM32CubeH7 与 LVGL 9.6.0，用 PlatformIO 构建。话题含 embedded、stm32 与 stm32h7。烧录步骤不写入正文。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：163
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：3683。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，对话不必按次送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡加 64 GB 内存上跑。图注写这个模型的 2-bit 文件是 39 GB；速度表里 RTX 3060（12 GB）那一格是 45.5 token/s。这些数字是 README 的说法，不是本次实测。话题 `local-llm` 按词边界计入 llm。`created_at` 为 `2026-11-10T03:50:38Z`。
  - 领域：AI
  - 总 star：5425
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编做大模型推理和训练，不靠 C 运行库，让人在没有常规机器学习栈的时候也能把一个小模型跑起来。搜索描述写三件东西的体积是 12 KB、22 KB、32 KB，并写全部是纯汇编、零 C。README 表格前三行现在是 15,064 B、25,404 B、33,872 B，分别对应 Qwen3-0.6B 推理、可启动的裸机系统和一个 Mini-GPT 训练器；表格一共五行，第四行的技术栈写的是 NASM 加零 libc 的 C。后两行不展开。话题含 llm 与 transformer，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。README 全文没有 ESP32。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：3683
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把已经在用的编程代理接成一个做游戏的工作室，从一个想法走到能玩的小游戏，并带一批可以改的模板。搜索描述写 100 个以上可 remix 的游戏、20 个以上编程代理。README 写的是 25 个内置可玩模板、22 个本地代理，英雄图的替代文字也是这两个数；本次读到的 README 里没有 “100+”。徽章要求 Node.js 22.18 及以上，正文写 CI 钉在 Node.js 26.11.1。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：3521

### 功率器件 Power Devices

本日无新项目。`total_count=3`，3 条全部返回。规则留下的那条是文献工具，话题 `sic` 不是碳化硅。详见数据源状态。

### 电力电子电源 Power Supply

本日无新项目。规则留下的两条，一条是域名 `bad.llc`，一条描述末尾是公司名 Blackfish Security LLC，都不是谐振变换器。详见数据源状态。

### 自动控制 Control

- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、野外长轨迹的视觉惯性里程计补上相机标定漂移和陀螺仪内参。README 写一套常规的离线光束法平差能缩小和行业系统的差距，但会停在公开提交的水平；把这两项物理现象放进同一条流水线后，LaMAria 训练集的控制点分数从 69.1 到 82.4。它在 LaMAria 测试集上与 Aria 的 SLAM 打平，并在五个类别里的三个上第一次超过 Aria，UZH-FPV 排行榜上排第二。仓库名里的 slam 计入自动控制。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：167
- [ekrrems/Stereo-inertial-slam](https://github.com/ekrrems/Stereo-inertial-slam)
  - 说明：用双目相机和 IMU 从零写一套视觉惯性 SLAM，同时出稀疏地图和稠密地图，并拿公开路测轨迹对一下误差。README 标题是 RigVis，实现是 C++17（Eigen、OpenCV、Ceres），IMU 融合用误差状态卡尔曼滤波。它在 KITTI 里程计序列 00（4544 帧，3.7 km）上写的相对平移误差是 1.20%，相对旋转是 0.50°/100 m，绝对轨迹误差均方根 2.81 m；同一张表引用的 ORB-SLAM2 双目论文数字是 0.70%、0.25°/100 m 和 1.3 m。仓库名里的 slam 计入自动控制。搜索描述没有这些数字。`created_at` 为 `2026-11-01T17:38:10Z`。
  - 领域：自动控制 Control
  - 总 star：98

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

`page=3`、`per_page=5`，本页是各查询按总 star 排序后的第 11 到第 15 条。

### 嵌入式 Embedded

- [flipperdevices/flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware)
  - 说明：Flipper Zero 的官方固件。搜索描述写的就是这份固件源码。话题含 stm32、firmware，以及 infrared、nfc、rfid、subghz、ble、onewire。文件名是 `ReadMe.md`。
  - 领域：嵌入式 Embedded
  - 总 star：17046
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13266。
- [esphome/esphome](https://github.com/esphome/esphome)
  - 说明：用一份配置文件去控制 ESP32、ESP8266、BK72xx 和 RP2040，再接到家庭自动化系统上远程操作。这是搜索描述里的原话。README 正文几乎只有标志和文档网站的链接，并带 Open Home Foundation 的徽章。话题含 esp32。
  - 领域：嵌入式 Embedded
  - 总 star：12206
- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)
  - 说明：给小智 ESP32 设备配的后端，用来尽快搭起一台能对话的设备控制服务器。搜索描述写的就是这件事。README 写它按小智通信协议用 Python、Java 和 Vue 实现，支持 MQTT+UDP 和 Websocket，并由华南理工大学刘思源教授团队主导。README 后文出现大模型，搜索描述和话题没有 llm；话题里的 mcp-server 不是本次 AI 关键词，不跨到 AI。
  - 领域：嵌入式 Embedded
  - 总 star：11454
- [francescopace/espectre](https://github.com/francescopace/espectre)
  - 说明：把一块 ESP32 变成屋里的 Wi-Fi 动作传感器。人走过时会改变无线电的传播，它读这些变化并报出动作，不必另装摄像头、麦克风或雷达。搜索描述写的是面向 ESP32 的 Wi-Fi 动作感知平台。README 写支持 ESP32-C6、C5、C3、S3、S2 和初代 ESP32，一块板覆盖一个区域。它报的是无线电环境的变化，README 写明它不识别人、不数人数。话题含 embedded；话题 `esp-32` 不等于 esp32，搜索描述里的 ESP32 按强特征词计入。
  - 领域：嵌入式 Embedded
  - 总 star：9893
- [okalachev/flix](https://github.com/okalachev/flix) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：2570。这条来自自动控制常青检索，不在嵌入式本查询前 5。
- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：726。这条来自电力电子常青检索，不在嵌入式本查询前 5。

### AI

- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
  - 说明：给编程代理一条命令，去读和搜索它自己打不开的网站，搜索描述点名的是 Twitter、Reddit、YouTube、GitHub、Bilibili 和小红书，并写不另收 API 费。README 徽章要求 Python 3.10 及以上。话题 `llm-tools` 按词边界计入 llm。话题里的 mcp 不是本次 AI 关键词，不另计。登录态怎么复制不写入正文。
  - 领域：AI
  - 总 star：115908
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
  - 说明：把 Gemini 放进终端里用的开源代理。搜索描述写的就是这件事。README 写本仓库现在面向企业版 Gemini Code Assist；免费的个人访问和 Google AI Pro / Ultra 已在 2026-06-18 转到 Antigravity CLI。话题含 ai-agents。话题里的 mcp-client、mcp-server 不是本次 AI 关键词，不另计。
  - 领域：AI
  - 总 star：109380
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  - 说明：跟着一本书，用 PyTorch 从零把一个类似 ChatGPT 的模型写出来，包括预训练和微调。这是该书的官方代码仓库，ISBN 9781633437166。它是一本书的代码，不是公开课清单。话题含 llm 与 pytorch，搜索描述里的 LLM 也计入。
  - 领域：AI
  - 总 star：109290
- [pytorch/pytorch](https://github.com/pytorch/pytorch)
  - 说明：Python 里做张量计算和动态神经网络的库，张量计算带 GPU 加速，网络建在基于磁带的自动微分上。搜索描述写的是带强 GPU 加速的张量和动态神经网络。仓库名 pytorch 计入 AI。
  - 领域：AI
  - 总 star：105751
- [MRPT/mrpt](https://github.com/MRPT/mrpt) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：2176。这条来自自动控制常青检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本页没有以功率器件为最贴近领域的完整条目。`page=3` 返回的 5 条里，1 条规则命中后是 Commodore 64 的声音芯片仿真，4 条词边界未命中。详见数据源状态。

### 电力电子电源 Power Supply

- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)
  - 说明：用 Home Assistant 经 Modbus 看阳光电源逆变器的状态。搜索描述列出 SH*RT、SHx.RS、SH*K 和 SxT 这几系列。README 在 2026-11-07 的说明里写，用来替换这套 YAML 的正式集成做在 `proper-ha-integration` 分支，目标仍是 2026 年 12 月；在那之前这套包继续维护。话题含 inverter，所以完整条目放在电力电子；话题含 modbus，嵌入式一节一行带过。
  - 领域：电力电子电源 Power Supply
  - 总 star：726
- [AndyShaman/BYDMate](https://github.com/AndyShaman/BYDMate)
  - 说明：跑在比亚迪 DiLink 上的车机应用，直接读电池管理系统里的能耗，用来看仪表给出的数字之外的实际消耗，并记行程和充电。搜索描述写的是 DiLink 3.0/5.0/5.1（UI7）上的分屏、仪表导航和真实 BMS 能耗，车型包括豹 3、豹 5、海狮 07、宋和 Atto 3。README 写原厂电脑会把能耗报低 10% 到 30%，BYDMate 改从 BMS 的 energydata 读取。描述里的 “voice AI agent” 是空格写法，不等于 ai-agents，不跨到 AI。
  - 领域：电力电子电源 Power Supply
  - 总 star：555

### 自动控制 Control

- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：一台自己组装的开源扫地机器人，用二维激光雷达在家里建图并自己走。搜索描述写的就是这台开源扫地机。README 写它用 Raspberry Pi、3D 打印、Home Assistant、Arduino 和 ROS 2，并写明现在还不能按物料单装出来，今天只能跑仿真；物料单要等第一套在真机上核对之后才给组装说明。话题含 ros2 与 slam，所以完整条目放在自动控制；话题含 esp32，嵌入式一节一行带过。总 star 13266 来自嵌入式常青检索。它不在自动控制本查询的 page 3 前 5。
  - 领域：自动控制 Control
  - 总 star：13266
- [okalachev/flix](https://github.com/okalachev/flix)
  - 说明：从零做一架基于 ESP32 的开源四旋翼，把飞控理论和能飞的固件放在同一个项目里。搜索描述写的就是从零做这架四旋翼。话题含 flight-controller，所以完整条目放在自动控制；话题含 esp32，嵌入式一节一行带过。README 物料表里的 MOSFET 不在搜索描述和话题里，不跨到功率器件。接线不写入正文。
  - 领域：自动控制 Control
  - 总 star：2570
- [nv-tlabs/vipe](https://github.com/nv-tlabs/vipe)
  - 说明：从普通视频里估计相机怎么动、场景有多深，给几何三维感知用。搜索描述写的是 Video Pose Engine。README 在 2026 年 11 月的更新里写，Depth Pro 2 的推理速度大约是 Depth Pro L 每秒 16 帧、Depth Pro H+ 每秒 14 帧，对照 MoGe-2 的每秒 12 帧。这些是 README 的数字，不是本次实测。话题含 slam。
  - 领域：自动控制 Control
  - 总 star：2226
- [MRPT/mrpt](https://github.com/MRPT/mrpt)
  - 说明：移动机器人编程工具箱，把定位、建图和运动估计收成一套 C++ 库。搜索描述写的就是 Mobile Robot Programming Toolkit。README 写 MRPT 3 把库拆成独立的 colcon 包，公开接口改用 C++17。同一页列出的 ROS 2 平台有 Humble、Jazzy、Kilted、Lyrical 和 Rolling；搜索话题没有 ros2，不因此多算一个领域。话题含 slam，所以完整条目放在自动控制；话题含 computer-vision，AI 一节一行带过。
  - 领域：自动控制 Control
  - 总 star：2176

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、oomwoo（自动控制完整，嵌入式一行）、flix（自动控制完整，嵌入式一行）、Sungrow 逆变器集成（电力电子完整，嵌入式一行）、MRPT（自动控制完整，AI 一行）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。默认说明文件名是 `README.md` 的有：`jingyaogong/minimind`、`elitehomeznoida20-blip/dma-firmware-customization`、`melihkoray/phosphor`、`FlashCat-Jordan/Flashduck`、`zacharyinserra/deskhub`、`bve/OpenOSC`、`simplexai-labs/linger`、`alesha-pro/llm.asm`、`nexu-io/opengame`、`SlashSci/slashsci`、`saltyfireball/bad-llc`、`darkfibr/artex-forensics`、`makerspet/oomwoo`、`esphome/esphome`、`xinnan-tech/xiaozhi-esp32-server`、`francescopace/espectre`、`Panniantong/Agent-Reach`、`google-gemini/gemini-cli`、`rasbt/LLMs-from-scratch`、`pytorch/pytorch`、`libsidplayfp/libresidfp`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`AndyShaman/BYDMate`、`inmusic-software/mpc-plugin-builder-sdk`、`jacobvm04/slam-dunk`、`ekrrems/Stereo-inertial-slam`、`okalachev/flix`、`nv-tlabs/vipe`、`MRPT/mrpt`、`EasyNavigation/StrataSLAM`、`nexu-io/open-design`、`sarpstar/cinecode`、`DIYgod/pinky`。`flipperdevices/flipperzero-firmware` 的文件名是 `ReadMe.md`。`dma-firmware-customization` 的 README 没有 ESP32，身份改写的配置、构建和步骤未写入正文。`artex-forensics` 的漏洞细节未写入正文。`flix` 的接线未写入正文。`OpenOSC` 的烧录步骤未写入正文。`llm.asm` 表格后两行未展开。`Agent-Reach` 的登录态复制步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 16 条，规则命中 1 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 命中：`jingyaogong/minimind`（72959，355；描述含 LLM）。
- 核对：脚本解析出 16 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 16 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`Claude-BugHunter` 28535→28536，`firecrawl` 212937→212938，`nginx` 33866→33867，`openvino` 13157→13158，`last30days-skill` 77451→77453，`app-store-compliance` 9167→9168，`opensre` 16700→16702，`AFFiNE` 80338→80339，`Ghost-Downloader-3` 21090→21091。`superpowers`（329868，825）、`CLI-Anything`（68148，617）、`minimind`（72959，355）、`plugins`（20374，177）、`diagram-design`（75462，532）、`stitch-skills`（14268，329）、`autoclip`（18624，559）两次总 star 一致。正文用第一次解析的数字。今日页面本身有 16 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`elementalsouls/Claude-BugHunter`（28535，1219；技能包，描述写 85 个技能，没有 `llm`，红队步骤不写入正文）、`obra/superpowers`（329868，825；代理技能框架，没有 `llm`）、`mjmirza/app-store-compliance`（9167，717；描述末尾 “a skill for AI coding agents” 是空格写法，不等于 `ai-agents`）、`firecrawl/firecrawl`（212937，657；给代理做搜索和抓取，没有 `llm`）、`HKUDS/CLI-Anything`（68148，617；把软件做成代理能调用的命令行，没有 `llm`）、`XiaoYouChR/Ghost-Downloader-3`（21090，609）、`zhouxiaoka/autoclip`（18624，559；本地 AI 剪辑，描述里的 MCP server 是裸 mcp，没有 `llm`）、`mvanhorn/last30days-skill`（77451，556；“AI agent skill”，没有 `llm`）、`cathrynlavery/diagram-design`（75462，532；图示设计，没有 `llm`）、`toeverything/AFFiNE`（80338，461）、`google-labs-code/stitch-skills`（14268，329；“coding agents” 与 “Stitch MCP server” 里的裸 mcp 都不计入）、`Tracer-Cloud/opensre`（16700，308；CI/CD 代理，没有 `llm`）、`cursor/plugins`（20374，177；Cursor 插件规范）、`openvinotoolkit/openvino`（13157，100；“AI inference” 是弱词，没有 `llm`）、`nginx/nginx`（33866，96）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-10-31 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-10-31 stars:>2`。HTTP 200。`total_count=435`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`elitehomeznoida20-blip/dma-firmware-customization`（213）、`melihkoray/phosphor`（198）、`FlashCat-Jordan/Flashduck`（192）、`zacharyinserra/deskhub`（183）、`bve/OpenOSC`（163）。窗口起点从 2026-10-30 移到 2026-10-31。昨日同页是 `elitehomeznoida20-blip/dma-firmware-customization`（213）、Flashduck（192）、deskhub（176）、bevel-os（142）、bmds（130）。今日前 5 换成 phosphor（198，创建于 2026-11-20）和 OpenOSC（163，创建于 2026-11-13）。昨日的 bevel-os 与 bmds 不在本次前 5，不猜 star。dma 的总 star 仍是 213，Flashduck 仍是 192，deskhub 是 183。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`dma-firmware-customization` 的话题含 `esp32`，README 全文没有 ESP32。`Flashduck` 的搜索描述和话题都没有 `llm`。`phosphor` 的话题 `esp32-s3` 按词边界计入 esp32。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（3683，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-10-31 stars:>2`。HTTP 200。`total_count=2524`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 27。正文保留 `simplexai-labs/linger`（5425）、`alesha-pro/llm.asm`（3683）、`nexu-io/opengame`（3521）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日 linger 的搜索总 star 是 5261，本次是 5425；昨日 llm.asm 是 2927，排在 opengame（2951）后面，本次是 3683，排到 opengame（3521）前面。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`opengame` 的搜索描述写 100 个以上游戏和 20 个以上代理，README 写 25 个模板和 22 个代理。`llm.asm` 的搜索描述仍写 12 KB、22 KB、32 KB，README 表格前三行现在是 15,064 B、25,404 B、33,872 B。
  - 未命中：`sarpstar/cinecode`（总 star 3252；描述是 “an AI coding agent writes the script”，空格写法不等于 `ai-agents`，也没有 `llm`）。它排在 opengame（3521）和 pinky（2889）之间。`DIYgod/pinky`（总 star 2889；描述是让 AI 使用手机，“any MCP agent” 里的裸 mcp 不计入，也没有 `llm`）。它是本页第 5 条。昨日搜索这两条是 3199 和 2868。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-10-31 stars:>2`。HTTP 200。`total_count=3`，返回 3，规则保留 1，未命中 2。剩余配额 25。3 条就是全部结果，不是接口少给。规则留下的 `SlashSci/slashsci`（4）经人工剔除后，正文无新项目。未命中按总 star 是 `EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP`（4）、`SicoKaleb/SicoAutoTerms`（3）。`slashsci` 与 `SICIP` 同为 4 星，脚本把命中和未命中分成两份列表，没有保存这两条 4 星在接口里的先后，本次不补查、不猜测。窗口起点移到 2026-10-31 后，昨日那条 `fake-sick-trainer-mod-menu` 不在这 3 条里，不猜 star。
  - 人工剔除：`SlashSci/slashsci`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。
  - 名称词边界未命中：`DOKKHO-E_Commerce-Porject-SICIP`（4；名称 `SICIP` 不等于 `sic`，搜索描述为空）、`SicoAutoTerms`（3；`Sico` 不等于 `sic`，描述与碳化硅无关）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-10-31 stars:>2`。HTTP 200。`total_count=80`，返回 5，规则保留 2，未命中 3。剩余配额 23。规则留下的 `bad-llc` 和 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页是 `saltyfireball/bad-llc`（109）、`gibletto/mvc2-naomi-dc`（99）、`Statecraft-Labs/isometric-cities`（92）、`darkfibr/artex-forensics`（80）、`gibletto/cvs2-naomi-dc`（55）。昨日窗口下的 Acrobat Pro DC 仓库不在本次前 5，不猜 star。`bad-llc` 昨日搜索是 103，本次是 109。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。
  - 人工剔除：`saltyfireball/bad-llc`（总 star 109）。仓库名里的 `llc` 和描述里的 `bad.llc` 是网站域名，README 写这是 Bad Omen 的落地页，托管在 Cloudflare Pages，不是谐振变换器 LLC。正文不收。`darkfibr/artex-forensics`（总 star 80）。搜索描述末尾是 “Blackfish Security LLC”，README 标题也是这个公司名，不是谐振变换器。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不因 README 里的 LLM 跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`gibletto/mvc2-naomi-dc`（99）与 `gibletto/cvs2-naomi-dc`（55）的名称都是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（92；描述里的 DC 是华盛顿特区，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。分类按词边界没有计入。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-10-31 stars:>2`。HTTP 200。`total_count=114`，返回 5，规则保留 3，未命中 2。剩余配额 21。正文保留 `jacobvm04/slam-dunk`（167）、`ekrrems/Stereo-inertial-slam`（98）。`slam-dunk` 昨日搜索是 167，本次仍是 167。`Stereo-inertial-slam` 昨日搜索是 97，本次是 98。昨日的 `ACCORD` 不在本次前 5，不猜 star。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `mpc-plugin-builder-sdk`（258）、`slam-dunk`（167）、`StrataSLAM`（103）、`Stereo-inertial-slam`（98）、`melodee-sample`（92）。
  - 撞名剔除：`inmusic-software/mpc-plugin-builder-sdk`（总 star 258）。名称命中 `mpc`。描述和 README 写明这是给 Akai MPC 独立硬件做乐器和效果插件的 SDK，插件支持要求 MPC OS 3.10.1 或更新，不是模型预测控制，正文不收。README 还写 MPC Sample 要固件 v1.4.0 或更新，只做效果。描述里的 “AI coding agent” 是空格写法，不等于 `ai-agents`。昨日搜索是 246。
  - 名称和 topics 未命中：`EasyNavigation/StrataSLAM`（总 star 103；搜索描述为空，名称 `StrataSLAM` 里 slam 前面是字母，词边界不等于 `slam`）。README 写的是多层 ROS 2 SLAM，徽章是 ROS 2 Jazzy 和 Lyrical，状态 v0.3.0，不参与归类，正文不收。昨日搜索是 102。昨日报告记录的 README 状态是 v0.2.0，本次 README 写的是 v0.3.0。`keremimo/melodee-sample`（总 star 92；搜索描述是给 Akai MPC Sample 做的音序器）。`mpc` 不是强特征描述词，名称也没有 `mpc`，正文不收。昨日搜索是 91。

### C. 领域常青（`pushed:>=2026-11-23 stars:>3`，`sort=stars`，`per_page=5`，`page=3`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-11-23 stars:>3`。HTTP 200。`total_count=1335`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=3`、`per_page=5`，本页是总结果里按总 star 排序后的第 11 到第 15 条。本查询正文：`flipperdevices/flipperzero-firmware`（17046）、`makerspet/oomwoo`（13266，一行，完整条目在自动控制）、`esphome/esphome`（12206）、`xinnan-tech/xiaozhi-esp32-server`（11454）、`francescopace/espectre`（9893）。`flipperzero-firmware` 的文件名是 `ReadMe.md`。`espectre` 的话题是 `esp-32`，描述里的 ESP32 计入。`xiaozhi-esp32-server` 的话题 `mcp-server` 不是 AI 关键词。另有两行来自别的领域检索，不在本查询前 5：`okalachev/flix`（2570，话题含 esp32）、Sungrow 逆变器集成（726，话题含 modbus）。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-11-23 stars:>3`。HTTP 200。`total_count=9522`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `Panniantong/Agent-Reach`（115908）、`google-gemini/gemini-cli`（109380）、`rasbt/LLMs-from-scratch`（109290）、`pytorch/pytorch`（105751）。按总 star，本页顺序是 Agent-Reach、open-design、gemini-cli、LLMs-from-scratch、pytorch。`page=3` 是总结果里的第 11 到第 15 条。`Agent-Reach` 靠话题 `llm-tools`。`gemini-cli` 靠话题 `ai-agents`。`LLMs-from-scratch` 靠话题 `llm`、`pytorch` 和描述里的 LLM。`pytorch` 靠仓库名。另有 1 条一行来自自动控制检索：`MRPT/mrpt`（2176，话题含 computer-vision）。它不在本查询前 5。
  - 未命中：`nexu-io/open-design`（总 star 110210；描述是 “with your team and AI agents”，空格写法不等于 `ai-agents`，也没有 `llm`）。它排在 Agent-Reach（115908）和 gemini-cli（109380）之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-11-23 stars:>3`。HTTP 200。`total_count=32`，返回 5，规则保留 1，排除清单 0，未命中 4。剩余配额 24。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。`total_count=32`，本页 5 条不是失败。本页按总 star 是 `libsidplayfp/libresidfp`（16）、`ducroo/SICTIC-AI`（14）、`SickGear/SickGear.Docker`（13）、`linuxserver/docker-sickgear`（12）、`w0lfv/SickEaseOverlay`（11）。人工判断后，本页没有以功率器件为最贴近的完整条目。
  - 人工剔除：`libsidplayfp/libresidfp`（总 star 16；话题含 `mosfet`）。README 写这是周期精确的 SID 仿真，覆盖 Commodore 64 的 6581 和 8580，不是功率 MOSFET。正文不收。
  - 名称词边界未命中：`SICTIC-AI`（14；名称 `SICTIC` 不等于 `sic`，描述是瑞士商业天使俱乐部的 AI 引擎）、`SickGear.Docker`（13）与 `docker-sickgear`（12；`SickGear` 不等于 `sic`）、`SickEaseOverlay`（11；`Sick` 不等于 `sic`，描述是减轻 3D 晕动的游戏叠层）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-11-23 stars:>3`。HTTP 200。`total_count=384`，返回 5，规则保留 2，未命中 3。剩余配额 22。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。正文完整条目是 Sungrow 逆变器集成（726）和 `AndyShaman/BYDMate`（555）。按总 star，本页顺序是 dcs_liberation、Sungrow、AAFFamilyDCHAudio、DCS-SimpleRadioStandalone、BYDMate。
  - 名称、话题和搜索描述未命中电力电子：`dcs-liberation/dcs_liberation`（806；DCS World 动态战役，名称里的 dcs 不等于 `dc-dc`）、`AAFOptimus/AAFFamilyDCHAudio`（596；Realtek 声卡驱动，名称里的 DCH 不等于 `dc-dc`）、`ciribob/DCS-SimpleRadioStandalone`（565；DCS 电台，名称里的 DCS 不等于 `dc-dc`）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-11-23 stars:>3`。HTTP 200。`total_count=237`，返回 5，规则保留 3，排除清单 2，未命中 0。剩余配额 29。正文保留 `okalachev/flix`（2570）、`nv-tlabs/vipe`（2226）、`MRPT/mrpt`（2176）。按总 star，本页顺序是 awesome-robotics-libraries、flix、vipe、mrpt、awesome-NeRF-and-3DGS-SLAM。另有 1 条完整条目来自嵌入式常青检索：`makerspet/oomwoo`（13266，话题含 ros2 与 slam）。它不在本查询前 5。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 清单剔除：`jslee02/awesome-robotics-libraries`（总 star 3125；名称命中 awesome，话题含 slam，脚本已排除）。它排在本页第一。`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM`（总 star 2167；名称命中 awesome，话题含 slam，脚本已排除）。它是本页第 5 条。

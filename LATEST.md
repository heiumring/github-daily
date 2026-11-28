# GitHub 领域日报 · 2026-11-29

生成时间：2026-11-29 07:38（北京时间）。数据拉取开始于 2026-11-29 07:32:37（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-10-30（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-11-22 及之后有推送、总 star > 3。轮换页 `page = (当年第 333 天 mod 4) + 1 = 2`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [jingyaogong/minimind](https://github.com/jingyaogong/minimind) 让人用自己的显卡从零训一个大约 64M 的小模型，而不是只调用现成的大模型；总 star 72563，24 小时新增 star 391。这是今日热度里唯一命中领域的仓库。
2. [simplexai-labs/linger](https://github.com/simplexai-labs/linger) 在自己的电脑上跑一个私人代理，模型和记忆留在本机；创建于 2026-11-10，总 star 5261，没有 24 小时新增数据。这是近 30 天新项目里星数最高的命中仓库。
3. [earendil-works/pi](https://github.com/earendil-works/pi) 给编程代理一个可改成自己工作流的外壳，搜索描述写它带统一的 LLM 接口、代理循环和命令行；总 star 124515，没有 24 小时新增数据。这是本页常青里计入正文的星数最高的仓库。

## A. 今日热度

Trending 页面解析到 16 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 1 条。

嵌入式、功率器件、电力电子电源、自动控制在这 16 条里都没有命中。

### AI

- [jingyaogong/minimind](https://github.com/jingyaogong/minimind)
  - 说明：把大模型的训练过程拆到个人显卡上能跑完，用来看懂预训练、微调和对齐，而不是只调一个封装好的接口。README 写主线最小版本大约 64M，并用 PyTorch 从零实现整条训练链路。同一段注明「2 小时」是监督微调阶段在单张 NVIDIA 3090 上跑完 1 个 epoch 的实测，「3 块钱」是这段时间的租卡费用。搜索描述里的 LLM 计入 AI。
  - 领域：AI
  - 总 star：72563
  - 24 小时新增 star：391

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [elitehomeznoida20-blip/dma-firmware-customization](https://github.com/elitehomeznoida20-blip/dma-firmware-customization)
  - 说明：仓库自称是一份给 PCIe DMA 板改写固件身份、让主机把它认成别的设备的说明。README 标题是 “DMA Firmware Customization Framework for Windows”，点名的板子是 LambdaConcept 的 PCIe Screamer Squirrel。这是在总线上隐瞒设备身份，正文不写配置、构建和改写步骤。话题含 embedded 与 esp32，仓库名含 firmware，因此归入嵌入式；README 全文没有 ESP32，不把话题里的 esp32 写成这块板的主控。话题里同时有 adc、battery-monitor、hub75、oled 等和这份说明对不上的标签，也有 xilinx-vivado。`created_at` 为 `2026-11-26T21:01:17Z`。
  - 领域：嵌入式 Embedded
  - 总 star：213
- [FlashCat-Jordan/Flashduck](https://github.com/FlashCat-Jordan/Flashduck)
  - 说明：一只六舵机的桌面机器鸭，让模型在运行时直接写六个关节的角度，而不是只播放写死的动作。README 写明同一套 ESP32-S3 硬件二选一刷语音版或 DuckClaw，不能同时跑，刷一套会覆盖另一套；ESP-IDF 6.0.1 起，小白用闪猫 1 号套件大约 30 分钟能拼起来。搜索描述和话题都没有 llm，话题里的 esp32-s3 按词边界计入 esp32，不跨到 AI。`created_at` 为 `2026-10-31T05:10:09Z`。
  - 领域：嵌入式 Embedded
  - 总 star：192
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机。README 写固件是 ESP-IDF v5.5 加 LVGL，屏是 4.3 英寸 B 款、800×480 电容触摸，只连 2.4 GHz Wi-Fi；Windows 上的配套程序负责把电脑数据送过来，时钟和天气在电脑关机后仍由板子自己显示。README 的页面表里还有计时器、GitHub 贡献图，以及 Plex 或 Jellyfin。描述里的 Claude Code 不是 llm，不跨到 AI。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：176
- [andrisgauracs/bevel-os](https://github.com/andrisgauracs/bevel-os)
  - 说明：在一块 ESP32-S3 上跑一个能开窗口的小桌面，用六只电阻把 640×480、64 色的画面送到 VGA 显示器。搜索描述写它由模型 Claude Fable 5.2 写成。README 写人负责接线、插线和 3D 打印，具体改线不写入正文；开机到桌面 0.7 秒，窗口里的 Doom（共享版 E1M1）大约 32 帧。硬件写明 16 MB 闪存、8 MB 八线 PSRAM 的 N16R8，芯片修订 v0.2，系统跑在 ESP-IDF 5.5.3 和 FreeRTOS 上。搜索描述里的 ESP32-S3 按词边界计入 esp32。`created_at` 为 `2026-11-14T14:18:34Z`。
  - 领域：嵌入式 Embedded
  - 总 star：142
- [jthwho/bmds](https://github.com/jthwho/bmds)
  - 说明：把一块没有无线的 ESP32-P4 板做成一台自己能用的小电脑。插上显示器、键盘和网线，就有窗口、命令行，以及能在机器上写脚本的编辑器。搜索描述写的是给 Olimex ESP32-P4-PC 做的一个像 DOS 的小操作系统。README 写芯片是 360 MHz 双核 RISC-V、没有射频，内核用 ESP-IDF 里的 FreeRTOS，画面写的是 1280×720，并写程序之间没有内存保护；作者手头的芯片是 v1.3，v3 的单独构建还没试过。搜索描述里的 ESP32-P4 按词边界计入 esp32。搜索描述里的 “Bare Metal Do Stuff” 是空格写法，不等于 bare-metal，而且 bare-metal 不在强特征描述词里。仓库名是 bmds。`created_at` 为 `2026-11-02T03:03:38Z`。
  - 领域：嵌入式 Embedded
  - 总 star：130
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：2927。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，而不是按次把对话送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡加 64 GB 内存上跑。图注写这个模型的 2-bit 文件是 39 GB；速度表里 RTX 3060（12 GB）那一格是 45.5 token/s。这些数字是 README 的说法，不是本次实测。话题 `local-llm` 按词边界计入 llm。`created_at` 为 `2026-11-10T03:50:38Z`。
  - 领域：AI
  - 总 star：5261
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把已经在用的编程代理接成一个做游戏的工作室，从一个想法走到能玩的小游戏，并带一批可以改的模板。搜索描述写 100 个以上可 remix 的游戏、20 个以上编程代理。README 写的是 25 个内置可玩模板、22 个本地代理，英雄图的替代文字也是这两个数；本次读到的 README 里没有 “100+”。徽章要求 Node.js 22.18 及以上，正文写 CI 钉在 Node.js 26.11.1。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：2951
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用纯 x86-64 汇编做大模型推理和训练，不靠 C 运行库，让人在没有常规机器学习栈的时候也能把一个小模型跑起来。搜索描述写三件东西的体积是 12 KB、22 KB、32 KB。README 开头写三个项目、全部是纯汇编；表格前三行的体积是 14,712 B、24,252 B、32,944 B，分别对应 Qwen3-0.6B 推理、可启动的裸机系统和一个 Mini-GPT 训练器，后面又列了两个程序，第四个写明还有零 libc 的 C。后两个程序不展开。话题含 llm 与 transformer，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。README 全文没有 ESP32。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：2927

### 功率器件 Power Devices

本日无新项目。`total_count=4`，4 条全部返回。规则留下的那条是文献工具，话题 `sic` 不是碳化硅。详见数据源状态。

### 电力电子电源 Power Supply

本日无新项目。规则留下的那条是域名 `bad.llc`，不是谐振变换器。详见数据源状态。

### 自动控制 Control

- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、野外长轨迹的视觉惯性里程计补上相机标定漂移和陀螺仪内参。README 写一套常规的离线光束法平差能缩小和行业系统的差距，但会停在公开提交的水平；把这两项物理现象放进同一条流水线后，LaMAria 训练集的控制点分数从 69.1 到 82.4。它在 LaMAria 测试集上与 Aria 的 SLAM 打平，并在五个类别里的三个上第一次超过 Aria，UZH-FPV 排行榜上排第二。仓库名里的 slam 计入自动控制。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：167
- [ekrrems/Stereo-inertial-slam](https://github.com/ekrrems/Stereo-inertial-slam)
  - 说明：用双目相机和 IMU 从零写一套视觉惯性 SLAM，同时出稀疏地图和稠密地图，并拿公开路测轨迹对一下误差。README 标题是 RigVis，实现是 C++17（Eigen、OpenCV、Ceres），IMU 融合用误差状态卡尔曼滤波。它在 KITTI 里程计序列 00（4544 帧，3.7 km）上写的相对平移误差是 1.20%，相对旋转是 0.50°/100 m，绝对轨迹误差均方根 2.81 m；同一张表引用的 ORB-SLAM2 双目论文数字是 0.70%、0.25°/100 m 和 1.3 m。仓库名里的 slam 计入自动控制。搜索描述没有这些数字。`created_at` 为 `2026-11-01T17:38:10Z`。
  - 领域：自动控制 Control
  - 总 star：97

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

`page=2`、`per_page=5`，本页是各查询按总 star 排序后的第 6 到第 10 条。

### 嵌入式 Embedded

- [wled/WLED](https://github.com/wled/WLED)
  - 说明：给 ESP32 做的灯带固件，用 Wi-Fi 控制可寻址灯珠，从一条灯带到二维矩阵都能配。搜索描述写的是用 ESP32 经 Wi-Fi 控制 WS2812B 等数字 RGB 灯。README 写支持 ESP32 原版以及 S2、S3、C3，并行输出最多 17 路。文件名是 `readme.md`。README 全文没有 ESP8266，话题仍含 esp8266。
  - 领域：嵌入式 Embedded
  - 总 star：19140
- [tinygo-org/tinygo](https://github.com/tinygo-org/tinygo)
  - 说明：面向单片机、WebAssembly 和命令行的 Go 编译器，基于 LLVM，让同一段 Go 能在很小的板上跑。README 写可以编译到 150 种以上的微控制器板。话题含 esp32 与 stm32。
  - 领域：嵌入式 Embedded
  - 总 star：17954
- [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)
  - 说明：ESP32 系列芯片的 Arduino 核心，让 Arduino 的写法跑在乐鑫芯片上。README 写有从 2.x 迁到 3.x 的说明。话题含 esp32。
  - 领域：嵌入式 Embedded
  - 总 star：17822
- [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin)
  - 说明：给 RepRap 3D 打印机用的固件，8 位和 32 位微控制器都能跑。搜索描述写它覆盖常见平台，不少商品打印机出厂就装着它。README 写 2.1 支持 32 位 ARM 和 8 位 AVR，并写到最多 9 个联动轴、8 个挤出机。话题含 esp32 与 firmware。这是打印机固件，不是公开课清单。
  - 领域：嵌入式 Embedded
  - 总 star：17687
- [zephyrproject-rtos/zephyr](https://github.com/zephyrproject-rtos/zephyr)
  - 说明：给资源很少的设备用的实时操作系统，从简单传感器到网关都能跑，并按安全来设计。搜索描述写它是可扩展、经过优化的安全 RTOS。README 写内核覆盖 ARM Cortex-M/R/A、x86、RISC-V 等架构。话题含 embedded、rtos 与 zephyr。文件名是 `README.rst`。
  - 领域：嵌入式 Embedded
  - 总 star：17205

### AI

- [earendil-works/pi](https://github.com/earendil-works/pi)
  - 说明：给编程代理一个可以改成自己工作流的外壳，而不是逼人适应一套固定功能。搜索描述写的是统一的 LLM 接口、代理循环、终端界面和编程代理命令行。README 开头写它默认不做子代理和计划模式，缺的功能可以让它自己补，或装一个包。README 写需要 Node.js 22.19 或更新。搜索话题为空，靠描述里的 LLM 计入。
  - 领域：AI
  - 总 star：124515
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)
  - 说明：给编程代理一套做网站的约束，用一套设计系统、真实照片和浏览器检查，而不是拼一个看起来像模板的落地页。README 写版本是 tasteskill 2.5.1。步骤里的检查宽度是 1440、1024、768、390；检查器那一行的表还多了 820。话题含 ai-agents。搜索描述没有 llm 这个词。
  - 领域：AI
  - 总 star：122630
- [browser-use/browser-use](https://github.com/browser-use/browser-use)
  - 说明：让模型在真实浏览器里把一件事做完的开源浏览器代理，另外提供隐匿浏览器和托管的代理 API。README 写模型在浏览器里写 Python，用一个持久的解释器和 Chrome 调试协议操作页面，并要求安装钉在 1.0.9（用 `==`，不要 `>=`）；同一段写 Python 3.11 或更新。话题含 llm 与 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。
  - 领域：AI
  - 总 star：122282

### 功率器件 Power Devices

本页没有以功率器件为最贴近领域的完整条目。`page=2` 返回的 5 条里，2 条规则命中后都是撞名，3 条词边界未命中。详见数据源状态。

### 电力电子电源 Power Supply

- [syssi/esphome-jk-bms](https://github.com/syssi/esphome-jk-bms)
  - 说明：用 ESPHome 经串口或蓝牙看一块极空电池管理系统的状态。搜索描述写的是监测并控制；README 开头写的是监测。README 写软件版本不低于 6.0 的机型走这套协议。话题 `jikong-bms` 按词边界计入 bms。README 的接线示例是 ESP32 或 ESP8266，搜索话题没有 esp32，不跨到嵌入式。接线细节不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：1059

### 自动控制 Control

- [introlab/rtabmap](https://github.com/introlab/rtabmap)
  - 说明：用外观做回环的建图和定位库，并带一个独立程序。话题含 ros2 与 slam。README 写 ROS 支持在另一个仓库 `rtabmap_ros`，ROS 2 文档在那个仓库的 `ros2` 分支，ROS 1（Noetic）在那个仓库的 `master` 分支。
  - 领域：自动控制 Control
  - 总 star：4129
- [RainerKuemmerle/g2o](https://github.com/RainerKuemmerle/g2o)
  - 说明：把机器人或视觉里的非线性误差画成图再一起优化，定位建图和光束法平差都能套这个框架，而不是每个问题重写求解器。搜索描述写的是通用图优化框架。话题含 slam。README 里的 “computer-vision” 不参与归类，搜索描述和话题没有这个词，不跨到 AI。
  - 领域：自动控制 Control
  - 总 star：3482
- [luigifreda/pyslam](https://github.com/luigifreda/pyslam)
  - 说明：一套视觉 SLAM 流水线，单目、双目和 RGB-D 都能跑，用来换特征、回环和稠密重建做实验，而不是只绑死一种算法。搜索描述写的就是这条混合 Python/C++ 流水线。README 标题是 pySLAM v2.13.1。话题含 slam。搜索描述和话题没有 computer-vision 或 pytorch，不跨到 AI。
  - 领域：自动控制 Control
  - 总 star：3443

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨领域时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。默认说明文件名是 `README.md` 的有：`jingyaogong/minimind`、`elitehomeznoida20-blip/dma-firmware-customization`、`FlashCat-Jordan/Flashduck`、`zacharyinserra/deskhub`、`andrisgauracs/bevel-os`、`jthwho/bmds`、`simplexai-labs/linger`、`nexu-io/opengame`、`alesha-pro/llm.asm`、`SlashSci/slashsci`、`saltyfireball/bad-llc`、`epilys/sic`、`syssi/esphome-jk-bms`、`tinygo-org/tinygo`、`espressif/arduino-esp32`、`MarlinFirmware/Marlin`、`earendil-works/pi`、`Leonxlnx/taste-skill`、`browser-use/browser-use`、`introlab/rtabmap`、`RainerKuemmerle/g2o`、`luigifreda/pyslam`、`jacobvm04/slam-dunk`、`ekrrems/Stereo-inertial-slam`、`inmusic-software/mpc-plugin-builder-sdk`、`EasyNavigation/StrataSLAM`、`vedderb/bldc`、`keremimo/melodee-sample`、`Shubhamsaboo/awesome-llm-apps`、`addyosmani/agent-skills`。`wled/WLED` 的文件名是 `readme.md`。`PNNL-Comp-Mass-Spec/MASIC` 的文件名是 `Readme.md`。`zephyrproject-rtos/zephyr` 的文件名是 `README.rst`。`dma-firmware-customization` 的 README 没有 ESP32，身份改写的配置、构建和步骤未写入正文。`bevel-os` 的具体改线未写入正文。`esphome-jk-bms` 的接线细节未写入正文。`llm.asm` 表格后两个程序未展开。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 16 条，规则命中 1 条，清单类排除 0 条。页面没有 `X-RateLimit-Remaining`。
- 命中：`jingyaogong/minimind`（72563，391；描述含 LLM）。
- 核对：脚本解析出 16 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 16 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`Claude-BugHunter` 27284→27292，`superpowers` 329097→329109，`CLI-Anything` 67518→67524，`minimind` 72563→72567，`plugins` 20182→20186，`firecrawl` 212278→212284，`diagram-design` 74917→74921，`last30days-skill` 76841→76844，`app-store-compliance` 8579→8581，`AFFiNE` 79892→79895，`Ghost-Downloader-3` 20483→20484。`nginx`（33756，131）、`openvino`（13033，111）、`stitch-skills`（13894，293）、`opensre`（16405，270）、`autoclip`（18113，517）两次总 star 一致。正文用第一次解析的数字。今日页面本身有 16 条，不是解析丢条。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`elementalsouls/Claude-BugHunter`（27284，1372；技能包，描述写 85 个技能，没有 `llm`，攻击步骤不写入正文）、`mjmirza/app-store-compliance`（8579，907；“skill for AI coding agents” 是空格写法，不等于 `ai-agents`）、`obra/superpowers`（329097，809；代理技能框架，没有 `llm`）、`firecrawl/firecrawl`（212278，717；给代理做搜索和抓取，没有 `llm`）、`XiaoYouChR/Ghost-Downloader-3`（20483，664）、`HKUDS/CLI-Anything`（67518，561；把软件做成代理能调用的命令行，没有 `llm`）、`mvanhorn/last30days-skill`（76841，519；“AI agent skill”，没有 `llm`）、`zhouxiaoka/autoclip`（18113，517；本地 AI 剪辑，描述里的 MCP server 是裸 mcp，没有 `llm`）、`cathrynlavery/diagram-design`（74917，499；图示设计，没有 `llm`）、`toeverything/AFFiNE`（79892，495）、`google-labs-code/stitch-skills`（13894，293；“coding agents” 与 “Stitch MCP server” 里的裸 mcp 都不计入）、`Tracer-Cloud/opensre`（16405，270；CI/CD 代理，没有 `llm`）、`cursor/plugins`（20182，214；Cursor 插件规范）、`nginx/nginx`（33756，131）、`openvinotoolkit/openvino`（13033，111；“AI inference” 是弱词，没有 `llm`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-10-30 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-10-30 stars:>2`。HTTP 200。`total_count=435`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`elitehomeznoida20-blip/dma-firmware-customization`（213）、`FlashCat-Jordan/Flashduck`（192）、`zacharyinserra/deskhub`（176）、`andrisgauracs/bevel-os`（142）、`jthwho/bmds`（130）。窗口起点从 2026-10-29 移到 2026-10-30。昨日同页是 Flashduck（192）、deskhub（171）、`tahaalakhras53-boop/dma-firmware-customization`（153）、bevel-os（141）、bmds（130）。今日前 5 换成另一只同名仓库 `elitehomeznoida20-blip/dma-firmware-customization`（213，创建于 2026-11-26）。昨日那只 `tahaalakhras53-boop/dma-firmware-customization` 不在本次前 5，不猜 star。`deskhub` 的总 star 是 176，`bevel-os` 是 142，Flashduck 仍是 192，bmds 仍是 130。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`dma-firmware-customization` 的话题含 `esp32`，README 全文没有 ESP32。`Flashduck` 的搜索描述和话题都没有 `llm`。`bmds` 的仓库名是 bmds。搜索描述里的 “Bare Metal Do Stuff” 是空格写法，不等于 bare-metal，而且 bare-metal 不在强特征描述词里。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（2927，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-10-30 stars:>2`。HTTP 200。`total_count=2806`，返回 5，规则保留 3，未命中 2，排除清单 0。剩余配额 27。正文保留 `simplexai-labs/linger`（5261）、`nexu-io/opengame`（2951）、`alesha-pro/llm.asm`（2927）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里。昨日窗口起点是 2026-10-29，同页前三是 Mika（10136，`created_at` 2026-10-29）、SoduWork（8756，`created_at` 2026-10-29）、linger（5102）。这两条的创建日早于 2026-10-30，本次不返回，不猜 star。昨日 linger 的搜索总 star 是 5102，本次是 5261。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`opengame` 的搜索描述写 100 个以上游戏和 20 个以上代理，README 写 25 个模板和 22 个代理。
  - 未命中：`sarpstar/cinecode`（总 star 3199；描述是 “an AI coding agent writes the script”，空格写法不等于 `ai-agents`，也没有 `llm`）。它排在 linger（5261）和 opengame（2951）之间。`DIYgod/pinky`（总 star 2868；描述是让 AI 使用手机，“any MCP agent” 里的裸 mcp 不计入，也没有 `llm`）。它是本页第 5 条。昨日搜索这两条是 3129 和 2838。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-10-30 stars:>2`。HTTP 200。`total_count=4`，返回 4，规则保留 1，未命中 3。剩余配额 25。4 条就是全部结果，不是接口少给。规则留下的 `SlashSci/slashsci`（4）经人工剔除后，正文无新项目。未命中按总 star 是 `chenlejuncker/fake-sick-trainer-mod-menu`（125）、`EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP`（4）、`SicoKaleb/SicoAutoTerms`（3）。`slashsci` 与 `SICIP` 同为 4 星，脚本把命中和未命中分成两份列表，没有保存这两条 4 星在接口里的先后，本次不补查、不猜测。昨日 fake-sick 的搜索总 star 是 74，本次是 125。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`SlashSci/slashsci`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。
  - 名称词边界未命中：`fake-sick-trainer-mod-menu`（125；Roblox 相关菜单，`sick` 不等于 `sic`）、`DOKKHO-E_Commerce-Porject-SICIP`（4；名称 `SICIP` 不等于 `sic`，搜索描述为空）、`SicoAutoTerms`（3；`Sico` 不等于 `sic`，描述与碳化硅无关）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-10-30 stars:>2`。HTTP 200。`total_count=79`，返回 5，规则保留 1，未命中 4。剩余配额 23。规则留下的 `bad-llc` 经人工剔除后，正文无新项目。按总 star，本页是 `ahall744/adobe-acrobat-pro-dc-2026-desktop-suite`（169）、`CidemuDul99/adobe-acrobat-pro-dc-2026-pro-patcher-installer`（161）、`bad-llc`（103）、`mvc2-naomi-dc`（96）、`isometric-cities`（92）。昨日窗口下的 `cindy-murray-39/acrobat-dc-desktop`（197）不在本次前 5，不猜 star。`bad-llc` 昨日搜索是 89，本次是 103。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。
  - 人工剔除：`saltyfireball/bad-llc`（总 star 103）。仓库名里的 `llc` 和描述里的 `bad.llc` 是网站域名，README 写这是 Bad Omen 的落地页，托管在 Cloudflare Pages，不是谐振变换器 LLC。正文不收。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`ahall744/adobe-acrobat-pro-dc-2026-desktop-suite`（169）与 `CidemuDul99/adobe-acrobat-pro-dc-2026-pro-patcher-installer`（161）的名称都是 Acrobat Pro DC，不等于 `dc-dc`，安装步骤不写入正文。`gibletto/mvc2-naomi-dc`（96；NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`）、`Statecraft-Labs/isometric-cities`（92；描述里的 DC 是华盛顿特区，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。分类按词边界没有计入。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-10-30 stars:>2`。HTTP 200。`total_count=112`，返回 5，规则保留 3，未命中 2。剩余配额 21。正文保留 `jacobvm04/slam-dunk`（167）、`ekrrems/Stereo-inertial-slam`（97）。`slam-dunk` 昨日搜索是 167，本次仍是 167。`Stereo-inertial-slam` 昨日搜索是 97，本次仍是 97。昨日的 `ACCORD`（86）不在本次前 5，不猜 star。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `mpc-plugin-builder-sdk`（246）、`slam-dunk`（167）、`StrataSLAM`（102）、`Stereo-inertial-slam`（97）、`melodee-sample`（91）。
  - 撞名剔除：`inmusic-software/mpc-plugin-builder-sdk`（总 star 246）。名称命中 `mpc`。描述和 README 写明这是给 Akai MPC 独立硬件做乐器和效果插件的 SDK，插件支持要求 MPC OS 3.10.1 或更新，不是模型预测控制，正文不收。README 还写 MPC Sample 要固件 v1.4.0 或更新，只做效果。描述里的 “AI coding agent” 是空格写法，不等于 `ai-agents`。昨日搜索是 238。
  - 名称和 topics 未命中：`EasyNavigation/StrataSLAM`（总 star 102；搜索描述为空，名称 `StrataSLAM` 里 slam 前面是字母，词边界不等于 `slam`）。README 写的是多层 ROS 2 SLAM，徽章是 ROS 2 Jazzy，状态 v0.2.0，不参与归类，正文不收。昨日搜索也是 102。`keremimo/melodee-sample`（总 star 91；搜索描述是给 Akai MPC Sample 做的 16 轨音序器）。`mpc` 不是强特征描述词，名称也没有 `mpc`，正文不收。

### C. 领域常青（`pushed:>=2026-11-22 stars:>3`，`sort=stars`，`per_page=5`，`page=2`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-11-22 stars:>3`。HTTP 200。`total_count=1340`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=2`、`per_page=5`，本页是总结果里按总 star 排序后的第 6 到第 10 条。本查询正文：`wled/WLED`（19140）、`tinygo-org/tinygo`（17954）、`espressif/arduino-esp32`（17822）、`MarlinFirmware/Marlin`（17687）、`zephyrproject-rtos/zephyr`（17205）。`WLED` 的文件名是 `readme.md`，全文没有 ESP8266，话题仍含 esp8266。`zephyr` 的文件名是 `README.rst`。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-11-22 stars:>3`。HTTP 200。`total_count=9485`，返回 5，规则保留 3，未命中 1，排除清单 1。剩余配额 26。正文保留 `earendil-works/pi`（124515）、`Leonxlnx/taste-skill`（122630）、`browser-use/browser-use`（122282）。按总 star，本页顺序是 awesome-llm-apps、pi、taste-skill、browser-use、agent-skills。`page=2` 是总结果里的第 6 到第 10 条。`pi` 靠描述里的 LLM，搜索话题为空。`taste-skill` 靠话题 `ai-agents`。`browser-use` 靠话题 `llm` 与 `ai-agents`。安装钉从早前报告里的 1.0.8 改为 README 现在写的 1.0.9，这是 README 文本，不是两次搜索的星数差。
  - 清单剔除：`Shubhamsaboo/awesome-llm-apps`（总 star 146047；名称命中 awesome，脚本已排除）。它排在本页第一。README 标题是 Awesome LLM Apps。
  - 未命中：`addyosmani/agent-skills`（总 star 120996；描述是 “skills for AI coding agents”，空格写法不等于 `ai-agents`，也没有 `llm`）。它是本页第 5 条。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-11-22 stars:>3`。HTTP 200。`total_count=31`，返回 5，规则保留 2，排除清单 0，未命中 3。剩余配额 24。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。`total_count=31`，本页 5 条不是失败。本页按总 star 是 `chenlejuncker/fake-sick-trainer-mod-menu`（125）、`hexlet-volunteers/hexlet-sicp`（114）、`sicap-pro/SICAP.ai`（96）、`epilys/sic`（27）、`PNNL-Comp-Mass-Spec/MASIC`（19）。人工判断后，本页没有以功率器件为最贴近的完整条目。
  - 人工剔除：`epilys/sic`（总 star 27；名称和描述都命中 `sic`）。README 写这是按标签整理的链接聚合，不是碳化硅器件。正文不收。`PNNL-Comp-Mass-Spec/MASIC`（总 star 19；描述命中 `sic`）。搜索描述里的 SIC 是 selected ion chromatogram（质谱里的选择离子色谱），“each SIC” 按词边界命中，不是碳化硅。文件名是 `Readme.md`。正文不收。
  - 名称词边界未命中：`fake-sick-trainer-mod-menu`（125；`sick` 不等于 `sic`）、`hexlet-sicp`（114；SICP 读书进度服务，`sicp` 不等于 `sic`）、`SICAP.ai`（96；名称 `SICAP` 不等于 `sic`，描述是公共采购检索）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-11-22 stars:>3`。HTTP 200。`total_count=380`，返回 5，规则保留 1，未命中 2。剩余配额 22。`page=2` 是总结果里按总 star 排序后的第 6 到第 10 条。正文完整条目是 `syssi/esphome-jk-bms`（1059）。按总 star，本页顺序是 iot-dc3、esphome-jk-bms、huawei_solar、dcmtk、DCGM。
  - 名称、话题和搜索描述未命中电力电子：`DCMTK/dcmtk`（920；DICOM 工具包，名称里的 dc 不等于 `dc-dc`）、`NVIDIA/DCGM`（822；GPU 遥测，名称不等于 `dc-dc`）。
  - 命中的是别的领域、且不在该领域本页前 5：`pnoker/iot-dc3`（总 star 1264；话题含 modbus 与 ai-agents，名称 dc3 不等于 `dc-dc`）。它不在嵌入式或 AI 常青前 5，不跨节。`wlcrs/huawei_solar`（总 star 955；话题含 modbus，描述里的 solar inverters 是复数，不等于 `inverter`）。它不在嵌入式常青前 5，不跨节。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-11-22 stars:>3`。HTTP 200。`total_count=233`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。正文保留 `introlab/rtabmap`（4129）、`RainerKuemmerle/g2o`（3482）、`luigifreda/pyslam`（3443）。按总 star，本页顺序是 rtabmap、bldc、g2o、pyslam、awesome-robotics-libraries。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 清单剔除：`jslee02/awesome-robotics-libraries`（总 star 3124；名称命中 awesome，话题含 slam，脚本已排除）。它是本页第 5 条。
  - 名称和搜索描述未命中：`vedderb/bldc`（总 star 3594；搜索描述是 “The VESC motor control firmware”）。“motor control” 是空格写法，不等于 `motor-control`。名称 `bldc` 不在控制关键词表。README 写了 FOC，搜索描述和话题没有 `foc`，不参与归类。它夹在 rtabmap（4129）和 g2o（3482）之间。正文不收。

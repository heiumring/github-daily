# GitHub 领域日报 · 2026-12-08

生成时间：2026-12-08 07:32（北京时间）。数据拉取开始于 2026-12-08 07:32:08（北京时间）。

时间口径：

- **A. 今日热度**：GitHub Trending `since=daily`。页面上的 stars today 就是约 24 小时新增 star，下文「24 小时新增 star」都来自这个字段。
- **B. 领域新项目**：创建时间不早于 2026-11-08（运行日往前 30 天），且总 star > 2。按总 star 排序。没有 24 小时新增数据。
- **C. 领域常青**：2026-12-01 及之后有推送、总 star > 3。轮换页 `page = (当年第 342 天 mod 4) + 1 = 3`。按总 star 排序，不是今日新增。

未调用 OSS Insight 的 24 小时热榜接口。

## 今日速览

1. [jundot/omlx](https://github.com/jundot/omlx) 在 Apple Silicon 的 Mac 上跑大模型，把上下文缓存分成内存里的热层和固态硬盘上的冷层，并从菜单栏管理常驻模型；总 star 25002，24 小时新增 star 305。这是今日热度里唯一命中领域的仓库。
2. [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 用一个纯 Rust 的小程序替代理做三维网格、布尔运算和工作室预览，免得为了这些步骤去拉起无界面的 Blender；总 star 12674，没有 24 小时新增数据。它是近 30 天新项目里星数最高的命中仓库，由昨日的 `wrong-nebula/forma` 改名而来，创建时间没变。
3. [cyyself/esp32-euicc](https://github.com/cyyself/esp32-euicc) 把一块 ESP32-S3 做成按 GSMA 规范工作的消费级 eUICC，让手机或读卡器把它当成 eSIM；总 star 212，没有 24 小时新增数据。它新进入嵌入式新项目前 5。README 写明所带的是公开测试证书，运营商的生产服务器不接受。

## A. 今日热度

Trending 页面解析到 16 条。页面不带 topics，因此只按仓库名和强特征描述归类。按 24 小时新增 star 降序后，命中 1 条，在 AI。清单类排除 2 条。

### AI

- [jundot/omlx](https://github.com/jundot/omlx)
  - 说明：在 Apple Silicon 的 Mac 上跑大模型推理，并从菜单栏管理常驻模型和上下文长度。页面描述写连续批处理和固态缓存。README 副标题写连续批处理和分层 KV 缓存；正文写把 KV 缓存分成热的内存层和冷的固态层，换上下文时已有缓存仍可复用。徽章写 Python 3.11–3.13、Apache 2.0。安装命令不写入正文。
  - 领域：AI
  - 总 star：25002
  - 24 小时新增 star：305

嵌入式、功率器件、电力电子电源、自动控制在这 16 条里没有命中。

## B. 领域新项目

按总 star 降序。本节没有 24 小时新增 star，不写这项。

### 嵌入式 Embedded

- [bve/OpenOSC](https://github.com/bve/OpenOSC)
  - 说明：给 ZT703S 和 ZT706S 手持示波表换上一套开源固件，让同一台仪器做示波器、万用表和信号发生器，并带一个从 U 盘更新固件的恢复引导程序。搜索描述写的就是这两款手持示波表。README 写项目仍在开发中，作者自己测试的是 ZT703S，手头没有 ZT706S，那一款上很多功能还没由作者测过；按原型号安装时，这两款的仿制机也可以用。它不动原厂引导程序、校准和出厂设置，之后仍可以装回官方固件。界面语言有英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语。依赖列表写明 STM32CubeH7 与 LVGL 9.6.0，并写有可选的 ESP32-C3 或 ESP32-S3 配套，用来做 Wi-Fi 和蓝牙 SCPI；搜索话题没有 esp32。烧录步骤不写入正文。话题含 embedded、stm32 与 firmware。`created_at` 为 `2026-11-13T14:02:01Z`。
  - 领域：嵌入式 Embedded
  - 总 star：1112
- [melihkoray/phosphor](https://github.com/melihkoray/phosphor)
  - 说明：把一块 Waveshare ESP32-S3 长条屏做成桌上的复古小装置，用来看时钟、天气、听网络电台、做专注计时，并留着像素场景和游戏。搜索描述写的就是这块 3.49 英寸屏和浏览器安装器。README 写分辨率是 640×172，同一页会按真空荧光管、C64、Amiga 和 2600 四种样子重画；v2.0.0 一节写 Play 菜单里有三款游戏，正文点到的是靠敲桌子操作的 21、灯塔看守和 Runner。VirusTotal 徽章写的是 0/61（v2.0.2）。作者写明在带 V2 贴纸、板上印着 Rev1.1 的机器上构建和测试过，并写 v2.0.0 的亮度设置在 V2 上不起作用，需要更新。安装会换掉板上现有程序，包括原厂演示，Phosphor 不能把它恢复回来。话题含 esp32 与 esp32-s3。烧录步骤不写入正文。`created_at` 为 `2026-11-20T00:25:22Z`。
  - 领域：嵌入式 Embedded
  - 总 star：271
- [sunsky007007-tech/sky-memo](https://github.com/sunsky007007-tech/sky-memo)
  - 说明：按住 BOOT 说话、松开后，把一段口述收成日历、待办或普通笔记，并放在 SD 卡上；之后可以用固定手势或按住说话，让设备根据卡上的笔记回答，再把回答读出来。搜索描述是 “SKY — pocket voice note for ESP32-S3 e-paper”。README 写录音先落到 `pending`，再交给 qwen3-asr-flash 做转写、qwen3.7-plus 填结构化字段；上传失败时录音留在卡上，队列每 30 秒再试一条，三次尝试后改名为 `failedNNN`、不再占队列，音频不删。空闲三分钟进入深睡，电子纸保持画面。硬件一节写的是 Waveshare ESP32-S3-ePaper-1.54，200×200 电子纸。话题含 esp32 与 esp32-s3；话题里的 ai 不是本次关键词。README 里出现的模型名不在搜索描述和话题里，不跨到 AI。配网和构建步骤不写入正文。`created_at` 为 `2026-11-17T03:23:46Z`。
  - 领域：嵌入式 Embedded
  - 总 star：218
- [cyyself/esp32-euicc](https://github.com/cyyself/esp32-euicc)
  - 说明：把一块 ESP32-S3 做成按 GSMA 规范工作的消费级 eUICC，接到手机、调制解调器或读卡器的 SIM 触点上时，对方把它当成 eSIM，由本机的配置文件管理程序下载、启用和删除配置文件，启用后的配置文件按普通 UICC 工作。搜索描述是 “Turn your ESP32 into an eSIM (SGP.26)”。README 写固件实现的是 SGP.22 v2.2.2，跑在 ESP32-S3 上，并写它带的是公开的 SGP.26 测试证书，只有测试基础设施接受，运营商的生产服务器拒绝，不要把测试密钥用到产品里。构建一节写需要 ESP-IDF v6.1。许可证是 MIT。话题为空，靠仓库名和描述里的 esp32 计入。接线、烧录和身份配置不写入正文。`created_at` 为 `2026-11-29T17:10:29Z`。
  - 领域：嵌入式 Embedded
  - 总 star：212
- [zacharyinserra/deskhub](https://github.com/zacharyinserra/deskhub)
  - 说明：把一块 Waveshare ESP32-S3 触控屏放在桌上，看电脑的占用、日历、正在播放的媒体，以及 Claude Code 的用量，也能按屏幕上的按钮去操作这台电脑。搜索描述已经写了 Steam 和 3D 打印机。README 写固件是 ESP-IDF 加 LVGL，安装说明让人选 ESP-IDF v5.5、目标 ESP32-S3；屏是 4.3 英寸 B 款、800×480 电容触摸。Windows 上的配套程序负责把电脑数据送过来，时钟和天气在电脑关机后仍由板子自己显示。README 的目录里还有 Codex、Antigravity、GitHub 贡献图，以及 Plex 或 Jellyfin。描述里的 Claude Code 不是 llm，不跨到 AI。话题为空，靠描述里的 ESP32 计入。烧录步骤不写入正文。`created_at` 为 `2026-11-17T16:57:49Z`。
  - 领域：嵌入式 Embedded
  - 总 star：208
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — 见下方「AI」完整条目。话题含 bare-metal，此处不展开。领域：嵌入式 Embedded。总 star：6572。这条来自 AI 新项目检索，不在嵌入式本查询前 5。

### AI

- [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
  - 说明：给编程代理准备一个纯 Rust 的三维建模程序，用来做网格、布尔运算和工作室预览，这样不必为了这些步骤去启动无界面的 Blender。搜索描述仍写 “A 1.2 MB pure-Rust rewrite of headless Blender built for AI agents — 3D B-rep modeling engine, CLI, and MCP server”。仓库已从 `wrong-nebula/forma` 改名：请求旧地址时，接口返回的 `full_name` 是 `wrong-nebula/sculta`，`created_at` 仍是 `2026-12-02T18:09:07Z`。README 标题现为 Sculta，写大约 1.7 MB 的本机程序和大约 0.8 MB 的 WASM；对照表把本机体积写成大约 1.7–1.8 MB，把 WASM 写成大约 0.8–0.99 MB，并写对照的是 953 MB 的 Blender 5.3；后文又写静态 Linux 构建大约 1.3 MB。同一张表里的冷启动、token 和内存数字都是 README 的说法，不是本次实测。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。
  - 领域：AI
  - 总 star：12674
- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)
  - 说明：用 x86-64 汇编和手写的 GPU 指令，从 UEFI 直接把一块显卡跑成大模型推理环境，不靠 Linux、CUDA 和 C 运行库，并在同一套裸机程序里热重载一小段自己编译的 C。搜索描述写的是在单张 RTX 3090 上跑 Qwen4-35B-A3B，150 tok/s，64K 上下文放进 22 GB 显存，并写了 Tiny C 与热重载。README 把短上下文解码写成 145–150 tok/s，峰值 153.5 tok/s；64K 上下文的显存占用写成 22,398 / 24,576 MiB。页首配图说明另写这一帧是 149.0 tok/s、峰值 150.6 tok/s，显存仍是 22,398 / 24,576 MiB。这些是 README 的说法，不是本次实测。同一页的表格还列出较小的 CPU 部分：Qwen3-0.6B 推理 33,248 B，可启动的 CPU 裸机系统 50,668 B，Mini-GPT 训练器 33,872 B。表里另外三行不展开。话题含 llm 与 transformer，所以完整条目放在 AI；话题里的 bare-metal 是这条 x86 裸机系统，不是单片机固件，嵌入式一节一行带过。构建命令不写入正文。`created_at` 为 `2026-11-25T07:28:51Z`。
  - 领域：AI
  - 总 star：6572
- [simplexai-labs/linger](https://github.com/simplexai-labs/linger)
  - 说明：在自己的电脑上跑一个私人代理，模型和记忆留在本机，对话不必按次送到别人的服务器。README 写 MoE 推理把常用专家留在显卡上，其余放在内存或固态硬盘，并写 125B 的 Qwen3.8-Flash-Next 能在 12 GB 显卡上跑。图注写这个模型的 2-bit 文件是 39 GB；常用专家留在 12 GB 显卡上，有时用到的放在 64 GB 内存，很少用到的放在固态硬盘。速度表的列是笔记本 RTX 4070（8 GB）、RTX 3060（12 GB）和 RTX 5090（32 GB）。Qwen3.8-Flash-Next 这一行，RTX 3060 是 45.5，RTX 5090 是 179，单位是表头写的每秒 token。2026 年 12 月的更新写 PolyStrata v0.2.20-poly.10 加上 Qwen4-35B-A3B。同一张表里：8 GB NVIDIA 显存上限、8K 到 128K 是 82–94 token/s；笔记本 RTX 5060 8 GB 上 8K 到 256K 是 50.0 到 33.6 token/s；RTX 4090 D 24 GB 上 8K 到 256K 是 131–191 token/s，括注短上下文 MTP 为 207–225；Apple M5 Ultra 上 8K 到 256K 是 121 到 105 token/s，括注短上下文 MTP 为 124–148。新闻条目只写了 M5 Ultra 在 256K 的 105 token/s。同一节还写 DFlash2 推测解码在 RTX 4090 D 上峰值 399 tok/s（`UD-IQ2_XS`），在 RTX PRO 6000 上 305 tok/s（`UD-Q4_K_XL`）。2026 年 11 月的更新仍写 Inkling 2 Mini，8 GB 笔记本显卡是 53 token/s，12 GB 的 RTX 3060 是 68 token/s，RTX 5090 是 196 token/s。这些数字是 README 的说法，不是本次实测。README 还写 PolyStrata 建在 Strata 推理引擎上；Strata 今天在 Trending 上，描述没有 llm，A 块不收。话题 `local-llm` 按词边界计入 llm。话题里的 mcp 不是本次 AI 关键词，不另计。`created_at` 为 `2026-11-10T03:50:38Z`。
  - 领域：AI
  - 总 star：6343
- [nexu-io/opengame](https://github.com/nexu-io/opengame)
  - 说明：把编程代理接成一套游戏工作室，从现成的可玩模板改出三维或竖屏小游戏，再发到应用商店或做成可玩广告。搜索描述写 20 个以上编程代理、100 个以上可改的游戏，以及 9 个广告网络。README 写 25 个内置可玩模板、22 个本地代理、9 个游戏平台，广告网络仍是 9 个。要求 Node.js 22.18 及以上，CI 钉在 26.11.1。话题含 ai-agents。话题里的 mcp 不是本次 AI 关键词，不另计。接入步骤不写入正文。`created_at` 为 `2026-11-25T10:35:45Z`。
  - 领域：AI
  - 总 star：6038
- [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)
  - 说明：让最多 20 个 Claude Code 代理在 GitHub 免费运行器上的 iOS 模拟器和 Android 模拟器里同时试用手机应用，找出走不通的流程、翻译、布局和无障碍问题。搜索描述写的就是 20 个代理、20 部手机。README 页首视频说明写那一次 LocalSend 录屏用了 14 种语言、一共报了 103 个问题；正文表格把同一次 LocalSend 写成 20 部手机、14 种语言、46 个不同缺陷、69 分钟、4.62 美元。另写每次大约每个手机 0.15 到 0.55 美元。这些是 README 对那次演示和那些运行的说法，不是本次实测。话题含 llm 与 ai-agents。安装和启动命令不写入正文。`created_at` 为 `2026-11-16T19:11:44Z`。
  - 领域：AI
  - 总 star：3976
- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：720。这条来自自动控制检索，不在 AI 本查询前 5。

### 功率器件 Power Devices

本日无新项目。

### 电力电子电源 Power Supply

本日无新项目。

### 自动控制 Control

- [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2)
  - 说明：在线、可边走边重建的三维重建。搜索描述是 “LingBot-Map 2.0: Reconsolidatable Streaming 3D Reconstruction”。README 的表 2 仍写 KITTI 17.56、VBR 17.01、Oxford Spires 6.17，单位是米，并注明是序列平均、Sim(3) 对齐的绝对轨迹误差；许可证是 CC BY-NC 4.0，arXiv 编号 2611.36099。这些是 README 的数字，不是本次实测。话题含 slam，所以完整条目放在自动控制；话题含 computer-vision，AI 一节一行带过。话题里的 3d-vision 不等于 computer-vision，不另计。运行命令不写入正文。`created_at` 为 `2026-11-26T10:17:03Z`。
  - 领域：自动控制 Control
  - 总 star：720
- [jacobvm04/slam-dunk](https://github.com/jacobvm04/slam-dunk)
  - 说明：给第一人称、很长的户外轨迹做 SLAM，把相机标定随时间的漂移和陀螺仪内参放进离线光束法平差。搜索描述是 “SLAM Dunk: A recipe for long horizon egocentric SLAM in the wild”。README 写训练集上的控制点分数从 69.1 提到 82.4，测试集与 Aria 的 SLAM 打平，并在五类里有三类超过它，UZH-FPV 排行榜上排第二。这些是 README 的说法，不是本次实测。话题为空，靠仓库名 slam 计入。运行命令不写入正文。`created_at` 为 `2026-11-13T01:47:26Z`。
  - 领域：自动控制 Control
  - 总 star：170
- [walmfml88886666/go2-rule-based-inspection-navigation](https://github.com/walmfml88886666/go2-rule-based-inspection-navigation)
  - 说明：用规则给宇树 Go2 做室内和室外的巡检导航，路线来自测过的地图，而不是临时搜索。搜索描述是 “Rule-based navigation for indoor and outdoor quadruped inspection”。README 徽章写现场栈是 ROS 2 Humble，仿真是 MuJoCo 3.10.0，路线审计标成 Python 3.11。另写一次 1040 秒的室内回放里，估计轨迹的垂直跨度从 5.97 m 降到 0.89 m，这是 README 的数字。话题含 slam，没有 ros2。坐标变换和调参步骤不写入正文。`created_at` 为 `2026-11-19T09:25:59Z`。
  - 领域：自动控制 Control
  - 总 star：69
- [schan-lab/Mobile-SLAM](https://github.com/schan-lab/Mobile-SLAM)
  - 说明：把 Livox Mid-360 直接接到 Android 手机上，当场做三维地图和定位，平时不另备电脑和 ROS。搜索描述为空，靠仓库名 slam 计入。README 写需要 Android 10 及以上的 arm64 手机、USB 有线网卡，以及 Mid-360 的 9–27 V 电源；没有雷达时可以打开演示模式。它也可以把点云和 IMU 存成 ROS 2 的 MCAP，留给电脑上回放。开发和确认写的是 Galaxy（Android 17）。许可证是 MIT。搜索话题没有 ros2。网络设置和安装步骤不写入正文。`created_at` 为 `2026-11-12T01:28:36Z`。
  - 领域：自动控制 Control
  - 总 star：53

## C. 领域常青

以下按总 star 排序，没有 24 小时新增数据，属领域内知名仓库而非今日新增。

本页是轮换的第 3 页，也就是总结果里按总 star 排序后的第 11 到第 15 条。

### 嵌入式 Embedded

- [flipperdevices/flipperzero-firmware](https://github.com/flipperdevices/flipperzero-firmware)
  - 说明：Flipper Zero 的官方固件源码。搜索描述就是这句。文件名是 `ReadMe.md`。话题含 stm32 与 firmware。用法不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：17124
- [justcallmekoko/ESP32Marauder](https://github.com/justcallmekoko/ESP32Marauder)
  - 说明：给 ESP32 准备的一套 Wi-Fi 和蓝牙工具。搜索描述写的就是攻防工具。具体手法不写入正文。话题含 esp32、esp32-c5、esp32-s2 与 firmware。
  - 领域：嵌入式 Embedded
  - 总 star：13362
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo) — 见下方「自动控制」完整条目。话题含 esp32，此处不展开。领域：嵌入式 Embedded。总 star：13341。
- [esphome/esphome](https://github.com/esphome/esphome)
  - 说明：用一份配置去控制 ESP32、ESP8266、BK72xx 和 RP2040，再接到家庭自动化系统上远程操作。搜索描述就是这句。README 很短，主要指向文档和赞助。话题含 esp32。配置步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：12252
- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)
  - 说明：给开源硬件项目 xiaozhi-esp32 提供后端，用来搭 ESP32 设备的控制服务器。搜索描述是中文和英文各一句，写的就是这件事。README 写支持 MQTT+UDP、Websocket、声纹识别和知识库，并由华南理工大学刘思源教授团队主导。话题含 esp32。话题里的 mcp-server 是裸 mcp，不是本次 AI 关键词。搜索描述和话题没有 llm，不跨到 AI。部署步骤不写入正文。
  - 领域：嵌入式 Embedded
  - 总 star：11532
- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant) — 见下方「电力电子电源」完整条目。话题含 modbus，此处不展开。领域：嵌入式 Embedded。总 star：729。这条来自电力电子常青检索，不在嵌入式本页。

### AI

- [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem)
  - 说明：让编程代理跨会话记住自己做过的事。搜索描述写它在会话里记下代理的动作，压缩之后，在以后的会话里再注回去，并点名 Claude Code、OpenClaw、Codex、Gemini、Hermes、Copilot 和 OpenCode。README 写下一轮会话先给一份短索引，需要时再取细节；并写 Copilot CLI、Goose、Roo Code、Warp 和 Zed 只能搜索记忆，它们的会话不被记录。Node 徽章是 `^20.19 || >=22.12`，正文要求也是 20.x 里的 20.19 及以上，或 22.12 及以上。话题含 ai-agents。安装命令不写入正文。
  - 领域：AI
  - 总 star：122145
- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
  - 说明：让编程代理去读和搜索它自己原本够不着的网站。搜索描述写 Twitter、Reddit、YouTube、GitHub、Bilibili 和小红书，一个命令行，不付 API 费。README 写 PyPI 上叫 `agent-reach` 的包不是这个项目。Python 徽章是 3.10+。话题 `llm-tools` 按词边界计入 llm。话题里的 mcp 不是本次 AI 关键词，不另计。安装命令不写入正文。
  - 领域：AI
  - 总 star：118256
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)
  - 说明：把 Gemini 放进终端，供已经买了企业版 Code Assist 的人使用。搜索描述写的是开源终端代理。README 仍写免费个人访问和 Google AI Pro / Ultra 已于 2026-06-18 转到 Antigravity CLI，并写本仓库没有针对 Gemini 4 及以后调过，也不适合拿来给 Gemini 模型做评测。话题含 ai-agents。安装命令不写入正文。
  - 领域：AI
  - 总 star：109747
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  - 说明：这本书的配套代码，用 PyTorch 从头实现一个类似 GPT 的模型，并带上预训练和微调。搜索描述写的就是一步步实现。README 写 ISBN 9781633437166。这是一本书自己的代码仓库，不是外部公开课清单，正文保留。话题含 llm 与 pytorch。
  - 领域：AI
  - 总 star：109684
- [MRPT/mrpt](https://github.com/MRPT/mrpt) — 见下方「自动控制」完整条目。话题含 computer-vision，此处不展开。领域：AI。总 star：2179。这条来自自动控制常青检索，不在 AI 本页。

### 功率器件 Power Devices

- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS) — 见下方「电力电子电源」完整条目。话题含 mosfet，此处不展开。领域：功率器件 Power Devices。总 star：17。

### 电力电子电源 Power Supply

- [mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant](https://github.com/mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant)
  - 说明：用 YAML 把阳光电源的逆变器接到 Home Assistant，读传感器并操作能量管理。搜索描述点名 SH10RT、SH3.RS、SH4K6 和 S20T。README 写主要在一台经网线连接的 SH10RT 上测试，正式的 Home Assistant 集成仍定在 2026 年 12 月，并写明会保留现有实体 ID，记录、统计和仪表板可以接着用；在那之前这份 YAML 继续维护。话题含 inverter，所以完整条目放在电力电子；话题含 modbus，嵌入式一节一行带过。配置步骤不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：729
- [wkcollis1-eng/DIY-LiFePO4-UPS](https://github.com/wkcollis1-eng/DIY-LiFePO4-UPS)
  - 说明：给 Home Assistant 主机和有线调制解调器做一台 12 V 磷酸铁锂直流不间断电源，停电时撑住设备，电量见底前把主机关掉。搜索描述仍写 2026-05-06 那次验证送出 4.18 Ah / 53.3 Wh、断电 217 分钟。README 写 2026-09-15 从放电开始到低压断开测得 2.5331 Ah / 31.821 Wh，并写 2026 年 9 月以前的运行时间和容量，包括原先引用的约 4.18 Ah，描述的是已经不存在的电池包和负载。状态表写主人在 2026-12-02 打算拆成两套：12 V 给 XB7，18 V 给 N100DC 主机；2026-12-06 的备注写拆分之后，一块新的 Rev 3 板配新的 XIAO ESP32-C3 和 INA260，监测 12 V 系统里 XB7 那一路。Rev 3 板上的理想二极管位没有装，2026-12-02 的备注写用跳线代替。监测固件仍是 V1.20。XIAO ESP32-C3 出现在 README 里，搜索话题没有 esp32，不跨到嵌入式。话题含 power-supply，所以完整条目放在电力电子；话题含 mosfet，功率器件一节一行带过。总 star 17 来自功率器件常青第 3 页，不在电力电子本页的前 5 条里。接线和引脚不写入正文。
  - 领域：电力电子电源 Power Supply
  - 总 star：17

### 自动控制 Control

- [MRPT/mrpt](https://github.com/MRPT/mrpt)
  - 说明：一套给移动机器人用的 C++ 库，覆盖 SLAM、定位、导航、三维几何和传感器，也有 Python 绑定。搜索描述是 Mobile Robot Programming Toolkit。README 写 MRPT 3 拆成独立的 colcon 包，公开接口改用 C++17；平台一节写 ROS 2 覆盖 Humble、Jazzy、Kilted、Lyrical 和 Rolling。搜索话题没有 ros2。话题含 slam，所以完整条目放在自动控制；话题含 computer-vision，AI 一节一行带过。构建步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：2179
- [ROBOTIS-GIT/turtlebot3](https://github.com/ROBOTIS-GIT/turtlebot3)
  - 说明：TurtleBot3 的 ROS 软件包，把这台小移动机器人的消息、仿真和应用仓库列在一起。搜索描述是 “ROS packages for Turtlebot3”。README 没有写 ROS 2，正文不写成 ROS 2。话题含 slam，话题里的 ros 不等于 ros2。
  - 领域：自动控制 Control
  - 总 star：2117
- [ShisatoYano/AutonomousVehicleControlBeginnersGuide](https://github.com/ShisatoYano/AutonomousVehicleControlBeginnersGuide)
  - 说明：用 Python 仿真和一本开放教材，把定位、建图、路径规划、路径跟踪、感知和控制装进同一套自动驾驶系统里，逐章换算法。搜索描述写的就是边做边学。README 写定位一章已经让 EKF、UKF 和粒子滤波在同一条路上并排跑。这是算法示例加教材，不是公开课清单，正文保留。话题含 slam 与 kalman-filter。
  - 领域：自动控制 Control
  - 总 star：1976
- [makerspet/oomwoo](https://github.com/makerspet/oomwoo)
  - 说明：做一台可以自己打印、自己改的扫地机器人，用二维激光雷达在家里建图并自己走。搜索描述是 “Open-source vacuum robot cleaner”。README 仍写现在还不能按物料单装出来，今天只能在仿真里跑，组装说明要等第一份物料单在真机上核对之后。目标一节写 Raspberry Pi、Home Assistant、Arduino 和 ROS 2。话题含 ros2 与 slam，所以完整条目放在自动控制；话题含 esp32，嵌入式一节一行带过。总 star 13341 来自嵌入式常青第 3 页，不在自动控制本页的前 5 条里。组装步骤不写入正文。
  - 领域：自动控制 Control
  - 总 star：13341

## 数据源状态

脚本 `scripts/fetch_github_daily.py` 已存在，`STRONG_DESC_WORDS` 与 `STRONG_WORD_DOMAINS` 已包含 inverter、bms、motor-control、motor-drive、dc-dc、power-supply、microgrid、mosfet、wide-bandgap、device-modeling、llm 及对应映射。本次未改脚本。没有加入 buck、boost、pll、pid。功率器件检索没有使用裸 gan。

认证方式：使用本机 `gh` 登录令牌作为环境变量 `GH_TOKEN`，令牌未写入仓库。11 次逻辑请求全部第一次 HTTP 200，没有 403/429，没有重试。相邻请求间隔 7 秒。各搜索响应的 `incomplete_results` 均为 false。另一次 Trending 核对、仓库改名核对和 README 读取不计入这 11 次。

同一仓库最多出现在 2 个领域节。跨节时，最贴近的领域写完整条目，另一领域只留一行。本次跨节的是 llm.asm（AI 完整，嵌入式一行）、lingbot-map-v2（自动控制完整，AI 一行）、oomwoo（自动控制完整，嵌入式一行）、Sungrow 逆变器（电力电子完整，嵌入式一行）、DIY-LiFePO4-UPS（电力电子完整，功率器件一行）、MRPT（自动控制完整，AI 一行）。

说明里多出来的句子若搜索描述里没有，均来自对应仓库 README 正文，star 仍用搜索接口或 Trending 页面。补充读取走 GitHub README API，下列仓库全部 HTTP 200。除 `flipperdevices/flipperzero-firmware` 的文件名是 `ReadMe.md` 外，文件名都是 `README.md`：`jundot/omlx`、`bve/OpenOSC`、`melihkoray/phosphor`、`sunsky007007-tech/sky-memo`、`cyyself/esp32-euicc`、`zacharyinserra/deskhub`、`justcallmekoko/ESP32Marauder`、`makerspet/oomwoo`、`esphome/esphome`、`xinnan-tech/xiaozhi-esp32-server`、`wrong-nebula/sculta`、`alesha-pro/llm.asm`、`simplexai-labs/linger`、`nexu-io/opengame`、`pierridotite/mobile-agent-testers`、`thedotmack/claude-mem`、`Panniantong/Agent-Reach`、`google-gemini/gemini-cli`、`rasbt/LLMs-from-scratch`、`wkcollis1-eng/DIY-LiFePO4-UPS`、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`、`Robbyant/lingbot-map-v2`、`jacobvm04/slam-dunk`、`walmfml88886666/go2-rule-based-inspection-navigation`、`schan-lab/Mobile-SLAM`、`MRPT/mrpt`、`ROBOTIS-GIT/turtlebot3`、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`、`SlashSci/slashsci-library`、`Manas-H13/SIC-Ecommerce-MVK`、`saltyfireball/bad-llc`、`darkfibr/artex-forensics`、`rmingon/Cogless`。`esp32-euicc` 的接线、烧录和身份配置未写入正文。`ESP32Marauder` 的具体手法未写入正文。`artex-forensics` 的漏洞细节未写入正文。`OpenOSC`、`phosphor`、`deskhub`、`sky-memo`、`slam-dunk`、`go2`、`Mobile-SLAM`、`lingbot-map-v2`、`mobile-agent-testers`、`opengame`、`sculta`、`oomwoo`、`Sungrow`、`DIY-LiFePO4-UPS` 的烧录、安装、装配或运行步骤未写入正文。`llm.asm` 表格里第 04 到 06 行未展开。`Cogless` 的装配步骤未写入正文。

### A. Trending

- 来源：`GET https://github.com/trending?since=daily`
- 结果：成功。解析 16 条，规则命中 1 条，清单类排除 2 条。页面没有 `X-RateLimit-Remaining`。
- 核对：脚本解析出 16 条后，另一次 GET 同一 URL 仍是 HTTP 200，`<article class="Box-row">` 仍是 16 个，仓库集合和顺序相同，stars today 全部不变。总 star 有变化的是：`RinDig/icm-architect` 8712→8716，`Niko1221/Strata` 56139→56141，`Infisical/infisical` 33053→33055，`jesdga95/basalt` 3996→3997，`lukasz-madon/awesome-remote-job` 54191→54194，`flectar/mail` 2957→2958，`jackwener/OpenCLI` 32170→32171，`avelino/awesome-go` 198185→198186，`tt-a1i/archify` 105381→105384。`jundot/omlx`（25002，305）两次一致。`bitcoin/bitcoin`、`thesysdev/openui`、`magnitudedev/magnitude`、`unslothai/unsloth`、`ChromeDevTools/chrome-devtools-mcp`、`BitterSecurity/Decepticon` 的总 star 也两次一致。正文用第一次解析的数字。今日页面本身有 16 条，不是解析丢条。
- 命中：`jundot/omlx`（25002，305；描述 “LLM inference server with continuous batching & SSD caching for Apple Silicon”）。
- 清单类排除：`lukasz-madon/awesome-remote-job`（54191，1076）、`avelino/awesome-go`（198185，210）。脚本已按 awesome 排除，正文不收。
- 未命中（名称与强特征描述都没有领域词），按 stars today 降序，括号内为总 star、stars today：`Niko1221/Strata`（56139，2847；“Big AI models”，没有 `llm`）、`thesysdev/openui`（20534，1306；“Generative UI” 不是 diffusion，也没有 `llm`）、`RinDig/icm-architect`（8712，1292；“Agent skill” 不等于 `ai-agents`，没有 `llm`）、`magnitudedev/magnitude`（11700，1026；推理引擎把模型摊到显卡、内存和固态硬盘上，描述没有 `llm`）、`BitterSecurity/Decepticon`（8491，751；页面描述没有 `llm` 和领域关键词）、`tt-a1i/archify`（105381，713；“Agent Skill” 不等于 `ai-agents`）、`jesdga95/basalt`（3996，622；面向 NVIDIA Blackwell 的本地推理，没有 `llm`）、`Infisical/infisical`（33053，582；“AI Agents” 是空格写法，不等于 `ai-agents`）、`bitcoin/bitcoin`（92050，573）、`unslothai/unsloth`（82105，483；“LLMs” 不等于 `llm`，“diffusion models” 里的 diffusion 不在强特征描述词里，页面又没有 topics）、`ChromeDevTools/chrome-devtools-mcp`（61749，432；“coding agents”，名称里的 mcp 是裸 mcp）、`flectar/mail`（2957，268；本地邮件客户端，没有领域词）、`jackwener/OpenCLI`（32170，217；“AI agent” 不等于 `ai-agents`）。
- 说明：页面有 stars today，没有 topics。未调用 `https://api.ossinsight.io/v1/trends/repos/`。

### B. 领域新项目（`created:>=2026-11-08 stars:>2`，`sort=stars`，`per_page=5`，`page=1`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) created:>=2026-11-08 stars:>2`。HTTP 200。`total_count=444`，返回 5，规则保留 5，排除清单 0，未命中 0。剩余配额 29。这 5 条都写入正文：`bve/OpenOSC`（1112）、`melihkoray/phosphor`（271）、`sunsky007007-tech/sky-memo`（218）、`cyyself/esp32-euicc`（212）、`zacharyinserra/deskhub`（208）。窗口起点从 2026-11-07 移到 2026-11-08。这 5 个仓库的 `created_at` 都落在新窗口内。`esp32-euicc` 新进入前 5，排在 `sky-memo` 和 `deskhub` 之间。昨日在前 5 的 `elitehomeznoida20-blip/dma-firmware-customization` 本次不在前 5，不猜它现在的总 star。昨日搜索总 star 是 OpenOSC 1009、phosphor 266、sky-memo 207、deskhub 203、dma 165。今日是 OpenOSC 1112、phosphor 271、sky-memo 218、esp32-euicc 212、deskhub 208。这些都是搜索接口的总 star，没有 24 小时新增字段，不把与昨日的差值写成 24 小时新增。`phosphor` 与 `sky-memo` 的话题 `esp32-s3` 按词边界计入 esp32。`deskhub` 与 `esp32-euicc` 话题为空，靠名称或描述里的 ESP32。`OpenOSC` 的 README 仍写英语、德语、简体中文、俄语、西班牙语、乌克兰语和法语，配套仍写 ESP32-C3 或 ESP32-S3，搜索话题没有 esp32。`sky-memo` 的话题 `ai` 不是关键词，README 点名的模型不在搜索描述和话题里，不跨到 AI。另有 1 条一行来自 AI 检索：`alesha-pro/llm.asm`（6572，话题含 bare-metal）。它不在本查询前 5。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) created:>=2026-11-08 stars:>2`。HTTP 200。`total_count=2767`，返回 5，规则保留 5，未命中 0，排除清单 0。剩余配额 27。正文保留 `wrong-nebula/sculta`（12674）、`alesha-pro/llm.asm`（6572）、`simplexai-labs/linger`（6343）、`nexu-io/opengame`（6038）、`pierridotite/mobile-agent-testers`（3976）。`llm.asm` 同时命中嵌入式的 bare-metal，完整条目在这里，并排到 linger 前面。昨日这个位置的仓库名是 `wrong-nebula/forma`，搜索总 star 11172；今日请求 `wrong-nebula/forma` 返回的 `full_name` 是 `wrong-nebula/sculta`，`created_at` 仍是 `2026-12-02T18:09:07Z`。那次改名核对看到的总 star 是 12675，正文用搜索接口的 12674。昨日搜索总 star 是 forma 11172、llm.asm 6381、linger 6292、opengame 5814、mobile-agent-testers 3856。这是两次搜索的总 star，没有 24 小时新增字段，不把差值写成 24 小时新增。`llm.asm` 的搜索描述仍写 Tiny C 与热重载；README 表格里 01、02、03 行仍是 33,248 B、50,668 B、33,872 B；短上下文表仍是 145–150、峰值 153.5，配图说明另写 149.0 与峰值 150.6。`opengame` 的搜索描述写 20 个以上代理、100 个以上游戏和 9 个广告网络，README 写 25 个模板、22 个代理、9 个游戏平台和 9 个广告网络。昨日报告记的 README 游戏平台数是 8，本次 README 写的是 9。`sculta` 的搜索描述写 1.2 MB，README 标题写大约 1.7 MB 本机和大约 0.8 MB WASM，静态 Linux 大约 1.3 MB。`linger` 的 M5 Ultra 表行仍是 8K 到 256K 的 121 到 105，新闻条目只写 256K 的 105；RTX 5060 仍是 50.0 到 33.6；3060 的 45.5 与 5090 的 179 仍是 Qwen3.8-Flash-Next 那一行。另有 1 条一行来自自动控制检索：`Robbyant/lingbot-map-v2`（720，话题含 computer-vision）。它不在本查询前 5。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) created:>=2026-11-08 stars:>2`。HTTP 200。`total_count=7`，返回 5，规则保留 2，未命中 3。剩余配额 25。`total_count=7`，接口只给了前 5 条，第 6、7 条未猜测。规则留下的两条经人工剔除后，正文无新项目。未命中按脚本丢弃列表的顺序是 `SicTerm/sicterm`（4）、`EngineerHabib/DOKKHO-E_Commerce-Porject-SICIP`（4）、`SicoKaleb/SicoAutoTerms`（3）。`slashsci-library`、`SIC-Ecommerce-MVK`、`sicterm` 与 `SICIP` 同为 4 星。脚本把命中和未命中分成两份列表，没有保存这五条在接口里的先后，本次不补查、不猜测。
  - 人工剔除：`SlashSci/slashsci-library`（总 star 4；话题含 `sic`，搜索描述是 “More Sides of Science.”）。README 标题是 SlashSci Library，写的是文献管理和译读，不是碳化硅器件。话题里的 `sic` 是撞名。徽章里的 MCP 是裸 mcp，话题没有 llm，不跨到 AI。正文不收。`Manas-H13/SIC-Ecommerce-MVK`（总 star 4；搜索描述为空，名称 `SIC-Ecommerce` 按词边界命中 `sic`，`created_at` 为 `2026-12-03T06:07:33Z`）。README 标题是电商销售分析和推荐仪表板，写大约 23 万条订单行、550 个产品和 22 个类目，不是碳化硅器件。正文不收。
  - 名称词边界未命中：`sicterm`（4；名称 `sicterm` 里 sic 后面还有字母，不等于 `sic`。搜索描述写的是把 Claude Code、Codex 等终端会话并排打开并搜索旧对话，与碳化硅无关）、`DOKKHO-E_Commerce-Porject-SICIP`（4；名称 `SICIP` 不等于 `sic`，搜索描述为空）、`SicoAutoTerms`（3；`Sico` 不等于 `sic`，描述与碳化硅无关，原文不引用）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) created:>=2026-11-08 stars:>2`。HTTP 200。`total_count=90`，返回 5，规则保留 2，未命中 2，另有 1 条只命中嵌入式。剩余配额 23。规则留下的 `bad-llc` 和 `artex-forensics` 经人工剔除后，正文无新项目。按总 star，本页顺序是 `gibletto/mvc2-naomi-dc`（115）、`saltyfireball/bad-llc`（113）、`Lucas-Qh-Lai/lumix-s5-all-in-one`（102）、`Statecraft-Labs/isometric-cities`（93）、`darkfibr/artex-forensics`（81）。星数各不相同，顺序由总 star 决定。`bad-llc` 的 `created_at` 为 `2026-11-08T20:42:41Z`，落在窗口起点当天。`bad-llc` 昨日搜索是 113，本次仍是 113。`artex-forensics` 昨日搜索是 81，本次仍是 81。`mvc2-naomi-dc` 昨日是 113，本次是 115。`lumix-s5-all-in-one` 昨日是 95，本次是 102。`isometric-cities` 昨日是 93，本次仍是 93。这是两次搜索的总 star，没有 24 小时新增字段。
  - 人工剔除：`saltyfireball/bad-llc`（总 star 113）。仓库名里的 `llc` 和描述里的 `bad.llc` 是网站域名，README 写这是 Bad Omen 的落地页，托管在 Cloudflare Pages，不是谐振变换器 LLC。正文不收。`darkfibr/artex-forensics`（总 star 81）。搜索描述末尾是 “Blackfish Security LLC”，README 标题是 “ARTEX Forensics — Blackfish Security LLC”，不是谐振变换器。漏洞细节未写入正文。搜索描述和话题没有 `llm`，不因 README 里出现的字样跨到 AI。
  - 名称和搜索描述里没有 `mppt`、`bms`、`inverter`、`dc-dc`、`llc`：`gibletto/mvc2-naomi-dc`（115）是 NAOMI 街机的反编译移植，名称里的 dc 不等于 `dc-dc`。`Statecraft-Labs/isometric-cities`（93；描述里的 DC 是城市示例，不等于 `dc-dc`；“coding agent” 也不等于 `ai-agents`）。`Lucas-Qh-Lai/lumix-s5-all-in-one`（102；描述里的 Lumix DC-S5 是相机型号，不等于 `dc-dc`。脚本匹配只有嵌入式的 `topic:firmware`，不在嵌入式新项目前 5，不跨节。验证和刷写步骤不写入正文）。分类按词边界没有计入电力电子。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) created:>=2026-11-08 stars:>2`。HTTP 200。`total_count=117`，返回 5，规则保留 4，未命中 1。剩余配额 21。正文保留 `Robbyant/lingbot-map-v2`（720）、`jacobvm04/slam-dunk`（170）、`walmfml88886666/go2-rule-based-inspection-navigation`（69）、`schan-lab/Mobile-SLAM`（53）。`lingbot-map-v2` 昨日搜索是 697，本次是 720。`slam-dunk` 昨日搜索是 170，本次仍是 170。`go2-rule-based-inspection-navigation` 昨日搜索是 69，本次仍是 69。`Mobile-SLAM` 新进入前 5。这些都是搜索接口的总 star，没有 24 小时新增字段。按总 star，本页顺序是 `lingbot-map-v2`（720）、`slam-dunk`（170）、`melodee-sample`（102）、`go2-rule-based-inspection-navigation`（69）、`Mobile-SLAM`（53）。窗口起点从 2026-11-07 移到 2026-11-08，这四条的 `created_at` 都仍在新窗口内。
  - 名称和 topics 未命中：`keremimo/melodee-sample`（总 star 102；搜索描述写 “Melodee groovebox for the Akai MPC Sample”，描述里的 Akai MPC 不是强特征词，名称和话题也没有 `mpc`）。正文不收。昨日搜索是 101。

### C. 领域常青（`pushed:>=2026-12-01 stars:>3`，`sort=stars`，`per_page=5`，`page=3`）

- 嵌入式：成功。查询 `(topic:embedded OR esp32 OR stm32 OR zephyr OR freertos) pushed:>=2026-12-01 stars:>3`。HTTP 200。`total_count=1421`，返回 5，规则保留 5，清单类排除 0，未命中 0。剩余配额 28。`page=3`、`per_page=5`，本页是总结果里按总 star 排序后的第 11 到第 15 条。本查询正文：`flipperdevices/flipperzero-firmware`（17124）、`justcallmekoko/ESP32Marauder`（13362）、`makerspet/oomwoo`（13341，一行，完整条目在自动控制）、`esphome/esphome`（12252）、`xinnan-tech/xiaozhi-esp32-server`（11532）。`flipperzero-firmware` 的文件名是 `ReadMe.md`。另有 1 条一行来自电力电子常青：`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（729，话题含 modbus）。它不在本查询本页。
- AI：成功。查询 `(topic:llm OR pytorch OR transformer OR diffusion OR ai-agents) pushed:>=2026-12-01 stars:>3`。HTTP 200。`total_count=10203`，返回 5，规则保留 4，未命中 1，排除清单 0。剩余配额 26。正文保留 `thedotmack/claude-mem`（122145）、`Panniantong/Agent-Reach`（118256）、`google-gemini/gemini-cli`（109747）、`rasbt/LLMs-from-scratch`（109684）。按总 star，本页顺序是 claude-mem、Agent-Reach、open-design、gemini-cli、LLMs-from-scratch。`page=3` 是总结果里的第 11 到第 15 条。`claude-mem` 与 `gemini-cli` 靠话题 `ai-agents`。`Agent-Reach` 靠话题 `llm-tools`。`LLMs-from-scratch` 靠话题 `llm` 与 `pytorch`。另有 1 条一行来自自动控制常青：`MRPT/mrpt`（2179，话题含 computer-vision）。它不在本查询本页。
  - 未命中：`nexu-io/open-design`（总 star 111438；描述是 “The 1st Collaborative AI Design Agent Workspace”，后文有空格写法 “AI agents”，不等于 `ai-agents`，也没有 `llm`）。它的总 star 夹在 Agent-Reach 和 gemini-cli 之间。
- 功率器件：成功。查询 `(topic:power-electronics OR igbt OR sic OR mosfet OR wide-bandgap) pushed:>=2026-12-01 stars:>3`。HTTP 200。`total_count=34`，返回 5，规则保留 1，排除清单 0，未命中 3，另有 1 条命中的是嵌入式和自动控制。剩余配额 24。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。按总 star，本页顺序是 `rmingon/Cogless`（28）、`wkcollis1-eng/DIY-LiFePO4-UPS`（17）、`ducroo/SICTIC-AI`（14）、`SickGear/SickGear.Docker`（13）、`linuxserver/docker-sickgear`（12）。星数各不相同，顺序由总 star 决定。DIY 的完整条目在电力电子，这里一行。
  - 命中了别的领域、不在那两域本页前 5：`rmingon/Cogless`（28）。搜索描述写单芯片无刷电调，一块 WCH CH32M007、集成 48 V 门极驱动和六只 MOSFET。话题含 `risc-v`、`foc`、`motor-control`、`bldc`。分类命中嵌入式的 `risc-v` 和自动控制的 `foc`、`motor-control`。描述里的 MOSFETs 是复数，不等于 `mosfet`，话题也没有 mosfet，所以不归入功率器件。话题 `bldc` 不在分类关键词表里，不靠它归类。`created_at` 为 `2026-08-14T10:20:28Z`，不在新项目窗口。它不在嵌入式和自动控制常青本页前 5，不跨节。README 写状态是原型，OSHWA UID 是 FR000033。装配步骤不写入正文。
  - 名称词边界未命中：`SICTIC-AI`（14；名称 `SICTIC` 不等于 `sic`，描述是瑞士商业天使俱乐部 SICTIC 的 AI 引擎）、`SickGear.Docker`（13；名称 `SickGear` 不等于 `sic`）、`docker-sickgear`（12；名称 `sickgear` 不等于 `sic`，搜索描述为空）。
- 电力电子电源：成功。查询 `(topic:mppt OR bms OR inverter OR dc-dc OR llc) pushed:>=2026-12-01 stars:>3`。HTTP 200。`total_count=414`，返回 5，规则保留 1，未命中 4。剩余配额 22。`page=3` 是总结果里按总 star 排序后的第 11 到第 15 条。本查询完整条目是 `mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（729）。另有 1 条完整条目来自功率器件常青第 3 页：`wkcollis1-eng/DIY-LiFePO4-UPS`（17，话题含 power-supply）。它不在本查询本页。按总 star，本查询本页顺序是 `dcs-liberation/dcs_liberation`（807）、`decred/dcrd`（777）、`mkaiser/Sungrow-SHx-Inverter-Modbus-Home-Assistant`（729）、`dcnetio/web-dc-api`（749）、`hackthedev/dcts-shipping`（645）。
  - 名称、话题和搜索描述未命中电力电子：`dcs_liberation`（807；名称里的 dcs 不等于 `dc-dc`，描述是 DCS World 的动态战役）。`dcrd`（777；名称不等于 `dc-dc`）。`web-dc-api`（749；名称里的 dc 不等于 `dc-dc`）。`dcts-shipping`（645；名称 `dcts` 不等于 `dc-dc`）。
- 自动控制：成功。查询 `(topic:ros2 OR slam OR motor-control OR flight-controller OR mpc) pushed:>=2026-12-01 stars:>3`。HTTP 200。`total_count=274`，返回 5，规则保留 3，排除清单 1，未命中 1。剩余配额 29。正文保留 `MRPT/mrpt`（2179）、`ROBOTIS-GIT/turtlebot3`（2117）、`ShisatoYano/AutonomousVehicleControlBeginnersGuide`（1976）。另有 1 条完整条目来自嵌入式常青第 3 页：`makerspet/oomwoo`（13341，话题含 ros2 与 slam）。它不在本查询本页。按总 star，本查询本页顺序是 MRPT、awesome-NeRF-and-3DGS-SLAM、turtlebot3、AutonomousVehicleControlBeginnersGuide、cuVSLAM。`page=3` 是总结果里的第 11 到第 15 条。本次响应头的剩余配额是 29，前一条自动控制新项目是 21，中间没有失败重试。两次搜索间隔 7 秒，前面的请求已经跨过一分钟，配额窗口滚动，按响应头原样记录。
  - 人工剔除：`3D-Vision-World/awesome-NeRF-and-3DGS-SLAM`（总 star 2169；名称含 awesome，话题含 slam）。脚本已按清单排除，正文不收。
  - 名称未命中：`nvidia-isaac/cuVSLAM`（总 star 1943；名称 `cuVSLAM` 按词边界不等于 `slam`。描述里的 “SLAM” 不在强特征描述词里，页面式的搜索结果没有把它算进自动控制）。正文不收。

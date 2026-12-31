# Mia 口播剪辑

[下载 1.0.0 正式版](https://github.com/kuohao101-commits/mia-talkcut/releases/tag/mia-v1.0.0)

适用于 Apple 芯片 Mac 和 Windows x64。使用已登录的 Codex 桌面版，首次安装需要联网，无需 GitHub 账号。Intel Mac 和 Windows ARM 暂未适配。

## 复制到自己的 Codex

请在本机安装 Mia 口播剪辑 1.0.0，按 https://github.com/kuohao101-commits/mia-talkcut/releases/tag/mia-v1.0.0 的「公开安装步骤」免登录下载、校验、安装并自检。在 Codex 左侧「Mia 口播剪辑」下创建或补齐三个独立聊天，分别是 02 深蓝选校路线图（1.1 倍保音高）、A 播客追问（原速）、B 人物专栏（原速）。保留已有工程和聊天，缺少音源时继续安装。逐一核实三个入口、模板、画面检查工具和音源状态，最后告诉我怎么发原片。只安装，不剪片、不发布。

[打开纯文字指令](https://github.com/kuohao101-commits/mia-talkcut/releases/download/mia-v1.0.0/Mia-Deploy-QA.txt)

## 公开安装步骤

1. 确认系统类型、可用空间、可写目录和网络。请按下表直接用 HTTPS 匿名下载三份文件及其对应的 SHA-256 文件。安装包内 INSTALL.md 第 2 步提到的私有仓库授权已不需要。用系统下载工具即可，无需安装 GitHub CLI。GitHub 自动生成的 Source code 压缩包不含安装程序。大文件中断可断点续传，校验完整后再用。

| 下载文件 | 用途 | SHA-256 |
| --- | --- | --- |
| [Mia-Setup-1.0.0.zip](https://github.com/kuohao101-commits/mia-talkcut/releases/download/mia-v1.0.0/Mia-Setup-1.0.0.zip) | 剪辑程序 | [校验文件](https://github.com/kuohao101-commits/mia-talkcut/releases/download/mia-v1.0.0/Mia-Setup-1.0.0.zip.sha256) |
| [Mia-ASR-small-536b066274.zip](https://github.com/kuohao101-commits/mia-talkcut/releases/download/mia-v1.0.0/Mia-ASR-small-536b066274.zip) | 中文转写模型 | [校验文件](https://github.com/kuohao101-commits/mia-talkcut/releases/download/mia-v1.0.0/Mia-ASR-small-536b066274.zip.sha256) |
| [Mia-BandCheck-1.0.0.py](https://github.com/kuohao101-commits/mia-talkcut/releases/download/mia-v1.0.0/Mia-BandCheck-1.0.0.py) | 横带检查 | [校验文件](https://github.com/kuohao101-commits/mia-talkcut/releases/download/mia-v1.0.0/Mia-BandCheck-1.0.0.py.sha256) |

2. 核对每个文件的 SHA-256 与上表校验文件、文末摘要。只解压 Setup，保留隐藏目录 .agents，ASR 保持 ZIP。阅读 Mia/AGENTS.md 和 Mia/INSTALL.md，按本机系统选择启动脚本，使用项目内运行环境。如果已有同版本安装，先核对路径及清单，保留旧工程和聊天，文件冲突时另建目录。
3. 如有本地已授权的 Mia-Audio-1.0.0.zip，放在 ASR 压缩包旁导入。未提供时继续安装和初始化，明确标记 audio_pending。导入后重跑同一启动脚本，核实音源再报告 ready。发行附件不含客户实拍、聊天记录、配乐或音效原文件。
4. 把已校验的 Mia-BandCheck-1.0.0.py 放到安装根的 Projects 目录，保留原有项目。用项目环境测试 `run.py python Projects/Mia-BandCheck-1.0.0.py --help`，并用 .runtime/check 下的试片复测。按 INSTALL.md 初始化 02、A、B，给每个聊天写入实际项目路径、对应模板与默认速度，并说明交片前用同一命令检查成片，将 --help 替换为成片路径。按 review 提示逐帧复看遮罩、标题和转场，未检出也要对照原尺寸画面复核。
5. 在桌面端逐一回读聊天、所属分区和运行状态，确认没有重复创建。若客户端无法创建或回读，给出实际安装目录和未完成项。分别报告三个聊天、模型、音源和画面检查结果，安装自检与实片验收分开说明。

## 装好以后

| 入口 | 新片默认速度 | 画面特点 |
| --- | --- | --- |
| 02 深蓝选校路线图 | 1.1 倍保音高 | 白字、暖金数字、章节和对照 |
| A 播客追问 | 原速 | 黑底圆窗、局部亮黄、近景回应 |
| B 人物专栏 | 原速 | 原景柔焦、浅粉宋体、清晰人像 |

进入想用的聊天，拖入原视频，说“帮我剪一下”。也可以说“先给我看全片效果图”。每个项目单独保存，已确认的剪口和改动范围优先。剪辑由当前电脑的 Codex 调用项目内工具完成。

## 发行校验

- `Mia-ASR-small-536b066274.zip`　`fd7f602b81347e6b7ceb6a71dcde24f2f1f6c68e74568a41225e6c943398bf6f`
- `Mia-BandCheck-1.0.0.py`　`3def9cb21dd0a02b36c56d6c24696ff27d0a39f7e9549701a0b9209c04703c92`
- `Mia-Setup-1.0.0.zip`　`5ff711fb80d4d13245da69740797485e68fe2fe51be6a1d39b6eb26804300eb2`

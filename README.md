# Mia 口播剪辑

[下载 1.0.0 发行附件](https://github.com/kuohao101-commits/mia-talkcut/releases/tag/mia-v1.0.0)　·　Apple 芯片 Mac 和 Windows x64。首次安装需要网络和本仓库读取权限。请使用发行附件，GitHub 自动生成的源码压缩包不含安装程序。

## 复制到自己的 Codex 桌面端

请在本机安装 Mia 口播剪辑 1.0.0。用已获授权的 GitHub 账号打开 https://github.com/kuohao101-commits/mia-talkcut/releases/tag/mia-v1.0.0 ，下载 Setup、ASR 两个 ZIP、Mia-BandCheck-1.0.0.py 和各自的 .sha256，校验后仅解压 Setup，保留隐藏目录。按 Mia/INSTALL.md 安装自检，有已授权的 Mia-Audio-1.0.0.zip 就放到 ASR 包旁导入。将检查脚本放入项目的 Projects 目录。在 Codex 左侧「Mia 口播剪辑」创建或补齐 02 深蓝选校路线图（1.1 倍保音高）、A 播客追问（原速）、B 人物专栏（原速）三个独立聊天，初始化时都加入交片前用项目环境跑 BandCheck 并逐帧复查可疑横带的要求。逐一回读，报告入口、音源状态和用法。保留已有工程和聊天，不重复创建，不剪片、不发布。

## 装好以后

| 入口 | 新片默认速度 | 画面特点 |
| --- | --- | --- |
| 02 深蓝选校路线图 | 1.1 倍保音高 | 白字、暖金数字、章节和对照 |
| A 播客追问 | 原速 | 黑底圆窗、局部亮黄、近景回应 |
| B 人物专栏 | 原速 | 原景柔焦、浅粉宋体、清晰人像 |

进入想用的聊天，拖入原视频，说“帮我剪一下”。也可以说“先给我看全片效果图”。每个项目单独保存，已确认的剪口和改动范围优先。剪辑由当前电脑的 Codex 调用项目内工具完成。

## 发行校验

- 程序包 `Mia-Setup-1.0.0.zip`　`5ff711fb80d4d13245da69740797485e68fe2fe51be6a1d39b6eb26804300eb2`
- 中文转写模型 `Mia-ASR-small-536b066274.zip`　`fd7f602b81347e6b7ceb6a71dcde24f2f1f6c68e74568a41225e6c943398bf6f`
- 运行依赖在本地独立安装。音源按本地授权素材导入，未导入时显示 audio_pending，配乐与音效环节待补。发行附件不含客户实拍、聊天记录、音源原文件。

画面复查工具 `Mia-BandCheck-1.0.0.py` 的 SHA-256 为 `3def9cb21dd0a02b36c56d6c24696ff27d0a39f7e9549701a0b9209c04703c92`。交片前用项目环境运行 `run.py python Projects/Mia-BandCheck-1.0.0.py 成片路径`。按 review 的帧号复看遮罩边缘，同时看原尺寸单帧及入场和退场，空结果也要直观看。

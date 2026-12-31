# Mia 口播剪辑

[1.1.0 正式版](https://github.com/kuohao101-commits/mia-talkcut/releases/tag/mia-v1.1.0) · [完整包](https://github.com/kuohao101-commits/mia-talkcut/releases/download/mia-v1.1.0/Mia-Full-1.1.0.zip) · [安装指令](https://github.com/kuohao101-commits/mia-talkcut/releases/download/mia-v1.1.0/Mia-Deploy.txt) · [校验文件](https://github.com/kuohao101-commits/mia-talkcut/releases/download/mia-v1.1.0/Mia-Full-1.1.0.zip.sha256)

用自己的账号登录 Codex 桌面端。首次安装需要联网，下载无需登录 GitHub。提供 Apple 芯片 Mac 和 Windows x64 安装脚本。Intel Mac、Windows ARM 暂未适配。

## 复制到自己的 Codex

请在本机安装或升级 Mia 口播剪辑 1.1.0。从 https://github.com/kuohao101-commits/mia-talkcut/releases/tag/mia-v1.1.0 免登录下载 Mia-Full-1.1.0.zip 和同名 .sha256，校验后只解压外层，按 AGENTS.md 和 Mia/INSTALL.md 完成部署。保留旧工程和聊天，在 Codex 左侧「Mia 口播剪辑」下补齐并逐一核对三个入口，02 深蓝选校路线图默认 1.1 倍保音高，A 播客追问和 B 人物专栏默认原速。确认新片使用新版目录，实测转写、人像分割、三套模板、3 首配乐和 91 条音效。缺音源先从同包恢复。只在状态为 ready、missing_audio 为空时报告安装成功，另报三个聊天的实际状态和发片方法。只安装，不剪片、不上传。

## 安装时要核对什么

1. 用系统 HTTPS 下载发布附件 `Mia-Full-1.1.0.zip` 和校验文件。断网可续传，核对完整包 SHA-256 为 `74d9eea7c229efd01fc5145ffdc0926db1b3e1d6bf0f4ad77d48dd1699cb7b09`。仓库首页的 **Code → Download ZIP** 和发布页的 **Source code** 只含仓库快照。
2. 解压外层到新的本地短路径。保留 `.agents`，不要提前展开同级的模型和音频 ZIP。核对根目录与 Mia 下两份 SHA256SUMS.txt。按 AGENTS.md、Mia/INSTALL.md 和对应系统启动脚本执行。首次需要联网获取依赖。
3. 在该项目内调用运行器。检查 `status` 显示 1.1.0、`ready` 和空的 `missing_audio`，再执行 `audio_pack` 核对全部音频。确认 `review_sampling` 中短、长两种抽帧测试都输出 2 帧。若缺音频，先用 `audio_pack --repair`，必要时从已校验的同版完整包重新取出内层音频 ZIP。无需另找音源。不要覆盖同名冲突文件。
4. 三个入口逐一回读，确保新片使用新版路径。若客户端不支持创建或回读侧栏，说明已完成项和缺项，给出打开新版 Mia 目录的路径。原工作区的历史聊天和工程保留在那里。
5. 安装时使用不含客户内容的测试画面和信号。每条新片要重新转写、核实粗剪、预演和核对实际导出。内置检查提供复查位置，审美和声画仍需逐片判断。

## 开始剪辑

| 入口 | 新片默认速度 | 画面特点 |
| --- | --- | --- |
| 02 深蓝选校路线图 | 1.1 倍保音高 | 深蓝、白字和暖金重点。按人物和信息关系选择图解 |
| A 播客追问 | 原速 | 黑底圆窗、局部亮黄、近景回应 |
| B 人物专栏 | 原速 | 原景柔焦、浅粉宋体、清晰人像 |

拖入原视频，说“帮我剪一下”。想先看设计就说“先做全片效果图”。想取消加速就说“这条用原速”。新片分项目保存在新版工作区的 `Projects` 目录下。请保留内层 ZIP 供修复使用。

[1.0.0 历史版本](https://github.com/kuohao101-commits/mia-talkcut/releases/tag/mia-v1.0.0) 仅供历史工程参考，旧安装附件不含音频。

# AI 面试辅助工具

Windows 桌面端实时面试 / 会议辅助工具，主要功能：

- 实时语音转写：本机离线 SenseVoice / Whisper，或云端 ASR
- 结合个人简历、目标 JD 与本地知识库，生成第一人称回答要点
- 截图识题（可选）
- 问答历史本地 SQLite 持久化

## 运行

1. 首次使用先安装并拉取 Git LFS 模型：

```bash
git lfs install
git lfs pull
```

2. 双击 `StealthMeetingAssistant.exe`。
3. 打开「设置 → 核心系统与 AI」，填写 DeepSeek API Key，点击「保存并应用」。

也可以复制配置模板后手动填写：

```bash
copy config.ini.example config.ini
```

然后编辑 `config.ini` 中的 `[AI] ApiKey=`。

## 模型说明

模型文件通过 Git LFS 管理：

- `models/sensevoice/model.int8.onnx`、`models/sensevoice/tokens.txt`：本机离线语音识别
- `models/ggml-small-q5_1.bin`、`models/ggml-base.bin`：Whisper 模型
- `models/silero_vad.onnx`：VAD 静音检测

如果克隆时没有拉取模型，执行 `git lfs pull`。

## 目录说明

- `knowledge_base/`：本地知识库，个人资料，已在 `.gitignore` 排除
- `records/`：问答历史 SQLite，已排除
- `recordings/`：面试录音，已排除
- `config.ini`：含 API Key、个人简历和 JD，已排除；仓库只保留 `config.ini.example` 模板

## 注意

- 本仓库仅用于个人备份与学习，软件及模型版权归原作者所有，请遵守原软件授权，不要公开传播或用于商业用途。
- 请勿把 `config.ini`、录音、简历等个人数据提交到公开仓库。

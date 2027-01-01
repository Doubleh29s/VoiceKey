# VoiceKey

Linux 全局语音输入工具。**按一次快捷键开始录音，再按一次停止**，VoiceKey 把录音发给兼容 OpenAI 的语音转文字（STT）接口，再将结果粘贴到光标处，不按回车。

当前支持 **X11 + PipeWire**，不支持 Wayland。单个 Python 3 脚本，无需 pip 或常驻服务。

## 1. 安装依赖和脚本

在桌面终端运行 `echo "$XDG_SESSION_TYPE"`，确认输出为 `x11`。在项目目录执行（Ubuntu / Debian）：

```bash
sudo apt install python3 pipewire-bin x11-utils xdotool xclip libnotify-bin libglib2.0-bin
install -Dm755 voicekey "$HOME/.local/bin/voicekey"
```

其他发行版请按命令名查找软件包：`pw-record` 录音，`xprop` 监视窗口，`xclip` 写剪贴板，`xdotool` 模拟粘贴，`notify-send` 显示通知，`gsettings` 读取 GNOME Terminal 的粘贴快捷键。脚本默认使用 `/usr/bin/xdotool`，路径不同时请修改 `XDO`。

## 2. 配置转写接口

配置目录名是 `voice-input`，不是 `voicekey`。首次使用时创建配置文件：

```bash
cfg="${XDG_CONFIG_HOME:-$HOME/.config}/voice-input/config.json"
mkdir -p "$(dirname "$cfg")"
touch "$cfg" && chmod 600 "$cfg"
nano "$cfg"
```

以 OpenRouter 为例，替换密钥后保存。配置在下次录音时生效。

```json
{
  "base_url": "https://openrouter.ai/api/v1",
  "api_key": "YOUR_API_KEY",
  "model": "qwen/qwen3-asr-0.6b",
  "language": "zh",
  "mic": ""
}
```

- 使用 OpenAI 官方接口时，将 `base_url` 改为 `https://api.openai.com/v1`，并换用对应的密钥和转写模型（如 `gpt-transcribe`）。
- 脚本会补上 `/audio/transcriptions`，也接受完整端点。远程服务须用 HTTPS；本机服务可用 HTTP，无需认证时 `api_key` 留空。
- `language` 留空由模型识别语言；`mic` 留空使用默认麦克风，也可填写 `pw-record --target` 接受的设备名或序列号。

## 3. 绑定快捷键

在桌面设置的「键盘 → 自定义快捷键」中新增一项，按键可选 `Ctrl+Alt+V`。**命令栏填写下面第一条命令输出的绝对路径**，不要直接填 `~`。

```bash
realpath ~/.local/bin/voicekey
~/.local/bin/voicekey status   # 查看状态和模型，不调用 API
~/.local/bin/voicekey cancel   # 取消录音，或丢弃正在转写的结果
```

在文本编辑器中点一下输入框，按快捷键、说一句话，再按一次。单次录音上限 5 分钟。录音或转写期间切换窗口，结果只复制、不自动粘贴。检测范围是窗口，不是同一窗口内的输入框。

**隐私提示：** 录音会发送到配置的服务，转写结果会覆盖剪贴板，也可能被剪贴板历史记录保存。不要把真实配置或密钥提交到仓库。

## 代码结构与环境适配

所有逻辑都在 [`voicekey`](./voicekey) 中。要适配其他桌面或让 AI 协助改写，可以按下面的职责拆分：

| 函数 | 职责 |
| --- | --- |
| `main()` | 用文件锁和 Unix 套接字协调两次按键，运行文件放在 `$XDG_RUNTIME_DIR/voice-input/`。 |
| `record()` | 用 PipeWire 录制 16 kHz、单声道、16 位 WAV。换录音后端时改这里。 |
| `transcribe()` | 以 `multipart/form-data` 上传 `file`、`model` 和可选的 `language`，读取 JSON 的 `text` 字段。 |
| `dictate()`、`paste_key()`、`paste()` | 监视活动窗口，选择粘贴按键并输入文字。换桌面环境时优先检查这里。 |

给 AI 的适配提示示例（附上脚本即可，不要附密钥）：

> 我的环境是 [发行版、桌面、X11/Wayland、音频服务、常用终端]。请先检查可用的录音、窗口检测和粘贴方式，再适配 VoiceKey。保留两次按键、可配置 STT 接口和不自动回车的行为。无法确认目标窗口时只复制，不模拟按键。请列出依赖、快捷键设置和验证步骤。

## 许可证

[MIT](./LICENSE) © 2027 Doubleh29s

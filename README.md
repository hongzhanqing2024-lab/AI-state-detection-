# Momo · AI 状态可视化

Momo sits in the bottom-right corner of ChatGPT, DeepSeek and Gemini. Four animations show when a reply appears to start, stream and finish.

**[Download ZIP · 下载插件](https://github.com/hongzhanqing2024-lab/AI-state-detection-/archive/refs/heads/main.zip)** · Chrome · Manifest V3 · v1.4

| Idle · 待机 | Thinking · 思考 | Writing · 输出 | Done · 完成 |
| :---: | :---: | :---: | :---: |
| <img src="ai-vibe-plugin/idle.gif" width="104" alt="Idle"> | <img src="ai-vibe-plugin/thinking.gif" width="104" alt="Thinking"> | <img src="ai-vibe-plugin/outputting.gif" width="104" alt="Writing"> | <img src="ai-vibe-plugin/completed.gif" width="104" alt="Done"> |

## 安装

1. 下载并解压 ZIP，把解压后的文件夹放在一个可以长期保留的位置。
2. 在桌面版 Chrome 打开 `chrome://extensions/`，开启右上角的「开发者模式」。
3. 点击「加载已解压的扩展程序」，选择里面的 **`ai-vibe-plugin`** 文件夹。打开这个文件夹就能直接看到 `manifest.json`。
4. 刷新 [ChatGPT](https://chatgpt.com/)、[DeepSeek](https://chat.deepseek.com/) 或 [Gemini](https://gemini.google.com/)，在右下角找到 Momo。发送一条消息即可观察状态变化。

如果 Chrome 提示找不到清单文件，通常是选到了外层文件夹。若页面没有变化，请检查扩展的网站访问权限并刷新页面。可随时在扩展管理页停用或移除。

## Install in Chrome

Unzip the download and keep the extracted folder. Open `chrome://extensions/`, turn on **Developer mode**, click **Load unpacked**, then select **`ai-vibe-plugin`** inside the extracted folder. Refresh an open chat and send a message. Chrome lists the extension as **AI 状态可视化**.

## How it works · 工作原理

Momo 在浏览器本地观察停止按钮和页面文字长度的变化。停止按钮消失时，完成动图会播放约三秒。手动停止、界面改版或其他文字变化都可能让状态判断出错。

The extension estimates activity from the page UI. It has no access to a model’s internal reasoning. The script checks page text length locally and contains no chat logging or upload code. No API key or separate account is needed.

You can download and use this extension in your own browser. This independent project is unaffiliated with the supported services.

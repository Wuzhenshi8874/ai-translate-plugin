<p align="center">
  <img src="icon.png" alt="AI 翻译增强插件图标" width="128" />
</p>

# 🌐 AI 翻译增强插件

**中文** | [English](README.en.md) | [Русский](README.ru.md)


> ✨ 为 AyuGram / exteraGram 打造的多引擎 AI 翻译增强插件，让跨语言聊天更自然、更顺畅！

## ⬇️ 下载

<p align="center">
  <a href="https://github.com/Wuzhenshi8874/ai-translate-plugin/releases/download/v1.8.1/ai-translate.plugin">
    <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F_%E4%B8%8B%E8%BD%BD_ai--translate.plugin_v1.8.1-2ea44f?style=for-the-badge" alt="下载 ai-translate.plugin v1.8.1" />
  </a>
</p>

## 🚀 三步安装

1. 📥 **下载插件**：点击上方下载按钮，获取 `ai-translate.plugin` 文件。
2. 📂 **导入插件**：在 AyuGram / exteraGram 中打开插件管理，导入下载好的插件文件。
3. ✅ **启用并设置**：启用插件，进入插件设置选择翻译引擎；如需使用 AI 翻译，再填入对应的 API Key 即可开始使用。

## 🎉 功能详解

### 🧠 翻译引擎

- 🔍 **Google 双接口**：内置两条 Google 翻译接口，开箱即用，无需填写 API Key。
- 🤖 **OpenAI 兼容 AI**：支持所有 OpenAI 兼容接口，并内置常用服务模板，选好模板、填入 Key 就能用：
  - 🐋 **DeepSeek**：深度求索大模型，中文理解出色。
  - ♊ **Gemini**：Google 的 Gemini 系列模型。
  - 🌊 **硅基流动（SiliconFlow）**：聚合多款开源模型。
  - 🔀 **OpenRouter**：一个 Key 畅用众多模型。
  - ⚡ **Groq**：极速推理，响应飞快。
  - 🧩 **ModelFlare**：便捷的模型聚合服务。
  - 🖥️ **Ollama**：本地部署模型，数据不出本机，隐私更安心。
- 🦉 **DeepL**：以译文自然著称的专业翻译服务。
- 🟥 **Yandex**：Yandex 翻译服务。
- 📱 **原生翻译**：直接调用客户端自带的翻译能力。

### 📖 双语对照

- 👀 **三种对照模式**：提供三种双语对照显示模式，原文与译文同屏呈现，学习、核对两不误，可按阅读习惯自由切换。

### 🛡️ 稳定与智能处理

- ⏳ **429 限流退避**：遇到接口限流（HTTP 429）时自动退避重试，不再频繁报错。
- ✂️ **超长分块**：超长文本自动切分分块翻译，再完整拼回，长文也不怕。
- 🔄 **失败自动回退 Google**：当前引擎翻译失败时，自动回退到 Google 翻译兜底，保证消息总能译出来。
- 🈶 **中英混排防误译**：智能识别中英混排内容，避免把已经是中文的部分重复误译。
- 💭 **思考模型兼容**：兼容带思考过程的推理模型，自动处理思考内容，只呈现干净的译文。

### 🎨 风格与设置

- 🎭 **多套翻译风格**：内置多套风格可选，正式、口语、活泼等语气随心切换。
- ✍️ **自定义 Prompt**：支持自定义提示词，让 AI 按你的要求翻译，专名、语气、格式都能掌控。
- 🪶 **极简设置页**：设置界面清爽极简，常用选项一目了然，新手也能快速上手。

## 📝 使用说明

### 🔑 怎么填 API Key

1. 🧭 打开 AyuGram / exteraGram 的插件管理，进入本插件的设置页。
2. 🧠 在翻译引擎中选择要使用的服务（如 DeepSeek、Gemini、硅基流动、OpenRouter、Groq、ModelFlare、Ollama、DeepL 或 Yandex）。
3. 🔐 在 **API Key** 输入框中粘贴你在该服务平台申请到的密钥；使用 Ollama 本地模型时按模板填写本地地址即可。
4. 💾 保存设置，回到聊天界面翻译一条消息，确认能正常返回译文。

> 💡 小提示：Google 双接口与原生翻译无需 API Key，装好即可直接使用；API Key 只保存在本地，请勿分享给他人。

### 🔀 怎么切换引擎

1. ⚙️ 进入插件设置页，找到翻译引擎选项。
2. 👆 点选想要的引擎（Google / OpenAI 兼容 AI / DeepL / Yandex / 原生）。
3. 🎨 如使用 AI 引擎，还可顺手切换翻译风格或修改自定义 Prompt。
4. ✅ 保存后立即生效，之后的消息翻译都会使用新引擎；若新引擎失败，插件会自动回退 Google 兜底。

## 🏷️ 版本

- 📦 当前版本：**v1.8.1**
- 📱 适用客户端：AyuGram / exteraGram

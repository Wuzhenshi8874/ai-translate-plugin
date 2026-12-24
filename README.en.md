# AI Translate Enhanced Plugin

[中文](README.md) | **English** | [Русский](README.ru.md)

**Current version: v1.8.1** — [⬇️ Download ai_translate.plugin](https://github.com/Wuzhenshi8874/ai-translate-plugin/releases/download/v1.8.1/ai-translate.plugin)

A multi-engine translation plugin for **AyuGram / exteraGram**. Translations are shown side by side with the original text (bilingual view), and if one engine fails it automatically falls back to the next. Supported engines: Google, OpenAI-compatible AI, DeepL, Yandex, and Telegram's built-in translation.

## Installation
1. Tap the download link above to get `ai-translate.plugin`
2. Import and enable it in AyuGram / exteraGram
3. In the plugin settings, choose your translation engine, target language, and display style

## Usage
- Long-press a message and tap **Translate** in the menu
- Or enable **auto-translate** so new messages are translated automatically
- If an engine fails, the plugin retries with the next engine in your fallback order
- Not happy with a result? Re-translate that single message
- AI engines require your own API key

## Features
- Bilingual view — translation shown alongside the original, never covering it
- Auto-translate and per-message manual translation
- Multi-engine automatic fallback
- Translates photo captions too
- Option to translate only foreign-language messages and skip Chinese
- Translations can be copied

## Engines
| Engine | API key | Notes |
|---|---|---|
| Google | Not required | Fast, great for everyday use |
| OpenAI-compatible AI | Required | High quality, custom model & prompt |
| DeepL | Required | Excellent for European languages |
| Yandex | Not required | Good for Russian and more |
| Native | Not required | Uses Telegram's built-in translation |

## Settings
Engine and fallback order, target language, AI endpoint / key / model, bilingual or translation-only display, auto-translate toggle, skip-Chinese toggle.

## Notes
- The AI endpoint must be OpenAI-compatible (OpenAI, DeepSeek, Qwen, etc.)
- Your API key is stored only on your device

## Disclaimer
This plugin is for learning and personal use. Translated content is processed by third-party services — do not send sensitive information.

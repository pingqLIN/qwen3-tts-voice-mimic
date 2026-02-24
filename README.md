---
title: Qwen3-TTS Voice Mimic Edition
emoji: 🎙️
colorFrom: blue
colorTo: purple
sdk: gradio
sdk_version: 5.33.0
app_file: app.py
pinned: false
license: apache-2.0
suggested_hardware: zero-a10g
---

# Qwen3-TTS Voice Mimic Edition

Voice Mimic 樣式設計版 Qwen3-TTS  
保留原本三種模式，並改為 lazy loading 以縮短啟動時間

- Voice Design
- Voice Clone (Base)
- TTS (CustomVoice)

## Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pingqLIN/qwen3-tts-voice-mimic/blob/main/notebooks/qwen3_tts_voice_mimic_colab.ipynb)

## Notes

- 首次請求每個模型類型/尺寸會較慢，因為採用 lazy loading
- 建議硬體 `zero-a10g`

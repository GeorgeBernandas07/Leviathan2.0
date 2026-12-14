# LEVIATHAN 2.0

A desktop AI assistant built with Python, PyQt6, `sounddevice`, and Gemini Live, supporting voice input/output, screen and webcam vision, system monitoring, persistent memory, and local/cloud tools.

## Features

- **Voice & Audio Pipeline:** Real-time audio capture and playback using `sounddevice`, `numpy`, and `miniaudio` with wake-word / push-to-talk support.
- **Desktop GUI (`PyQt6`):** Interactive HUD (`LeviathanUI`) with text commands, status indicators, and voice/audio controls.
- **Vision & Screen Tools:** Capture screen or camera frames and analyze them on request.
- **System Monitoring & Background Checks:** Check CPU, RAM, GPU, temperature, processes, and background topic monitors.
- **Long-Term Memory & Undo:** Store and recall personal notes/preferences and revert recent assistant file or setting actions.
- **Modular Actions & Plugins:** Auto-discovers tools from `actions/` and plugins from `core/plugin_loader.py`.

## Project Structure

```text
Leviathan2.0/
├── main.py                  # Main entry point and live session loop
├── ui.py                    # PyQt6 user interface (LeviathanUI)
├── requirements.txt         # Python dependencies
├── config/
│   └── api_keys.json        # API keys, provider settings, and UI/audio config
├── actions/                 # Auto-discovered action modules
├── core/                    # TLS, audio, memory, plugins, and Gemini helpers
├── memory/                  # Memory and configuration managers
├── gui/                     # Additional UI components
├── dashboard/               # Dashboard modules
└── providers/               # LLM / STT / TTS provider integrations

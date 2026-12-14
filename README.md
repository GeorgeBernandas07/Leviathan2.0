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
Requirements
OS: Windows (tested with CREATE_NO_WINDOW subprocess patch and UTF-8 console handling in main.py)

Python: Python 3.10+ (3.11–3.15 64-bit)

Dependencies: Packages listed in requirements.txt (PyQt6, sounddevice, numpy, google-genai, edge-tts, opencv-python, mss, psutil, etc.)

Setup & Installation
Open PowerShell and go to the project directory:

PowerShell
cd E:\Projects\Leviathan2.0
Create and activate a virtual environment:

PowerShell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
If PowerShell blocks script activation, run once:

PowerShell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
Upgrade pip and install requirements:

PowerShell
python -m pip install --upgrade pip
pip install -r requirements.txt

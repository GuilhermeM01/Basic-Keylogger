# Keyboard Event Telemetry & Input Capture Study (`keylog.py`)

> **Disclaimer:** This project was developed strictly for educational purposes and defensive security research within an isolated lab environment. Do not run or deploy this script on unauthorized systems.

## Overview
A lightweight Python lab script created to study how operating system keyboard events are captured via input listeners and how these mechanics translate into endpoint telemetry, behavioral indicators, and detection opportunities for Blue Team and SOC analysts.

## Features & Mechanics
* **Real-Time Event Listening:** Uses `pynput.keyboard.Listener` with `on_press` and `on_release` callbacks to monitor keystroke events, terminating cleanly when the `Esc` key is released.
* **In-Memory Buffering:** Temporarily accumulates captured events in memory (`keys`) and flushes them to disk (`log.txt`) every 10 keystrokes (`count >= 10`) before resetting the buffer.
* **Basic Input Normalization:** Strips single quotes from string representations, converts `space` events into newline characters (`\n`), and filters out special keys containing `"Key"` to isolate standard character inputs.

## Prerequisites & Installation
The script relies on the external `pynput` library for keyboard event listening and Python 3's built-in file I/O for local log writing.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
   cd your-repo-name
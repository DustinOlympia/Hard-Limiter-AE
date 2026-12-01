# Hard-Limiter-AE
I noticed that After Effects did not have a hard limiter and so I created one. 
# AE Hard Limiter (ScriptUI Panel)

A standalone After Effects ScriptUI panel that acts as a hard limiter and audio compressor. It uses FFmpeg's high-quality `alimiter` filter to process your comp's audio, ensuring no peaks exceed your specified ceiling. It also includes a quick preset for AE's native compressor.

*(Add your screenshot here!)*

## Features

* **FFmpeg Hard Limiter:** Render your active comp's audio, limit it using FFmpeg, and automatically import the limited audio back into your timeline.
* **Customizable Parameters:** Adjust Output Ceiling (dB), Input Gain / Makeup, Attack (ms), and Release (ms).
* **Smart Pathing:** Automatically searches for FFmpeg in common locations, or lets you manually select the executable path.
* **Native Compressor Preset:** A one-click button to apply AE's native compressor (Threshold 0, Ratio 3:1, Makeup +10dB) to all selected audio layers.

## Requirements

1. **After Effects** (CC 2015 or newer recommended).
2. **FFmpeg** installed on your system. 
   * *Windows:* Download from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), extract, and point the script to `ffmpeg.exe`.
   * *macOS:* Install via Homebrew (`brew install ffmpeg`) or download a static build.
   * *Note:* If `ffmpeg` is added to your system's PATH, the panel will find it automatically.

## Installation

1. Download or clone this repository.
2. Take the `HardLimiter.jsx` file and place it in your After Effects **ScriptUI Panels** folder:
   * **Windows:** `C:\Program Files\Adobe\Adobe After Effects <version>\Support Files\Scripts\ScriptUI Panels\`
   * **macOS:** `/Applications/Adobe After Effects <version>/Scripts/ScriptUI Panels/`
3. Restart After Effects.
4. Open the panel by going to `Window > HardLimiter.jsx`.

## Setup & Usage

### 1. Allow Scripts to Write Files
Because this script renders audio and calls FFmpeg, you **must** enable file access:
* Go to `Edit > Preferences > Scripting & Expressions`.
* Check **"Allow Scripts to Write Files and Access Network"**.

### 2. Link FFmpeg
* In the panel, look at the **FFmpeg:** field. 
* If you installed FFmpeg globally, leave it as `ffmpeg`.
* Otherwise, click the `...` button and locate your `ffmpeg.exe` (Windows) or `ffmpeg` binary (Mac). The script will remember this path.

### 3. Apply the Limiter
1. Open the composition containing your audio.
2. Set your desired **Output Ceiling** (e.g., `-0.1` dB) and **Input Gain** (e.g., `6` dB).
3. Click **Apply FFmpeg Hard Limiter**.
4. The script will render the comp to a temporary WAV file, run FFmpeg, and import the limited audio back as a new layer at the top of your timeline.
5. **Important:** Mute your original audio layers so you don't get double audio!

### Note on the Render Queue
* If you are on an older version of After Effects, the script uses the Render Queue to extract audio. **Please ensure your Render Queue is empty** before running the limiter, or the script may fail. (Newer versions of AE render directly in the background without disturbing the queue).
<img width="716" height="724" alt="image" src="https://github.com/user-attachments/assets/94e0095b-1292-480c-b18d-502e9ba7fd9b" />

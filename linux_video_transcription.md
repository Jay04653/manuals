# Video Transcription on Linux with OpenAI Whisper

This guide details how to transcribe video files locally on Linux using OpenAI's **Whisper**.

Whisper is a general-purpose speech recognition model. It is free, open-source, and runs entirely on your machine, meaning no data is sent to the cloud.

## 1. Prerequisites

Before installing the Python tools, you need to install the system-level dependencies.

### Install FFmpeg & Python Tools

Open your terminal and run the command for your distribution:

**Ubuntu / Debian / Mint:**

```bash
sudo apt update
sudo apt install ffmpeg python3-full python3-pip python3-venv
```

**Fedora:**

```bash
sudo dnf install ffmpeg python3
```

**Arch Linux:**

```bash
sudo pacman -S ffmpeg python
```

## 2. Installation (The `venv` Method)

Modern Linux distributions (like Ubuntu 23.04+, Debian 12+, Fedora) prevent you from installing Python packages globally to protect system stability. You will likely see an `externally-managed-environment` error if you try to use `pip` directly.

The solution is to use a **Virtual Environment (venv)**. This creates an isolated folder for Whisper.

### Step 1: Create a Project Directory

Create a folder where you will keep your transcription tools and files.

```bash
mkdir ~/whisper-transcribe
cd ~/whisper-transcribe
```

### Step 2: Create the Virtual Environment

Run this command to create a new environment named `venv` inside your directory:

```bash
python3 -m venv venv
```

### Step 3: Activate the Environment

You must activate the environment before installing or using Whisper.

```bash
source venv/bin/activate
```

*You should now see `(venv)` at the start of your terminal prompt.*

### Step 4: Install Whisper

With the environment active, install Whisper and its dependencies:

```bash
pip install -U openai-whisper
```

*(Note: This creates a specialized version of `ffmpeg-python` and other tools inside your `venv` folder only).*

## 3. How to Transcribe

Once installed, you can transcribe video or audio files.

**Note:** Ensure your virtual environment is active (`source venv/bin/activate`) before running these commands.

### Basic Usage

Navigate to the folder containing your video file (or provide the full path) and run:

```bash
whisper my_video.mp4
```

This will generate several files in the current directory:

* `my_video.txt`: Pure text transcript.

* `my_video.srt`: Subtitle file (standard).

* `my_video.vtt`: Web Video Text Tracks (for web players).

### Advanced Options

#### Select a Model (Speed vs. Accuracy)

Whisper has 5 model sizes: `tiny`, `base`, `small`, `medium`, `large`.

* **tiny/base:** Very fast, lower accuracy.

* **medium/large:** Slower, high accuracy (requires more RAM).

```bash
# Use the medium model for better results
whisper my_video.mp4 --model medium
```

#### Specify Language

If you know the language, specifying it improves processing speed.

```bash
whisper my_video.mp4 --language French
```

#### Translate to English

Whisper can transcribe audio in a foreign language and output the text in English directly.

```bash
whisper japanese_anime.mp4 --task translate
```

## 4. Environment Management & Cleanup

Since we used a virtual environment, managing files is easy and safe.

### Deactivating

When you are done transcribing, exit the virtual environment to return to your normal system shell:

```bash
deactivate
```

### Reactivating Later

To use Whisper again in the future:

1. Open Terminal.

2. `cd ~/whisper-transcribe`

3. `source venv/bin/activate`

### Cleaning Up / Uninstalling

If you want to remove Whisper or save disk space, you have a few options:

**Option A: Clear the Cache (Reclaims ~500MB - 3GB)**
This removes downloaded installation files but keeps Whisper installed and working.

```bash
pip cache purge
```

**Option B: Uninstall All Packages**
If you want to keep the environment folder but remove the libraries:

```bash
# While inside the venv
pip freeze | xargs pip uninstall -y
```

**Option C: The "Nuke" Option (Easiest)**
Since everything is contained in the `venv` folder, you can uninstall Whisper by simply deleting that folder. This leaves your system perfectly clean.

```bash
# Deactivate first
deactivate

# Delete the environment folder
rm -rf ~/whisper-transcribe/venv
```

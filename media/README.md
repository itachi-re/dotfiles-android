## ⚙️ Features

### 🎥 Playback Engine

* Hardware-accelerated decoding via **MediaCodec (HW + fallback chain)**
* Seamless fallback: `mediacodec-copy → mediacodec → software`
* Optimized for **Snapdragon 860 / Adreno 640**
* Full support for modern codecs: **H.264, HEVC, VP9, AV1**

---

### 🧠 FFmpeg 8 Integration

* Tuned for **FFmpeg 8.x (Termux build)**
* Improved container probing (`probesize`, `analyzeduration`)
* Better handling of:

  * MKV / MP4 edge cases
  * timestamp issues (`genpts + igndts`)
* Reliable playback of complex anime encodes

---

### 🎨 Video Rendering & Scaling

* High-quality scaling using **ewa_lanczossharp**
* Anti-ringing + sigmoid upscaling for clean edges
* GPU-based rendering via **gpu-next (OpenGL backend)**
* Debanding tuned for compressed anime sources

---

### 🎬 Anime-Optimized Experience

* Full **ASS/SSA subtitle support (libass)**
* Accurate subtitle styling (no forced overrides)
* Tuned font, border, and shadow for readability
* Designed for **fansubs with heavy effects**

---

### ⚡ Performance & Efficiency

* Balanced GPU/CPU usage for smooth playback
* Optional battery-saving profile (reduced filters + HW-only decode)
* Optimized cache and buffering for local + network playback
* Minimal overhead with maximum visual quality

---

### 🌐 Streaming & Network

* Stable playback for:

  * HTTP / HLS / DASH streams
  * Jellyfin / remote media servers
* Auto-reconnect support
* Reduced latency streaming profile

---

### 🔊 Audio Processing

* Clean stereo output via Android AudioTrack
* Optional normalization for consistent volume
* Supports modern audio codecs (Opus, AAC, etc.)

---

### 🧩 Profiles System

* **[battery]** → low power usage
* **[anime]** → enhanced visual quality
* **[stream]** → optimized for network playback

---

### 🛠️ Developer-Friendly

* Works with **Termux + FFmpeg 8.1**
* Clean directory structure for configs, shaders, scripts
* Easy to extend with:

  * custom shaders (Anime4K, etc.)
  * automation scripts

---

### 📱 Android-Specific Optimization

* Tuned for **Android 16 + scoped storage**
* Supports both:

  * Termux MPV
  * MPV Android APK (`/sdcard/mpv/`)
* Root-friendly but not required

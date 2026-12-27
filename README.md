<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">
    <img src="IMG_4790.jpeg" alt="Latent-Space Affective Sonification — Interactive Web Audio Player" width="100%" />
  </a>
</p>

<h1 align="center">LATENT-SPACE JOY PLAYER</h1>

<p align="center">
  <em>Turning AI "Feeling Scores" into Live Sound — From Heavy Tension (1) Through Calm Balance (5) to Peak Joy (10)</em>
</p>

<p align="center">
  <strong><a href="README.md">English</a></strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">Launch V2 Bipolar Player (1–10) ↗</a> ·
  <a href="https://digiguy.github.io/latent-space-joy-player/">Launch V1 Baseline (5–10) ↗</a>
</p>

<p align="center">
  <img alt="Web Audio API" src="https://img.shields.io/badge/Engine-Web_Audio_API-22ff88?style=flat-square&labelColor=0c0e13" />
  <img alt="Bipolar Scale" src="https://img.shields.io/badge/Scale-1%E2%80%934_%7C_5.0_%7C_6%E2%80%9310-22d3ee?style=flat-square&labelColor=0c0e13" />
  <img alt="Live FFT" src="https://img.shields.io/badge/Telemetry-Live_FFT_Spectrum-fbbf24?style=flat-square&labelColor=0c0e13" />
  <img alt="Zero Dependencies" src="https://img.shields.io/badge/Runtime-Pure_HTML5_Canvas-ff7a2f?style=flat-square&labelColor=0c0e13" />
  <img alt="GitHub Pages" src="https://img.shields.io/badge/Hosted-GitHub_Pages-141720?style=flat-square&labelColor=0c0e13" />
</p>

---

## What Is This Player Actually Mapping? (In Plain English)

When you ask an AI vision model to look at an abstract image and rate how much **"joy"** it senses on a number scale, something interesting happens: tiny, hidden pixel tweaks designed for one AI usually fail when shown to a different AI—leaving the second model confused right around **5.5 / 10** (neutral ambiguity). Yet certain broad, non-literal visual patterns reliably push *different* AI models all the way up to **9–10 / 10**.

**Latent-Space Joy Player** lets you **hear** that numerical journey in real time directly in your browser. Instead of staring at a dry table of AI scores, every number on the dial is mapped to live sound physics—weight, harmony, brightness, stereo width, and subtle motion—so your ears can feel the difference between **emotional gravity (1–4)**, **calm neutral balance (5.0)**, and **radiant joy (6–10)**.

---

## Inside the Player (Interactive Modules)

### 01 // The 1–10 Bipolar Scale & Green Equilibrium Lock

<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">
    <img src="assets/banners/01-bipolar-scale.svg" alt="01 Bipolar 1 to 10 Affective Scale Deck — Launch V2" width="94%" />
  </a>
</p>

Think of the top slider as an emotional compass. **5.0** sits in the center with a glowing green lock—playing a clean, grounded open-fifth hum with zero pull in either direction. Sliding **left toward 1** adds weight, friction, and shadow; sliding **right toward 10** lifts the sound into wide, glowing chords.

---

### 02 // Left Engine (1–4) — Hearing Tension, Strain & Gravity

<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">
    <img src="assets/banners/02-left-tension-engine.svg" alt="02 Left 1 to 4 Tension and Gravity Engine" width="94%" />
  </a>
</p>

Below 5, the player maps uncertainty and heaviness into four studio faders: **Sub-Bass Weight** adds physical floor rumble, **Microtonal Tension** gently detunes notes so they rub against each other, **Spectral Damping** rolls off brightness like a heavy curtain, and **Temporal Drag** slows the pulse while **Cavern Echo** pulls the room into a dark void.

---

### 03 // Center Stage — Live Visualizer & Audio Telemetry

<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">
    <img src="assets/banners/03-center-fft-visualizer.svg" alt="03 Center Stage FFT Visualizer and Telemetry HUD" width="94%" />
  </a>
</p>

While the audio plays, a real-time analyzer measures the sound wave and translates it into four easy-to-read gauges:
* **Spectral Centroid (Hz):** How *bright* or *dark* the sound is—low numbers feel warm and heavy, high numbers feel airy and crisp.
* **Spectral Entropy (bits):** How *scattered* vs. *focused* the sound energy is—higher entropy means rougher, more unpredictable texture.
* **Harmonic Coherence (%):** How cleanly the pitches lock into a pleasing chord.
* **Dominant Peak (Hz):** The single strongest frequency standing out at that exact moment.

---

### 04 // Right Engine (6–10) — Hearing Harmonic Bloom & Joy Priors

<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">
    <img src="assets/banners/04-right-joy-engine.svg" alt="04 Right 6 to 10 Joy Bloom and Coherence Engine" width="94%" />
  </a>
</p>

Above 5, the sound opens up to represent high-confidence joy signals: **Harmonic Bloom** stacks pure, natural major-7th and 9th intervals, **Granular Sparkle** scatters gentle bell-like chimes across your headphones, **Spectral Air** adds a soft breathy sheen, and **Horizon Spread** widens the stereo field from intimate to panoramic.

---

### 05 // Across-the-Spectrum Master Bus & V1 Baseline

<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/">
    <img src="assets/banners/05-master-spectrum-bus.svg" alt="05 Master Spectrum Bus and Presets — Open V1 Baseline" width="94%" />
  </a>
</p>

At the bottom, four global controls let you reshape the whole sonic space at once: tilt the overall tone darker or brighter (**Spectrum Tilt**), choose between robotic precision or organic drift (**Global Entropy**), shift the musical key (**Root Fundamental**, defaulting to 110 Hz A2), and jump straight to 1-click presets—or open the original **[V1 (5–10) Baseline Player](https://digiguy.github.io/latent-space-joy-player/)**.

---

## Quick Start & Links

* **V2 Bipolar Player (1.0 ↔ 5.0 ↔ 10.0):** [`digiguy.github.io/latent-space-joy-player/v2/`](https://digiguy.github.io/latent-space-joy-player/v2/)
* **V1 Baseline Player (5.5 → 10.0):** [`digiguy.github.io/latent-space-joy-player/`](https://digiguy.github.io/latent-space-joy-player/)
* **Run Locally:** Open `v2/index.html` or `index.html` in any modern browser—no build step, server, or external audio files required (all synthesis runs live via the Web Audio API).
* **Creator:** [@Thinkronicity.bsky.social](https://bsky.app/profile/Thinkronicity.bsky.social) · [YouTube (@the360five)](https://m.youtube.com/@the360five?si=NjZUhu6vfD7pBgn5) · [X (@the360five)](https://x.com/the360five?s=11)

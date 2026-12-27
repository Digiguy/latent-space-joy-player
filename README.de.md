<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">
    <img src="IMG_4790.jpeg" alt="Latent-Space Affective Sonification — Interaktiver Web-Audio-Player" width="100%" />
  </a>
</p>

<h1 align="center">LATENT-SPACE JOY PLAYER</h1>

<p align="center">
  <em>KI-„Gefühlswerte“ als Live-Klang — Von schwerer Spannung (1) über ruhige Balance (5) bis zu strahlender Freude (10)</em>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <strong><a href="README.de.md">Deutsch</a></strong> ·
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">V2 Bipolar-Player starten (1–10) ↗</a> ·
  <a href="https://digiguy.github.io/latent-space-joy-player/">V1 Basis-Player (5–10) ↗</a>
</p>

<p align="center">
  <img alt="Web Audio API" src="https://img.shields.io/badge/Engine-Web_Audio_API-22ff88?style=flat-square&labelColor=0c0e13" />
  <img alt="Bipolare Skala" src="https://img.shields.io/badge/Skala-1%E2%80%934_%7C_5.0_%7C_6%E2%80%9310-22d3ee?style=flat-square&labelColor=0c0e13" />
  <img alt="Live FFT" src="https://img.shields.io/badge/Telemetrie-Live_FFT_Spektrum-fbbf24?style=flat-square&labelColor=0c0e13" />
  <img alt="Keine Abhängigkeiten" src="https://img.shields.io/badge/Laufzeit-Reines_HTML5_Canvas-ff7a2f?style=flat-square&labelColor=0c0e13" />
  <img alt="GitHub Pages" src="https://img.shields.io/badge/Hosting-GitHub_Pages-141720?style=flat-square&labelColor=0c0e13" />
</p>

---

## Was bildet dieser Player eigentlich ab? (Einfach erklärt)

Wenn man ein KI-Bildmodell bittet, ein abstraktes Bild zu betrachten und auf einer Zahlenskala zu bewerten, wie viel **„Freude“ (Joy)** es darin erkennt, zeigt sich ein spannender Effekt: Winzige, gezielte Pixel-Tricks für ein bestimmtes Modell funktionieren bei anderen KI-Modellen meist nicht – sie bleiben unsicher bei etwa **5,5 / 10** (neutrale Unschärfe) hängen. Bestimmte offene, abstrakte Muster hingegen bringen *verschiedene* KI-Modelle zuverlässig auf **9–10 / 10**.

Der **Latent-Space Joy Player** macht diese Zahlenreise direkt im Browser **hörbar**. Statt trockener Messwerte übersetzt jeder Punkt auf dem Regler die Stimmung in lebendige Klangphysik – Tiefe, Harmonie, Helligkeit, Stereobreite und Bewegung. So hörst du den direkten Unterschied zwischen **Schwere und Spannung (1–4)**, **ruhiger neutraler Mitte (5,0)** und **aufblühender Freude (6–10)**.

---

## Ein Blick in den Player (Interaktive Module)

### 01 // Die bipolare 1–10-Skala & Grüner Gleichgewichts-Lock

<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">
    <img src="assets/banners/01-bipolar-scale.svg" alt="01 Bipolare 1-bis-10-Skala — V2 starten" width="94%" />
  </a>
</p>

Der obere Regler funktioniert wie ein emotionaler Kompass. Bei **5,0** rastet die grün leuchtende Mitte ein – ein ruhiger, reiner Quintklang ohne Zug in eine Richtung. Schiebst du **nach links Richtung 1**, wird der Klang schwerer und dunkler; schiebst du **nach rechts Richtung 10**, öffnet er sich zu weiten, leuchtenden Akkorden.

---

### 02 // Linke Engine (1–4) — Spannung, Druck & Schwere hören

<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">
    <img src="assets/banners/02-left-tension-engine.svg" alt="02 Linke 1-bis-4-Spannungs-Engine" width="94%" />
  </a>
</p>

Unterhalb von 5 formen vier Studio-Regler Unsicherheit und Schwere zu Klang: **Sub-Bass Weight** sorgt für tiefes Fundament, **Microtonal Tension** verstimmt Töne leicht gegeneinander, **Spectral Damping** dämpft die Höhen wie ein schwerer Vorhang, und **Temporal Drag** bremst den Puls ab, während **Cavern Echo** den Raum in eine dunkle Höhle zieht.

---

### 03 // Mittelbühne — Live-Visualizer & Audio-Telemetrie

<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">
    <img src="assets/banners/03-center-fft-visualizer.svg" alt="03 Live-FFT-Visualizer und Telemetrie-HUD" width="94%" />
  </a>
</p>

Während der Klang läuft, vermisst ein Echtzeit-Analysator die Schallwelle und zeigt vier leicht verständliche Kennzahlen an:
* **Spectral Centroid (Hz):** Wie *hell* oder *dunkel* der Klang wirkt – niedrige Werte klingen warm und schwer, hohe Werte luftig und klar.
* **Spectral Entropy (bits):** Wie *verstreut* oder *gebündelt* die Klangenergie ist – höhere Entropie bedeutet rauere, unruhigere Textur.
* **Harmonic Coherence (%):** Wie sauber die Töne zu einem stimmigen Akkord zusammenpassen.
* **Dominant Peak (Hz):** Die aktuell stärkste Einzelfrequenz im Klangbild.

---

### 04 // Rechte Engine (6–10) — Harmonisches Aufblühen & Freude hören

<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/v2/">
    <img src="assets/banners/04-right-joy-engine.svg" alt="04 Rechte 6-bis-10-Freude-Engine" width="94%" />
  </a>
</p>

Oberhalb von 5 öffnet sich das Klangbild für starke Freude-Signale: **Harmonic Bloom** schichtet reine Dur-Sept- und Non-Intervalle, **Granular Sparkle** streut feine glockenartige Lichtpunkte im Stereobild, **Spectral Air** fügt sanften Atem hinzu, und **Horizon Spread** weitet die Bühne von nah bis panoramisch.

---

### 05 // Globaler Master-Bus & V1 Basis-Player

<p align="center">
  <a href="https://digiguy.github.io/latent-space-joy-player/">
    <img src="assets/banners/05-master-spectrum-bus.svg" alt="05 Master-Bus und Presets — V1 öffnen" width="94%" />
  </a>
</p>

Unten steuern vier globale Regler den gesamten Klangraum gleichzeitig: den Gesamtton dunkler oder heller kippen (**Spectrum Tilt**), zwischen stabiler Präzision und organischem Drift wechseln (**Global Entropy**), die Grundtonart verschieben (**Root Fundamental**, Standard 110 Hz A2) und per Klick Presets laden – oder direkt den ursprünglichen **[V1-Basis-Player (5–10)](https://digiguy.github.io/latent-space-joy-player/)** öffnen.

---

## Schnellstart & Links

* **V2 Bipolar-Player (1.0 ↔ 5.0 ↔ 10.0):** [`digiguy.github.io/latent-space-joy-player/v2/`](https://digiguy.github.io/latent-space-joy-player/v2/)
* **V1 Basis-Player (5.5 → 10.0):** [`digiguy.github.io/latent-space-joy-player/`](https://digiguy.github.io/latent-space-joy-player/)
* **Lokal ausführen:** Einfach `v2/index.html` oder `index.html` in einem modernen Browser öffnen – ohne Build-Schritt, Server oder externe Audiodateien (die gesamte Synthese läuft live über die Web Audio API).
* **Ersteller:** [@Thinkronicity.bsky.social](https://bsky.app/profile/Thinkronicity.bsky.social) · [YouTube (@the360five)](https://m.youtube.com/@the360five?si=NjZUhu6vfD7pBgn5) · [X (@the360five)](https://x.com/the360five?s=11)

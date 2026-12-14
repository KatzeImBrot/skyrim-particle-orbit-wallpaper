# Skyrim Particle Orbit

A custom [Lively Wallpaper](https://www.rocksdanister.com/lively/) featuring an animated orbit of glowing particles around the Skyrim dragon emblem. The wallpaper responds to system audio and cursor movement, with configurable glow, particle density, reactivity, and mouse force.

## Preview

<p align="center">
  <img src="assets/preview-gold.png" alt="Skyrim Particle Orbit with gold particles" width="49%">
  <img src="assets/preview-red.png" alt="Skyrim Particle Orbit with red particles" width="49%">
</p>

## Features

- Audio-reactive particle motion and glow
- Separate responses for instrumental and vocal frequency ranges
- Adjustable accent color
- Adjustable particle count
- Adjustable audio sensitivity
- Adjustable cursor repulsion strength
- Smooth cursor-based perspective tilt
- Responsive full-screen canvas rendering
- Optimized particle glow rendering

## Installation

### Lively Wallpaper

1. Install [Lively Wallpaper](https://www.rocksdanister.com/lively/).
2. In Lively, choose **Add Wallpaper**.
3. Select `index.html` from this repository.
4. Set the wallpaper type to an HTML or web wallpaper if prompted.
5. Enable **Audio** support so the particle effect can react to your system audio.

The `LivelyInfo.json` file provides the wallpaper metadata and tells Lively to load `index.html` with audio support.

### Browser Preview

Open `index.html` directly in a modern browser:

```text
index.html
```

Browser preview supports the particle animation and cursor effects. Audio reactivity is provided by Lively through `livelyAudioListener`.

## Customization

The following settings are available in Lively's wallpaper properties panel:

| Setting | Description | Default |
| --- | --- | --- |
| Accent Color | Changes the particle and emblem glow color | `#5bbbff` |
| Particle Count | Changes the number of particles | `250` |
| Audio Reactivity | Adjusts sensitivity to system audio | `1.0` |
| Mouse Repulsion | Adjusts the force applied by the cursor | `1.6` |

These properties are configured in `LivelyProperties.json`.

## Files

- `index.html` - Canvas animation and Lively integration
- `LivelyInfo.json` - Wallpaper metadata
- `LivelyProperties.json` - Customizable property definitions
- `the-elder-scrolls-v-skyrim-icon-light.png` - Center emblem
- `thumbnail.png` - Lively wallpaper thumbnail
- `assets/` - README preview screenshots

## Browser Compatibility

Use a modern browser or a Chromium-based Lively wallpaper runtime. Hardware acceleration is recommended for smoother animation.

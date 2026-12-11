<div align="center">

# 🎄 Snowy Night · 3D Christmas Tree

**A single-file, zero-build, interactive WebGL Christmas scene.**<br/>
Procedural fir trees / cedar forest / log cabin / sparkling snow / day-night cycle / built-in music box (*Jingle Bells*) / six cinematic camera moves.

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-try_it-2ea44f?style=for-the-badge&logo=githubpages&logoColor=white)](https://xia3179679755-ui.github.io/3d-christmas-tree-webgl/)
[![Single File](https://img.shields.io/badge/single_file-170_KB-0b7285?style=for-the-badge&logo=html5&logoColor=white)](index.html)
[![Three.js](https://img.shields.io/badge/Three.js-r170-000000?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![WebGL](https://img.shields.io/badge/WebGL-2.0-990000?style=for-the-badge&logo=webgl&logoColor=white)](#)

[![License](https://img.shields.io/github/license/xia3179679755-ui/3d-christmas-tree-webgl?style=flat-square&color=blue)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/xia3179679755-ui/3d-christmas-tree-webgl?style=flat-square&color=informational)](https://github.com/xia3179679755-ui/3d-christmas-tree-webgl/commits)
[![Repo Size](https://img.shields.io/github/repo-size/xia3179679755-ui/3d-christmas-tree-webgl?style=flat-square&color=blueviolet)](https://github.com/xia3179679755-ui/3d-christmas-tree-webgl)
[![Stars](https://img.shields.io/github/stars/xia3179679755-ui/3d-christmas-tree-webgl?style=flat-square&color=yellow)](https://github.com/xia3179679755-ui/3d-christmas-tree-webgl/stargazers)
[![Issues](https://img.shields.io/github/issues/xia3179679755-ui/3d-christmas-tree-webgl?style=flat-square&color=red)](https://github.com/xia3179679755-ui/3d-christmas-tree-webgl/issues)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-deployed-2ea44f?style=flat-square&logo=githubpages&logoColor=white)](https://xia3179679755-ui.github.io/3d-christmas-tree-webgl/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](https://github.com/xia3179679755-ui/3d-christmas-tree-webgl/pulls)

**English** · [简体中文](README.zh-CN.md)

</div>

---

<div align="center">

![Night panorama](docs/preview/night-panorama.jpg)

<sub>▲ Panoramic snowy night · frame captured from a real screen recording (3840×2158 source)</sub>

</div>

## ✨ Gallery

> Every frame below is a genuine capture from the [demo recording](docs/preview/demo.mp4). Nothing is composited in post.

| Panoramic night / fog light | Warm snow slope (day) |
| :---: | :---: |
| ![night](docs/preview/night-panorama.jpg) | ![day](docs/preview/day-panorama.jpg) |
| **Cabin from afar** | **Looking up at the star** |
| ![cabin](docs/preview/night-cabin.jpg) | ![star](docs/preview/night-star.jpg) |
| **Needle close-up** | **Gifts and street lamp** |
| ![needles](docs/preview/needles.jpg) | ![gifts](docs/preview/gifts.jpg) |

<div align="center">

**▶ Full 25-second recording (4K source, downscaled to 1600p)**

https://github.com/xia3179679755-ui/3d-christmas-tree-webgl/blob/main/docs/preview/demo.mp4

![demo](docs/preview/demo.gif)

</div>

## 🎬 Try it in one click

| Way | How |
| :--- | :--- |
| **Online** | Open <https://xia3179679755-ui.github.io/3d-christmas-tree-webgl/> |
| **Local** | Download [`index.html`](index.html) and double-click it; no Node, no build, no dependencies to install |
| **Embed** | `<iframe src="index.html" width="100%" height="600" frameborder="0"></iframe>` |

> Three.js loads through a CDN importmap. Append `?cdn=fastly` / `?cdn=gcore` / `?cdn=unpkg` / `?cdn=jsdelivr` to switch mirrors.

## 🕹 Controls and shortcuts

| Key | Action |
| :---: | :--- |
| `H` | Hide / show UI buttons (clean screenshot mode) |
| `B` | Toggle the music box |
| `F` | Toggle fullscreen |
| Drag / wheel | Orbit and dolly (OrbitControls with damping) |
| ⚙ top right | Control panel: camera presets, music, snow amount, stars, exposure, snow cover, bloom, timeline |

## 🌨 Feature list

### Scene and modelling
- **Procedural firs**: generated needle geometry (folded three-sided needle clusters plus woody shoot tips). The hero tree and forest trees share one needle generator with `hero` / `outer` / `forest` scales.
- **Cedar forest**: a surrounding fir belt plus distant ridge silhouettes, giving clear depth layering.
- **Log cabin**: timber walls, snow-laden roof, lit windows, porch lantern, chimney with rising smoke.
- **Ground detail**: undulating snow terrain, fences, stone piles, footprints, gift boxes, candy canes, bell ornaments, street lamps and small lanterns.

### Materials and shading
- **Needle snow shader** injected via `onBeforeCompile`: frost mixes in by world normal and facing direction — real shading, not a decal.
- **Snow sparkle shader**: world-coordinate grid hash plus view-dependent glint phase, twinkling near and fading far.
- **Winter environment probe** generated with PMREM (cool panoramic reflection) so metal spheres and gilded bells reflect convincingly.
- ACES Filmic tone mapping plus `UnrealBloomPass` bloom, giving night lighting a natural spill.

### Dynamic systems
- **Day-night cycle**: 24-hour timeline, draggable, optionally synced to local time or looping automatically. Light intensity, exposure, window glow, in-tree lights and bloom all track the hour.
- **Night meteor shower / orbiting meteor trails**: meteors with their own light source, trails and cool halos.
- **Dynamic snow light**: falling snow coupled with reflected light patches on the ground.
- **Lantern sway**: fire flicker at varying frequency, warm light spreading across the snow.
- **Auto slow orbit**: the camera drifts once idle and pauses the moment the mouse intervenes.

### Audio
- **Built-in music box synth**: *Jingle Bells* synthesised procedurally with pure WebAudio — wooden resonance through a band-pass filter plus arpeggiated chords. **No external audio files.** (If a `bgm.mp3` sits beside `index.html`, it takes priority.)

### Also
- Six **cinematic camera presets** with `easeInOutCubic` transitions.
- Every parameter adjustable live (snow, stars, exposure, snow cover, sparkle, bloom, speed, volume) with no reload.
- Responsive fullscreen canvas, adaptive DPR (capped at 2×), live FPS readout.

## Languages and why each one

Two languages, one file, no build step.

| Language | What it owns | Why this language |
|---|---|---|
| **JavaScript** (ES Module) | The entire scene: procedural fir generation, needle and snow shaders, day-night state machine, camera presets, WebAudio music-box synthesis, OrbitControls wiring. | The browser executes only JavaScript natively, and this project has no build step — what you read is what runs. Everything that must react to a clock tick, a mouse drag or a slider lives here. |
| **GLSL** | Per-pixel and per-vertex work: the needle-snow blend injected via `onBeforeCompile`, the snow sparkle grid hash, the star glow, the street-lamp halos. | Frost accumulation is a per-fragment decision that depends on world normal and view direction. That is thousands of independent evaluations per frame — a job only the GPU can do, described in the pipeline's single shading language. |
| **HTML + CSS** | Fullscreen canvas, the gear panel, the slider stack, responsive layout, the loading overlay. | Declarative markup gives the control panel real focus order and semantics without hand-written event plumbing; CSS owns every responsive rule and transition. |
| **Three.js** (r170, via CDN importmap) | Scene graph, material system, post-processing chain, PMREM environment probe. | Reimplementing a WebGL2 scene graph and PBR material pipeline would be weeks of work with no payoff. The importmap lets the browser resolve one dependency by URL, so the repository still stays a single file. |

### Why one file and no build

The deliverable is a scene you can send someone. Adding a bundler would mean a `node_modules` tree, a build artifact and a stale-dist problem — for 170 KB of code. Keeping it single-file means double-clicking it works, and every line in the repository is the line that runs.

---

## 🚀 Stack

| Layer | Choice |
| :--- | :--- |
| Rendering | Three.js r170 (WebGL2 / ESM importmap) |
| Post-processing | EffectComposer + RenderPass + UnrealBloomPass + OutputPass |
| Materials | MeshStandardMaterial + custom `onBeforeCompile` shader injection |
| Environment | PMREMGenerator procedural probe |
| Audio | WebAudio API (OscillatorNode + BiquadFilter + GainNode) |
| Interaction | OrbitControls + native DOM control panel |
| Build | **None.** One `index.html`, double-click to run |

## 📁 Layout

```text
3d-christmas-tree-webgl/
├── index.html                 # complete scene (single file, ~170 KB)
├── README.md                  # English (this file)
├── README.zh-CN.md            # 简体中文
├── LICENSE
├── .gitignore
└── docs/
    └── preview/               # showcase assets
        ├── demo.mp4           # 25-second recording (1600p)
        ├── demo.gif           # looping animation (~6 MB)
        ├── poster.jpg
        ├── night-panorama.jpg
        ├── day-panorama.jpg
        ├── night-cabin.jpg
        ├── night-star.jpg
        ├── needles.jpg
        └── gifts.jpg
```

## 🎛 Customising

| Want to change | Where |
| :--- | :--- |
| Camera positions | the six `pos` / `target` entries in `this.presets` inside `setupUIAndControls()` |
| Background music | drop a `bgm.mp3` next to `index.html` for priority playback, or edit the `melody` table in `JingleBellsMusicBoxSynth` |
| Default snow / stars / exposure | the `value` attributes of `sl-snow-level` / `sl-star-prominence` / `sl-exposure` in the HTML |
| Day-night pacing | the `dayNightLightFactor` curve in `updateDayNightState()` |
| CDN mirror | the `cdnMap` object at the top |

## ⚠️ Performance notes

- The scene is fully procedural geometry with a lot of needle triangles. **On mid-range or integrated GPUs, lower the resolution or turn bloom off.**
- It runs on mobile, but first-time geometry generation takes 1–3 seconds (a loading overlay covers it).
- Reference: an RTX-class discrete GPU reaches about 160 FPS at 3840×2158; on integrated graphics at 1080p, disable bloom.

## 📄 License

[MIT](LICENSE) © 2026 Lily Sterling

<div align="center">
<sub>If this tree added a little light to your winter, a ⭐ Star is welcome.</sub>
</div>

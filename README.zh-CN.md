<div align="center">

# 🎄 冬夜星光 · 3D 圣诞树

[English](README.md) - **简体中文**

**Snowy Night 3D Christmas Tree** — 一个单文件、零构建、可交互的 WebGL 圣诞场景。<br/>
物理冷杉 / 雪松林 / 木屋 / 雪地星闪 / 昼夜循环 / 内置八音盒《Jingle Bells》/ 六机位电影运镜。

[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-在线试玩-2ea44f?style=for-the-badge&logo=githubpages&logoColor=white)](https://xia3179679755-ui.github.io/3d-christmas-tree-webgl/)
[![Single File](https://img.shields.io/badge/单文件-170_KB-0b7285?style=for-the-badge&logo=html5&logoColor=white)](index.html)
[![Three.js](https://img.shields.io/badge/Three.js-r170-000000?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![WebGL](https://img.shields.io/badge/WebGL-2.0-990000?style=for-the-badge&logo=webgl&logoColor=white)](#)

[![License](https://img.shields.io/github/license/xia3179679755-ui/3d-christmas-tree-webgl?style=flat-square&color=blue)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/xia3179679755-ui/3d-christmas-tree-webgl?style=flat-square&color=informational)](https://github.com/xia3179679755-ui/3d-christmas-tree-webgl/commits)
[![Repo Size](https://img.shields.io/github/repo-size/xia3179679755-ui/3d-christmas-tree-webgl?style=flat-square&color=blueviolet)](https://github.com/xia3179679755-ui/3d-christmas-tree-webgl)
[![Stars](https://img.shields.io/github/stars/xia3179679755-ui/3d-christmas-tree-webgl?style=flat-square&color=yellow)](https://github.com/xia3179679755-ui/3d-christmas-tree-webgl/stargazers)
[![Forks](https://img.shields.io/github/forks/xia3179679755-ui/3d-christmas-tree-webgl?style=flat-square&color=orange)](https://github.com/xia3179679755-ui/3d-christmas-tree-webgl/network/members)
[![Issues](https://img.shields.io/github/issues/xia3179679755-ui/3d-christmas-tree-webgl?style=flat-square&color=red)](https://github.com/xia3179679755-ui/3d-christmas-tree-webgl/issues)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-deployed-2ea44f?style=flat-square&logo=githubpages&logoColor=white)](https://xia3179679755-ui.github.io/3d-christmas-tree-webgl/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](https://github.com/xia3179679755-ui/3d-christmas-tree-webgl/pulls)

</div>

---

<div align="center">

![冬夜全景](docs/preview/night-panorama.jpg)

<sub>▲ 全景雪夜 · 实机录屏截帧（3840×2158 原片）</sub>

</div>

## ✨ 效果展示

> 以下画面全部来自 [demo 录屏](docs/preview/demo.mp4) 的真实截帧，没有任何后期合成。

| 全景雪夜 / 雾光 | 温雪山坡（白天） |
| :---: | :---: |
| ![night](docs/preview/night-panorama.jpg) | ![day](docs/preview/day-panorama.jpg) |
| **远眺木屋** | **仰望星顶** |
| ![cabin](docs/preview/night-cabin.jpg) | ![star](docs/preview/night-star.jpg) |
| **针叶特写** | **礼物与路灯** |
| ![needles](docs/preview/needles.jpg) | ![gifts](docs/preview/gifts.jpg) |

<div align="center">

**▶ 25 秒完整录屏（4K 源，压至 1600p）**

https://github.com/xia3179679755-ui/3d-christmas-tree-webgl/blob/main/docs/preview/demo.mp4

![demo](docs/preview/demo.gif)

</div>

## 🎬 一键体验

| 方式 | 操作 |
| :--- | :--- |
| **在线** | 打开 <https://xia3179679755-ui.github.io/3d-christmas-tree-webgl/> |
| **本地** | 下载 [`index.html`](index.html)，双击即可；无需 Node、无需构建、无需联网安装依赖 |
| **嵌入** | `<iframe src="index.html" width="100%" height="600" frameborder="0"></iframe>` |

> Three.js 走 CDN importmap 加载，可加 `?cdn=fastly` / `?cdn=gcore` / `?cdn=unpkg` / `?cdn=jsdelivr` 切换镜像线路。

## 🕹 交互与快捷键

| 按键 | 功能 |
| :---: | :--- |
| `H` | 隐藏 / 呼出界面按钮（纯净截图模式） |
| `B` | 开关八音盒音乐 |
| `F` | 切换全屏 |
| 鼠标拖拽 / 滚轮 | 环绕旋转、拉近拉远（OrbitControls，带阻尼） |
| 右上角 ⚙ | 控制面板：机位预设、音乐、雪量、星点、曝光、积雪、辉光、时间轴 |

## 🌨 功能清单

### 场景与建模
- **物理冷杉**：程序化生成的针叶几何（三棱折叠针簇 + 木质新梢），主树与林间树共用同一套针叶生成器，分 `hero` / `outer` / `forest` 三种规格。
- **雪松林**：环绕式冷杉林 + 远景山脊剪影，视线层次分明。
- **林间木屋**：原木墙体、屋顶积雪、暖光窗、门廊提灯、烟囱与炊烟。
- **地面细节**：雪地起伏地形、栅栏、石堆、踏雪脚印、礼物盒、糖果杖、铃铛挂饰、路灯与小提灯。

### 材质与着色
- `onBeforeCompile` 注入的**针叶积雪着色器**：按世界法线与朝向混合霜雪，非贴图假雪。
- **雪地星闪 sparkle shader**：世界坐标网格哈希 + 视角相关的 glint 相位，近处闪烁、远处淡出。
- PMREM 生成的**冬季环境光探针**（冷调全景反射），金属球与镀金铃铛反射真实。
- ACES Filmic 色调映射 + `UnrealBloomPass` 辉光，夜景灯光自然溢光。

### 动态系统
- **昼夜交替**：24 小时时间轴，可手动拖动，也可跟随本地时间实时同步或自动循环；光强、曝光、窗光、树内灯、辉光随时刻联动。
- **夜间流星雨 / 环绕流星拖尾**：独立光源流星，带拖尾与冷光晕。
- **动态雪光**：飘雪 + 地面反射光斑联动。
- **提灯摇曳**：火光频率抖动（flicker），暖光在雪面扩散。
- **自动慢旋**：相机闲置时自动缓速环绕，鼠标介入即暂停。

### 音频
- **内置八音盒合成器**：纯 WebAudio 程序化合成《Jingle Bells》，木质共鸣箱带通滤波 + 分解和弦，**零外部音频文件依赖**（同目录存在 `bgm.mp3` 时自动优先播放）。

### 其他
- 6 组**电影级机位预设**，切换用三次缓动（easeInOutCubic）做运镜过渡。
- 全参数实时调节（雪量 / 星点 / 曝光 / 积雪 / 星闪 / 辉光 / 变速 / 音量），无重载。
- 响应式全屏 canvas，DPR 自适应（上限 2×），实时 FPS 显示。

## 用了哪些语言，为什么用

两种语言，一个文件，没有构建步骤。

| 语言 | 负责什么 | 为什么用它 |
|---|---|---|
| **JavaScript**（ES Module） | 整个场景：程序化冷杉生成、针叶与积雪着色、昼夜状态机、机位预设、WebAudio 八音盒合成、OrbitControls 接线。 | 浏览器原生只能执行 JavaScript，而这个项目没有构建步骤 —— 你读到的就是实际运行的代码。所有必须响应时钟、鼠标拖拽或滑杆的逻辑都在这里。 |
| **GLSL** | 逐像素与逐顶点的工作：通过 `onBeforeCompile` 注入的针叶积雪混合、雪地星闪网格哈希、星光辉光、路灯光晕。 | 积雪是取决于世界法线与视线方向的逐片元判断，每帧要做上万次独立求值 —— 只有 GPU 能做，而 GLSL 是图形管线唯一的着色语言。 |
| **HTML + CSS** | 全屏画布、齿轮面板、滑杆组、响应式布局、加载遮罩。 | 声明式标记让控制面板天然具备焦点顺序与语义，无需手写事件布线；CSS 承担全部响应式规则与过渡动画。 |
| **Three.js**（r170，CDN importmap） | 场景图、材质系统、后处理链、PMREM 环境探针。 | 从零重写一套 WebGL2 场景图与 PBR 材质管线要花几周且没有额外收益。importmap 让浏览器按 URL 解析一个依赖，仓库因此仍能保持单文件。 |

### 为什么单文件、为什么不做构建

交付物是一个可以直接发给他人的场景。引入打包器意味着 `node_modules` 目录、构建产物和 dist 过期问题 —— 而全部代码只有 170 KB。保持单文件意味着双击就能跑，仓库里每一行都是实际运行的那一行。

---

## 🚀 技术栈

| 层 | 选型 |
| :--- | :--- |
| 渲染 | Three.js r170（WebGL2 / ESM importmap） |
| 后期 | EffectComposer + RenderPass + UnrealBloomPass + OutputPass |
| 材质 | MeshStandardMaterial + 自定义 `onBeforeCompile` 着色器注入 |
| 环境光 | PMREMGenerator 程序化环境探针 |
| 音频 | WebAudio API（OscillatorNode + BiquadFilter + GainNode 编排） |
| 交互 | OrbitControls + 原生 DOM 控制面板 |
| 构建 | **无**。单个 `index.html`，双击即跑 |

## 📁 目录结构

```text
3d-christmas-tree-webgl/
├── index.html                 # 完整场景（单文件，约 170 KB）
├── README.md
├── LICENSE
├── .gitignore
└── docs/
    └── preview/               # README 展示素材
        ├── demo.mp4           # 25 秒录屏（1600p）
        ├── demo.gif           # 循环动图（约 6 MB）
        ├── poster.jpg
        ├── night-panorama.jpg
        ├── day-panorama.jpg
        ├── night-cabin.jpg
        ├── night-star.jpg
        ├── needles.jpg
        └── gifts.jpg
```

## 🎛 自定义

| 想改什么 | 改哪里 |
| :--- | :--- |
| 相机机位 | `setupUIAndControls()` 里的 `this.presets` 六组 `pos` / `target` |
| 背景音乐 | 放一个 `bgm.mp3` 到 `index.html` 同目录自动优先播放；或改 `JingleBellsMusicBoxSynth` 的 `melody` 谱表 |
| 默认雪量 / 星点 / 曝光 | HTML 里 `sl-snow-level` / `sl-star-prominence` / `sl-exposure` 的 `value` |
| 昼夜节奏 | `updateDayNightState()` 中的 `dayNightLightFactor` 曲线 |
| CDN 镜像 | 顶部 `cdnMap` 对象 |

## ⚠️ 性能说明

- 场景为全程序化几何 + 大量针叶三角形，**中低端集显建议下调分辨率或关闭辉光**。
- 移动端可跑，首次生成几何需要 1–3 秒（页面有加载遮罩）。
- 参考：RTX 级独显 3840×2158 约 160 FPS；集显 1080p 建议关闭 Bloom。

## 📄 License

[MIT](LICENSE) © 2026 Lily Sterling

<div align="center">
<sub>如果这棵树给你的冬天添了一点光，欢迎点个 ⭐ Star。</sub>
</div>

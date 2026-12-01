# Cinematic Web ⚡

> **Production-grade Three.js, WebGL Shaders & Playable 3D Scenes — Zero Blender, Zero External Assets, 100% Free & MIT Open Source.**
> 零 Blender 建模、零外部贴图音频依赖：纯原生 Three.js + 自定义 GLSL 着色器 + Web Audio 合成手搓电影级 3D 网页场景，打开浏览器即玩，源码 MIT 免费开源。

---

## 🎮 Live Playable Scenes (点击直达在线实机体验)

| # | Scene | Stack | Live Preview |
| :- | :--- | :--- | :--- |
| **02** | **Northlight — The Arctic Thawhouse (`《北极光》极地暖屋·极光海面·灯船海鸥`)** | `Three.js` · `Multi-Curtain FBM Aurora GLSL` · `Gerstner Ocean Reflection Shader` · `Procedural Web Audio` | **[▶ Launch Live 3D Scene](https://superjiangs.github.io/cinematic-web/aurora/)** |
| **01** | **Greymourn — Gothic Dragon Bridge (`暗黑魂系雨夜城堡巨龙实机演示`)** | `Three.js` · `Custom Wet-Stone Specular Map` · `Procedural Dragon Rig` · `Cloth Cape Physics` | **[▶ Launch Live 3D Scene](https://superjiangs.github.io/cinematic-web/greymourn/)** |

---

## 🌌 Inside Scene 02: `Northlight — The Arctic Thawhouse` Architecture Breakdown

1. **Multi-Curtain Volumetric Aurora Borealis Shader (`多层立体极光帷幕 GLSL 着色器`)**
   - 5 stacked sinusoidal ribbon meshes driven by multi-octave Simplex/FBM noise, vertical ray striations, emerald-green (`#18ff9c`) to high-altitude violet/magenta (`#b44cff`) spectral transitions, and interactive `Aurora storm` / `Solar flare` / `Emerald calm` modes.
2. **Custom Arctic Ocean Reflection Shader (`海面极光倒影 + 弦月银鳞 + 暖屋浮标水波着色器`)**
   - Multi-directional Gerstner wave normals with Fresnel grazing reflectivity, broken horizontal wave-stripe reflections of the live overhead aurora curtains, shimmering crescent-moon specular column, warm amber cabin-window reflections, and emerald buoy water glow.
3. **Zero-Blender Procedural Nordic Island (`纯代码几何生成雪岛木屋·冒烟烟囱·灯船·海鸥`)**
   - Translucent glass-gable timber cabin with glowing interior hearth, rising curling white chimney smoke particles, catenary string lights, left bobbing green navigation buoy, right rocking fishing light-boat (`灯船`) with mast lantern, craggy distant icebergs, and 9 flapping seagulls circling overhead.
4. **Glassmorphic Camera & Procedural Web Audio Dock (`底部毛玻璃多机位切换 + 纯代码合成海浪风声`)**
   - Switch seamlessly between `Free flight` (OrbitControls), `Cabin hearth`, `Light-boat`, and `Aurora zenith`, plus zero-MP3 Web Audio brown/pink-noise ocean surf & arctic wind synthesis.

---

## 🛠️ Inside Scene 01: `Greymourn` Architecture Breakdown

1. **Procedural Wet Cobblestone & Puddle Specular Pipeline (`零外部大图贴图 · 程序化雨夜石板积水反射`)**
   - Dynamically synthesizes diffuse, bump/normal, and puddle-roughness canvas maps at boot so dark rain-slicked flagstones reflect the stormy gothic sky, cathedral silhouettes, and the dragon's fiery eyes without heavy 20MB texture downloads.
2. **Articulated Winged Dragon Boss Rig (`多关节振翅呼吸巨龙 + 视线锁定追踪`)**
   - Multi-bone procedural hierarchy: ribbed membrane wings with phase-lagged flapping, breathing chest cavity, swaying spiked tail, glowing ember eyes that lock onto the knight's world position, and rising ash/ember GPU particle streams.
3. **Playable Third-Person Souls Knight & Vertex Cloth Cape (`第三人称骑士操控 + 披风实时风场物理`)**
   - Full `WASD` movement, `Shift` sprint, `Space` dodge-roll, `Left Click` broadsword combo with flame arc trail, `E` Estus heal, and `F` Dragonfire cast, paired with real-time vertex-displaced cloth physics on the knight's cloak.
4. **1:1 Souls-Like Diegetic HUD & Boss Phase Trigger (`全套魂系血条/精力条/方位雷达/近身触发巨龙血条`)**
   - Includes medieval crest shield, HP/FP/Stamina bars, live radar minimap with directional vision cone, 4-slot diamond equipment D-pad, and dynamic boss-fight awakening when approaching the Reliquary altar.

---

## 🚀 Run Locally in 5 Seconds

Zero build step required — pure ES Modules:

```bash
git clone https://github.com/superjiangs/cinematic-web.git
cd cinematic-web
npx serve .
# Open http://localhost:3000/aurora/ or http://localhost:3000/greymourn/
```

## 📄 License

MIT © [@CodingWeb3](https://x.com/CodingWeb3) · [superjiangs](https://github.com/superjiangs)

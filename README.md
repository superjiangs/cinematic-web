# Cinematic Web ⚡

> **Production-grade Three.js, WebGL Shaders & Playable 3D Landing Page Scenes — 100% Free & MIT Open Source.**
> 专治各种 $199 收费网页 3D 课程与付费模板：纯原生 Three.js + 自定义着色器手搓复刻，打开浏览器即玩，源码 MIT 免费开源。

---

## 🎮 Live Playable Scenes (点击直达在线实机试玩)

| # | Scene | Stack | Live Preview |
| :- | :--- | :--- | :--- |
| **01** | **Greymourn — Gothic Dragon Bridge (暗黑魂系雨夜城堡巨龙实机演示)** | `Three.js` · `Custom Wet-Stone Specular Map` · `Procedural Dragon Rig` · `Cloth Cape Physics` | **[▶ Launch Live 3D Scene](https://superjiangs.github.io/cinematic-web/greymourn/)** |

---

## 🛠️ Inside Scene 01: `Greymourn` Architecture Breakdown

1. **Procedural Wet Cobblestone & Puddle Specular Pipeline (`零外部大图贴图 · 程序化雨夜石板积水反射`)**
   - Dynamically synthesizes diffuse, bump/normal, and puddle-roughness canvas maps at boot so dark rain-slicked flagstones reflect the stormy gothic sky, cathedral silhouettes, and the dragon's fiery eyes without heavy 20MB texture downloads.
2. **Articulated Winged Dragon Boss Rig (`多关节振翅呼吸巨龙 + 视线锁定追踪`)**
   - Multi-bone procedural hierarchy:ribbed membrane wings with phase-lagged flapping, breathing chest cavity, swaying spiked tail, glowing ember eyes that lock onto the knight's world position, and rising ash/ember GPU particle streams.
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
# Open http://localhost:3000/greymourn/
```

## 📄 License

MIT © [@CodingWeb3](https://x.com/CodingWeb3) · [superjiangs](https://github.com/superjiangs)

# Build 0.6 — MDECRAFT archive

**MDE — Made Distance Ease | Version snapshot | Development preview**

This permanent version branch contains screenshots of the Build 0.6 interface, all ten templates, the new voxel tools, and a playable demo of the MDECRAFT expansion. It does **not** contain the full editor. Go to the [main MDE branch](https://github.com/sussybocca/MDE/tree/MDE), open [Releases](https://github.com/sussybocca/MDE/releases/tag/build-0.6), and download `MDE-Engine-Build-0.6.zip` for the full compiled HTML, documentation, credits and license.

## 🌲 What changed

MDECRAFT replaces Block Worlds with an editable, native C/WASM first-person voxel sandbox. The new template supports crosshair selection, terrain and tree destruction, face-relative placement, material selection, procedural textures, cached chunks, greedy meshing and saved voxel edits. Build 0.6 includes 320 registered blocks, of which 20 are new InfinityWorld operations, and ten templates total. The original full wildlife, bosses, ecosystem and GPU targets remain incomplete.

## 🎮 Demo

[Download Build-0.6-DEMO.html](Build-0.6-DEMO.html) (open locally; GitHub's file preview does not execute HTML). Click Play, use WASD, mouse look, left click to break, right click to place, 1–9 or scroll to select material, C/V/X to choose a mode, P to save. If pointer lock is unavailable, drag to aim. The demo is the real exported MDECRAFT project, not the full editor: only MDECRAFT is playable, only the 20 newly introduced blocks are listed, and shared native WASM primitives are retained to run the project. The full old block catalog and other templates are not included.

## 📸 Screenshots

These are actual captures from the rebuilt Build 0.6 and its standalone demo, grouped by interface feature. They illustrate the available UI and templates, not exhaustive tests of every block parameter.

<details>
<summary>MDECRAFT (6 screenshots)</summary>

**MDECRAFT editable workspace and native first-person viewport**

![MDECRAFT editable workspace and native first-person viewport](screenshots/mdecraft-studio.png)

**Natural voxel destroyed; edit count updated**

![Natural voxel destroyed; edit count updated](screenshots/mdecraft-break.png)

**Face-relative placement**

![Face-relative placement](screenshots/mdecraft-place.png)

**Material hotbar selection**

![Material hotbar selection](screenshots/mdecraft-hotbar.png)

**Playable standalone MDECRAFT demo**

![Playable standalone MDECRAFT demo](screenshots/mdecraft-demo.png)

**20 new InfinityWorld block references**

![20 new InfinityWorld block references](screenshots/demo-new-blocks.png)

</details>

<details>
<summary>Templates (11 screenshots)</summary>

**The Forgotten Lands — 207 BCE**

![The Forgotten Lands — 207 BCE](screenshots/template-01-the-forgotten-lands-207-bce.png)

**Open Frontier**

![Open Frontier](screenshots/template-02-open-frontier.png)

**MDECRAFT**

![MDECRAFT](screenshots/template-03-mdecraft.png)

**Kingdom Origins**

![Kingdom Origins](screenshots/template-04-kingdom-origins.png)

**Velocity Rush**

![Velocity Rush](screenshots/template-05-velocity-rush.png)

**Factory Empire**

![Factory Empire](screenshots/template-06-factory-empire.png)

**Midnight Signal**

![Midnight Signal](screenshots/template-07-midnight-signal.png)

**Infinite Runner**

![Infinite Runner](screenshots/template-08-infinite-runner.png)

**Life in Motion**

![Life in Motion](screenshots/template-09-life-in-motion.png)

**Algorithm Universe**

![Algorithm Universe](screenshots/template-10-algorithm-universe.png)

**Forgotten Lands dialogue interaction**

![Forgotten Lands dialogue interaction](screenshots/living-dialogue.png)

</details>

<details>
<summary>Studio (15 screenshots)</summary>

**Welcome screen**

![Welcome screen](screenshots/welcome.png)

**All ten template cards**

![All ten template cards](screenshots/template-gallery.png)

**Grid workspace view**

![Grid workspace view](screenshots/layout-grid.png)

**Flow workspace view**

![Flow workspace view](screenshots/layout-flow.png)

**Focus workspace view**

![Focus workspace view](screenshots/layout-focus.png)

**Tree workspace view**

![Tree workspace view](screenshots/layout-tree.png)

**Split workspace view**

![Split workspace view](screenshots/layout-split.png)

**Overview workspace view**

![Overview workspace view](screenshots/layout-overview.png)

**Easy mode**

![Easy mode](screenshots/mode-easy.png)

**Creator mode**

![Creator mode](screenshots/mode-creator.png)

**Developer mode**

![Developer mode](screenshots/mode-developer.png)

**Collapsed block grids**

![Collapsed block grids](screenshots/blockfold.png)

**QuickBuild system presets**

![QuickBuild system presets](screenshots/quickbuild.png)

**Alternate theme**

![Alternate theme](screenshots/theme.png)

**Saved project reopened**

![Saved project reopened](screenshots/reopened-project.png)

</details>

<details>
<summary>Block categories (18 screenshots)</summary>

**Events block category**

![Events block category](screenshots/category-events.png)

**Movement block category**

![Movement block category](screenshots/category-movement.png)

**Physics block category**

![Physics block category](screenshots/category-physics.png)

**Graphics block category**

![Graphics block category](screenshots/category-graphics.png)

**Animation block category**

![Animation block category](screenshots/category-animation.png)

**Logic block category**

![Logic block category](screenshots/category-logic.png)

**Mathematics block category**

![Mathematics block category](screenshots/category-mathematics.png)

**Variables and Data block category**

![Variables and Data block category](screenshots/category-variables-and-data.png)

**Algorithms block category**

![Algorithms block category](screenshots/category-algorithms.png)

**Characters and Intelligence block category**

![Characters and Intelligence block category](screenshots/category-characters-and-intelligence.png)

**Worlds and Terrain block category**

![Worlds and Terrain block category](screenshots/category-worlds-and-terrain.png)

**Audio block category**

![Audio block category](screenshots/category-audio.png)

**User Interfaces block category**

![User Interfaces block category](screenshots/category-user-interfaces.png)

**Input and Controls block category**

![Input and Controls block category](screenshots/category-input-and-controls.png)

**Game Systems block category**

![Game Systems block category](screenshots/category-game-systems.png)

**Storage and Projects block category**

![Storage and Projects block category](screenshots/category-storage-and-projects.png)

**Cameras and Lighting block category**

![Cameras and Lighting block category](screenshots/category-cameras-and-lighting.png)

**InfinityWorld block category**

![InfinityWorld block category](screenshots/category-infinityworld.png)

</details>

<details>
<summary>Creation tools (10 screenshots)</summary>

**Debugger**

![Debugger](screenshots/tool-debug.png)

**PixelForge**

![PixelForge](screenshots/tool-pixel.png)

**ModelForge**

![ModelForge](screenshots/tool-model.png)

**MotionForge**

![MotionForge](screenshots/tool-motion.png)

**WorldBuilder**

![WorldBuilder](screenshots/tool-world.png)

**Asset manager**

![Asset manager](screenshots/tool-assets.png)

**SpriteForge**

![SpriteForge](screenshots/tool-atlas.png)

**SoundVault**

![SoundVault](screenshots/tool-vault.png)

**Dialogue editor**

![Dialogue editor](screenshots/tool-dialogue.png)

**Audio settings and credits**

![Audio settings and credits](screenshots/audio-settings.png)

</details>

<details>
<summary>Learning (2 screenshots)</summary>

**Offline Encyclopedia**

![Offline Encyclopedia](screenshots/encyclopedia.png)

**EaseGuide courses**

![EaseGuide courses](screenshots/courses.png)

</details>

## 📜 License and attribution

Original concept and maintenance: [@sussybocca](https://github.com/sussybocca). Heavily AI-generated with ChatGPT by OpenAI. See [LICENSE](LICENSE). The demo retains the required MADE WITH MDE branding and link. Third-party material remains subject to its own terms.

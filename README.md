# MDE — Made Distance Ease

**Drag. Drop. Create Anything.**

**Genesis 2.0 · Development build · C / WebAssembly · Offline · Local use**

![Actual MDE Studio screenshot](docs/screenshots/studio-preview.webp)

> **AI transparency:** MDE was heavily AI-generated with **ChatGPT by OpenAI**. Original concept, direction and project maintenance: [@sussybocca](https://github.com/sussybocca). The maintainer does not claim to have personally written the entire implementation.

## 🎮 What is MDE?

Made Distance Ease is an experimental visual game engine designed to make game creation approachable without requiring traditional programming syntax. Its drag-and-drop EaseBlock language lets creators assemble events, movement, physics, variables, algorithms and game systems through a visual editor. MDE is intended for local use, with no required account, online service or paid AI API.

The engine uses original C source and header files compiled into WebAssembly. Native code executes game instructions, manages simulation state, performs software rendering and processes algorithms. HTML and CSS provide the studio interface, while JavaScript connects browser input, audio, file dialogs and the native runtime. The build embeds the runtime, templates, documentation and branding in a single portable HTML file.

To begin, open the compiled HTML in a modern browser and choose a blank game or one of ten editable starter templates. Search the library for a block, drag it into a grid, and configure its dropdowns, numeric settings or toggles. Start the preview with Play, focus the game canvas and use the controls defined by the project. Many starter games use WASD, arrow keys and Space.

EaseGrid organizes programming into separate modules, with BlockFold allowing scripts to be collapsed without disabling them. Six workspace views and three complexity modes make it possible to move from simple visual programming toward more detailed runtime inspection. QuickBuild inserts editable block sequences for common systems instead of hiding their logic behind an inaccessible preset.

MDE combines 2D artwork and a native CPU-based 3D renderer with integrated tools for pixels, meshes, animation, terrain and audio. Creators can experiment with procedural generation, character behavior, game rules, inventory, score systems and custom functions. The current build is a development version, not a fully mature professional engine; advanced graphics and simulation features remain incomplete.

EaseGuide provides interactive courses, and the offline Encyclopedia includes 300 block references and 120 additional guides. The native debugger helps inspect execution and step through instructions. Save downloads an editable project, and Export game packages a playable HTML containing the runtime and game data, subject to the local-use license.

## 🚀 Getting started

The compiled distribution is named `MDE-Genesis-2.0-DEVELOPMENT.html`. Once you have the build, open it directly in Firefox or Chromium, or on Ubuntu run:

```bash
xdg-open MDE-Genesis-2.0-DEVELOPMENT.html
```

1. Choose **Create blank game** or **Explore 10 templates**.
2. Open or create an EaseGrid and add blocks from the library.
3. Configure block parameters and press **Play**.
4. Use **Pause**, **Step**, and **Debugger** to inspect your game.
5. Select **Save** to download an editable .mde project; **Open** restores it.
6. Select **Export game** to produce a standalone playable HTML for local use.

Always keep downloaded project backups; browser recovery storage on local file origins may vary. This repository is being populated separately from the development archive.

## 🧩 Features

| System | Current functionality |
|---|---|
| EaseBlock | 300 registered block definitions across 17 categories |
| EaseGrid / BlockFold | Modular workspaces, folding, ordering, tabs, scoped variables and functions |
| Workspace views | Grid, Flow, Focus, Tree, Split, Overview |
| Editor | Easy, Creator and Developer modes; themes; search; undo/redo; adjustable panels |
| QuickBuild / EaseSense | Editable system presets and contextual recommendations |
| BlockCore | Native instruction execution, functions, loops and validation |
| DimensionCore | CPU 2D/3D rasterizer, depth buffer, camera, terrain, basic lighting and fog |
| DimensionPhysics | Basic 2D/3D physics, gravity, collision and movement |
| ModelForge | Procedural models, mesh editing, OBJ import/export |
| MotionForge | Articulated procedural movement and editable animation keys |
| PixelForge | 32×32 art, four layers, eight frames, drawing and PNG I/O |
| WorldBuilder | Terrain, maze generation, tiles and world actions |
| MindBlocks / algorithms | Native needs simulation, maze and pathfinding operations |
| Audio and assets | Native synthesis, four imported mono clips up to five seconds each |
| EaseGuide | 12 interactive courses |
| Encyclopedia | 420 reference and guide entries, runnable block examples |
| Debugger | Native breakpoints, stepping and runtime inspector |
| Storage and exporter | Editable .mde files and standalone game HTML |

## 🕹️ Ten editable templates

| Template | Gameplay |
|---|---|
| Pixel Adventure | Two-level platformer and collectibles |
| Open Frontier | 3D exploration and roaming companion |
| Block Worlds | Building, removal and resource inventory |
| Kingdom Origins | NPC interaction, inventory and quests |
| Velocity Rush | Steering, sequential checkpoints and laps |
| Factory Empire | Production economy and upgrades |
| Midnight Signal | Atmospheric exploration and signal puzzles |
| Infinite Runner | Automatic movement and regenerating collectibles |
| Life in Motion | NPC needs and community tasks |
| Algorithm Universe | Procedural mazes and pathfinding |

## 📸 Screenshot gallery

Real captures from the compiled Genesis 2.0 development build. The gallery contains 61 PNG references, grouped into expandable sections. Images become visible when the corresponding files are committed under `docs/screenshots/`. These captures document the available interface and starter games, not exhaustive proof of every operation.

<details>
<summary>Studio and controls (11 screenshots)</summary>

**Welcome**

![Welcome](docs/screenshots/01-welcome.png)

**Template Gallery**

![Template Gallery](docs/screenshots/02-template-gallery.png)

**Studio**

![Studio](docs/screenshots/03-studio.png)

**Block Controls**

![Block Controls](docs/screenshots/04-block-controls.png)

**Developer**

![Developer](docs/screenshots/05-developer.png)

**Creator**

![Creator](docs/screenshots/06-creator.png)

**Blockfold**

![Blockfold](docs/screenshots/07-blockfold.png)

**Quickbuild**

![Quickbuild](docs/screenshots/08-quickbuild.png)

**Light Theme**

![Light Theme](docs/screenshots/09-light-theme.png)

**Quality**

![Quality](docs/screenshots/10-quality.png)

**Debugger**

![Debugger](docs/screenshots/11-debugger.png)

</details>

<details>
<summary>Six workspace layouts (6 screenshots)</summary>

**Grid**

![Grid](docs/screenshots/layout-grid.png)

**Flow**

![Flow](docs/screenshots/layout-flow.png)

**Focus**

![Focus](docs/screenshots/layout-focus.png)

**Tree**

![Tree](docs/screenshots/layout-tree.png)

**Split**

![Split](docs/screenshots/layout-split.png)

**Overview**

![Overview](docs/screenshots/layout-overview.png)

</details>

<details>
<summary>Creation tools (10 screenshots)</summary>

**Tool Pixel**

![Tool Pixel](docs/screenshots/tool-pixel.png)

**Detail Pixel**

![Detail Pixel](docs/screenshots/detail-pixel.png)

**Tool Model**

![Tool Model](docs/screenshots/tool-model.png)

**Detail Model**

![Detail Model](docs/screenshots/detail-model.png)

**Tool Motion**

![Tool Motion](docs/screenshots/tool-motion.png)

**Detail Motion**

![Detail Motion](docs/screenshots/detail-motion.png)

**Tool World**

![Tool World](docs/screenshots/tool-world.png)

**Detail World**

![Detail World](docs/screenshots/detail-world.png)

**Tool Assets**

![Tool Assets](docs/screenshots/tool-assets.png)

**Detail Assets**

![Detail Assets](docs/screenshots/detail-assets.png)

</details>

<details>
<summary>Documentation and guided tutorials (5 screenshots)</summary>

**Encyclopedia**

![Encyclopedia](docs/screenshots/12-encyclopedia.png)

**Block Reference**

![Block Reference](docs/screenshots/13-block-reference.png)

**Try Block**

![Try Block](docs/screenshots/14-try-block.png)

**Courses**

![Courses](docs/screenshots/15-courses.png)

**Active Guide**

![Active Guide](docs/screenshots/16-active-guide.png)

</details>

<details>
<summary>All 17 block categories (17 screenshots)</summary>

**Events**

![Events](docs/screenshots/category-events.png)

**Movement**

![Movement](docs/screenshots/category-movement.png)

**Physics**

![Physics](docs/screenshots/category-physics.png)

**Graphics**

![Graphics](docs/screenshots/category-graphics.png)

**Animation**

![Animation](docs/screenshots/category-animation.png)

**Logic**

![Logic](docs/screenshots/category-logic.png)

**Mathematics**

![Mathematics](docs/screenshots/category-mathematics.png)

**Variables And Data**

![Variables And Data](docs/screenshots/category-variables-and-data.png)

**Algorithms**

![Algorithms](docs/screenshots/category-algorithms.png)

**Characters And Intelligence**

![Characters And Intelligence](docs/screenshots/category-characters-and-intelligence.png)

**Worlds And Terrain**

![Worlds And Terrain](docs/screenshots/category-worlds-and-terrain.png)

**Audio**

![Audio](docs/screenshots/category-audio.png)

**User Interfaces**

![User Interfaces](docs/screenshots/category-user-interfaces.png)

**Input And Controls**

![Input And Controls](docs/screenshots/category-input-and-controls.png)

**Game Systems**

![Game Systems](docs/screenshots/category-game-systems.png)

**Storage And Projects**

![Storage And Projects](docs/screenshots/category-storage-and-projects.png)

**Cameras And Lighting**

![Cameras And Lighting](docs/screenshots/category-cameras-and-lighting.png)

</details>

<details>
<summary>Ten playable templates (10 screenshots)</summary>

**Pixel Adventure**

![Pixel Adventure](docs/screenshots/template-01-pixel-adventure.png)

**Open Frontier**

![Open Frontier](docs/screenshots/template-02-open-frontier.png)

**Block Worlds**

![Block Worlds](docs/screenshots/template-03-block-worlds.png)

**Kingdom Origins**

![Kingdom Origins](docs/screenshots/template-04-kingdom-origins.png)

**Velocity Rush**

![Velocity Rush](docs/screenshots/template-05-velocity-rush.png)

**Factory Empire**

![Factory Empire](docs/screenshots/template-06-factory-empire.png)

**Midnight Signal**

![Midnight Signal](docs/screenshots/template-07-midnight-signal.png)

**Infinite Runner**

![Infinite Runner](docs/screenshots/template-08-infinite-runner.png)

**Life In Motion**

![Life In Motion](docs/screenshots/template-09-life-in-motion.png)

**Algorithm Universe**

![Algorithm Universe](docs/screenshots/template-10-algorithm-universe.png)

</details>

<details>
<summary>Saving and exporting (2 screenshots)</summary>

**Project Reopened**

![Project Reopened](docs/screenshots/17-project-reopened.png)

**Exported Game**

![Exported Game](docs/screenshots/18-exported-game.png)

</details>

## ⚙️ Native source and compilation

The development archive uses C/H modules under Core, Blocks, DimensionCore, Rendering, Physics, World, Audio and PixelForge. Web contains the browser bridge and interface; Tools generates registries, templates and the packed HTML.

With the full source archive extracted, install Python 3, Clang with wasm32 support and wasm-ld, then run:

```bash
bash build.sh
```

The output is the standalone HTML with embedded WebAssembly. No third-party game engine is used.

## 🧪 Development status

The supplied development archive records 295 native checks, 12 gameplay/semantic checks and 25 browser checks passing (332 total). These are not exhaustive feature certification. Direct file-origin navigation was not verified in that test environment.

Known limitations include incomplete GPU acceleration, advanced physically based rendering, arbitrary skeletal rigging, inverse kinematics, complex mesh physics, world streaming, and advanced workspace graph editing. The 420 documentation entries are not 420 full-length manual pages. The 300 registered definitions do not establish that every parameter combination or event has been exhaustively tested. No 80–90% or 100% acceptance claim is made.

## 📜 License and credits

MDE is source-available under the custom [MDE Local Use and Attribution License](LICENSE). Publicly hosted editors and online services are not permitted without separate written authorization. Copies and forks must retain the license and prominently credit the original project.

Original project: [@sussybocca](https://github.com/sussybocca) — [sussybocca/MDE](https://github.com/sussybocca/MDE).

Original implementation heavily AI-generated with ChatGPT. No claim of endorsement by OpenAI is made.

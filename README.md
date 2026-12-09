# Nano Banana 3 — Benchmarks & Adaptive 3D Relighting Demos

Interactive companion site for [@halshin](https://youtube.com/@halshin)'s Nano Banana 3 deep-dive.

**Live site:** https://hal-shin.github.io/nano-banana-3-showcase/

## Included Demos

1. **[Nano Banana 2.1 vs. 3 — 42-Experiment Slide Deck](https://hal-shin.github.io/nano-banana-3-showcase/compare/)**
   - 18 creative & workflow experiments (`#25`–`#42`): surgical image edits, multi-reference compositing, virtual room & house staging, editorial infographics, live playable 9-frame & 30-frame stop-motion animations, sketch-to-render, character turnaround sheet, 180° camera orbit, exploded 3D-print assembly, 1920s photo restoration, and Ukiyo-e style transfer.
   - 24 core visual benchmarks (`#01`–`#24`): portraits, Swiss typography, YouTube thumbnail, technical cutaway, architecture, macro food, 3D diorama, product design, anime, oil painting, cyberpunk signage, 4-panel comic, exact spatial counting, travel sketchbook, SaaS UI, surrealism, papercut, lithograph, 21:9 sci-fi, risograph, vinyl toy, Escher courtyard, action sports, and brand packaging.
   - Keyboard shortcuts: `←` / `→` navigate, `W` wipe slider, `P` prompt sheet, `G` all-42 overview, `Space` zoom/flip (or play/pause on stop-motion), `H` clean feed.

2. **[Adaptive 3D Relighting Studio — Hotel Room](https://hal-shin.github.io/nano-banana-3-showcase/adaptive-hotel/)**
   - Real-time 60fps WebGL2 3D relighting built from 5 pixel-aligned Nano Banana 3 passes generated from a single hotel room photo (`albedo`, `normal`, `depth`, `roughness`, `sunrise`).
   - Drag lights in X/Y, scroll mouse wheel for 3D Z-depth occlusion behind furniture, add up to 4 lights, toggle raymarched shadows, and press `1`–`8` to inspect the raw NB3 maps.

3. **[Adaptive 3D Relighting Studio — Dorm Room](https://hal-shin.github.io/nano-banana-3-showcase/adaptive-dorm/)**
   - Same WebGL2 3D relighting pipeline applied to a backlit Canon `.CR2` dorm room photo, including an NB3 blue-hour twilight + gooseneck desk-lamp pass and indoor depth masking.

This module covers a 3–6 second logo animation where **the animation physically becomes the logo** — an element moves and draws the mark rather than fading in. Key principles:

- **Movement**: Single continuous motion, curved trajectory, fast start/soft finish with slight overshoot
- **Timing**: 0–1s element appears, 1–3s travels, 3–4.5s closes into logo, 4.5–6s centers + tagline, final second **completely immobile**
- **Look**: Logo occupies ~1/3 width, brand colors only, no particle effects or 3D rotations
- **Sound**: Drawing sound, click on closure, warm low note under final logo
- **Deliverables**: MP4 with audio + transparent version (WebM/ProRes 4444 via `npx hyperframes render --format webm`)
- **QC**: Minimum 3 critique loops with frames every 0.25s

If no logo exists, **draw it first (SVG), validate, then animate** — must stay legible at 32px.
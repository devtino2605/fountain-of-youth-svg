# Fountain of Youth — Native `.fy-fountain` Pure Vector SVG Suite

Built for **`getfountainofyouth.net`** (`@DrSteve2005`, Stacker News Bounty `#1629961`).

- **Live Interactive Hero & State Testbench (Cloudflare Edge):** https://fountain-of-youth-art.hoaicoder0503.workers.dev
  *(Test **Idle Flow**, **Tap-to-Pour `.is-pour` + Falling `₿` Coins**, **3-Day Streak Lantern Mode**, **Empty Spring `.is-dry` 0.9s Water Fade**, and **220px Mobile / 320px Desktop** live in browser!)*

## Why This Drops Straight Into `getfountainofyouth.net` With Zero JSX/CSS Edits

1. **Exact Live Coordinate Space (`viewBox="270 70 740 890"` + Standalone `0 0 320 420` Exports):**
   Matches `function yt()` inside `getfountainofyouth.net`'s `.fy-well` button (`max-w-[240px] sm:max-w-[340px]`).
2. **All Live CSS Animation & State Hooks Preserved:**
   - `.fy-water`, `.fy-pool`, `.fy-wet` -> automatically fade smoothly (`transition: opacity 0.9s`) when the pot runs dry (`.fy-well.is-dry`).
   - `.fy-sheet` + `.fy-shine` + `.fy-flow` -> uses a seamless **96px vertical pattern period** matching `@keyframes aureus-flow { to { transform: translateY(96px) } }`, accelerating automatically from `1.7s` to `1.1s` on `.fy-well.is-pour` and pausing on `.is-dry`.
   - `.fy-ripple` -> concentric elliptical basin surface ripples driven by `@keyframes aureus-ripple` (`--d` staggered delays).
3. **Exact Falling-Sats & Streak-Lantern Spout Alignment:**
   Middle basin carved scroll spouts sit at `(x=496, y=448)` and `(x=784, y=448)` = **`30.6% / 69.5% × 42.5%`**, splashing into the lower sanctuary pool at `y=760` (**`77.5%`**) — aligning 1-to-1 with `.fy-coin` (`--x0`, `--y0`, `--x1`, `--y1`) and `.fy-lantern`.
4. **100% Pure Hand-Crafted Vector (`<29 KB`, Zero Raster, Zero Font Dependency):**
   All Bitcoin `₿` medallions and `21`-ray Lightning `⚡` finials are pure geometric `<path>` outlines. Full commercial & non-commercial perpetual rights included under the single bounty payment.

## Previews

### Interactive Testbench (Design A & Design B Side-by-Side)
![Testbench Preview](https://raw.githubusercontent.com/devtino2605/fountain-of-youth-svg/main/preview-testbench.png)

| Design A — Aureus Sovereign Sanctuary | Design B — Solstice Ice-Spring & Ember Chalice |
| :---: | :---: |
| ![Aureus Sanctuary](https://raw.githubusercontent.com/devtino2605/fountain-of-youth-svg/main/preview-aureus.png) | ![Solstice Chalice](https://raw.githubusercontent.com/devtino2605/fountain-of-youth-svg/main/preview-solstice.png) |

## Included SVG Files
- [`svgs/fountain-aureus-sanctuary.svg`](svgs/fountain-aureus-sanctuary.svg) — Native `viewBox="270 70 740 890"` drop-in replacement
- [`svgs/fountain-solstice-chalice.svg`](svgs/fountain-solstice-chalice.svg) — Native `viewBox="270 70 740 890"` drop-in replacement
- [`svgs/fountain-aureus-320x420.svg`](svgs/fountain-aureus-320x420.svg) — Normalized `viewBox="0 0 320 420"` standalone export
- [`svgs/fountain-solstice-320x420.svg`](svgs/fountain-solstice-320x420.svg) — Normalized `viewBox="0 0 320 420"` standalone export

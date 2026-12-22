# Mammadto · Fortune Teller (with Hener · 3D Liquid Slime Companion)

A mobile-first YES / NO / MAYBE Tarot Cards & Crystal Ball web app featuring **Hener**, a translucent, wingless 3D water-slime companion with personality modes, autonomous behavior, 58 transformations, and 30 water magic abilities.

## Gemini Helium Enhancement Changelog
- **Wingless Organic Liquid Design**: Removed all wing geometry and replaced `Hydro Wings` with flowing `Aqua Current`. Upgraded shaders with dual-layer caustics, Schlick Fresnel rim lighting, personality gradients, expressive blinking/tracking eyes, eyebrows, blush cheeks, and mouth animations.
- **4 Personality Modes**: Switch between **Good**, **Bad**, **Evil**, and **Adaptive** (evolves from affection, trust, curiosity, and mischief stats). Each mode changes dialogue, facial expressions, water tint, SFX pitch, and favorite foods.
- **Autonomous 14-State Mind**: Independent state machine (`idle`, `curious`, `playful`, `excited`, `sleepy`, `mischievous`, `affectionate`, `grumpy`, `surprised`, `exploring`, `playing`, `dancing`, `magical`, `resting`) with frequency controls, peekaboo, self-jokes, and spontaneous magic/morphs.
- **10 New Water Magic Abilities (30 Total)**: Added `Hydro Portal`, `Liquid Mirror`, `Aqua Ribbon Dance`, `Frost Bloom`, `Pearl Fountain`, `Rain Curtain`, `Waterfall`, `Bubble Lanterns`, `Tidal Orbit`, and `Starlit Dewfall`. All 30 abilities are individually toggleable.
- **15 New Transformations (58 Total)**: Added `Axolotl`, `Seahorse`, `Otter`, `Seal`, `Crab`, `Starfish`, `Sea Serpent`, `Water Lily`, `Lotus Bloom`, `Fountain`, `Rain Cloud`, `Water Lantern`, `Hourglass`, `Water Comet`, and `Water Dragon`.
- **Expanded Touch & Feeding**: Added swipe-launch physics, rapid-tap reactions, idle/return & visibility awareness, 10 magical water-themed foods, milestone celebrations, and full **English / Filipino / Ilocano** dialogue banks for every personality.
- **Header Control & Persistence**: Hener button sits cleanly in the header beside the sound logo (`#muteBtn`), with backward-compatible `localStorage` migration from v4 to v5.

## Files Included
- `index.html` — Complete standalone app (Mammadto + Hener).
- `logo.png` — 512×512 app icon.
- `manifest.json` — Installable PWA manifest.
- `README.md` — Documentation and GitHub Pages guide.

## Hosting on GitHub Pages
1. Upload `index.html`, `logo.png`, `manifest.json`, and `README.md` to the root of your public GitHub repository.
2. Go to **Settings → Pages → Build and deployment**.
3. Select **Deploy from a branch** → `main` → `/ (root)` and click **Save**.

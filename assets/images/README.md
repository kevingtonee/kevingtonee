# Banner & Profile Image Assets

This folder holds the visual assets used by the profile `README.md`.

## Current banner

- **`profile-banner.jpg`** — The main profile banner currently displayed at the top of the README.
- **`profile-banner.svg`** — Alternate dark-emerald, terminal-inspired SVG banner (includes a documented photo-placeholder zone). You can switch back to it by updating the banner `src` in `README.md`.

## Adding your personal photo

When you're ready to add your personal photo to the banner:

1. Add your photo to this folder as **`profile-photo.png`** (a square image works best; recommended minimum 512x512).
2. Open **`profile-banner.svg`** and uncomment the `<image ... href="profile-photo.png" ...>` block inside the `photo-zone` group (the instructions are in the SVG comments).
3. Adjust the `x`, `y`, `width`, and `height` values if needed to frame your photo.
4. Update the banner `src` in `README.md` to use `assets/images/profile-banner.svg` (or export a custom PNG/JPG banner).

### Alternative (full custom banner)

If you prefer a custom-designed banner image (PNG/JPG) that already includes your photo:

1. Export your final banner as **`profile-banner.jpg`** (recommended width: 1500px).
2. Keep the `src` in `README.md` pointing to `assets/images/profile-banner.jpg`.

> Tip: Keep the dark emerald palette (`#050816`, `#0D1117`, `#00E599`, `#00FF88`) so the banner matches the rest of the profile.

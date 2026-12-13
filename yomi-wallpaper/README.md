# Hiyori Sunrise Scan

A 2560 × 1440 Canvas 2D wallpaper using the original `assets/image-1.png` as its base. A soft 420-pixel transition zone moves uniformly from left to right over 4 seconds, blending the original image into a warm sunrise filter. A faint apricot and rose column rests over that blend without hard edge lines. Its tint fades completely out at either edge before the 5-second hold. It returns over 4 seconds, then disappears for a 5-second hold at the left edge. The 18-second cycle repeats. A diffuse amber glow gently expands on the sunrise side while a few soft pollen motes drift near the edges.

Two translucent 45-degree corner cuts at the upper-left and lower-right stay connected to their adjacent page edges and move with the original quadratic easing and travel distance. Open `index.html` in a Chromium browser or use this folder as a Wallpaper Engine web wallpaper. `preview-sunrise-scan.png` shows one still point in the sweep.

The page exposes `window.sunriseScan.renderAt(seconds)` for deterministic frame rendering, plus the sweep, hold, and round-trip durations.

# Smooth, image-led sakura motion study

A 2560 × 1440 Canvas 2D wallpaper using the local `assets/hyr_final.png` illustration as its base. The effects use restrained paper-toned grading, a local digital clock in the upper-left open space, 48 drifting sakura petals, soft motes, a double elliptical orbit with three softly lit four-point stars around the central subject, and a translucent pink slash in the lower-right. The slash eases vertically between the lower corner and the character's head height, with a glint moving along it. Its off-canvas geometry keeps it clipped flush to the right and bottom edges throughout the movement.

The orbit and particles are masked away from a hand-drawn safety silhouette around the person. Sakura petals also avoid an explicit face exclusion area. Their 15-second periodic motion repeats seamlessly. Twelve cycles make a three-minute presentation. Open `index.html` in a Chromium browser or add this folder to Wallpaper Engine.

The page exposes `window.argonGemini.renderAt(seconds)` for deterministic frame rendering, along with `loopSeconds`, `loopCount`, and `presentationSeconds`.

# Skydreams

Skydreams by KilledByAPixel — JS1024 2026 demo (canvas 2D).

> dreaming of jumps in the sky / use mouse to control

Mirrored to GitHub Pages with the author's permission.

- Original: https://js1024.fun/demos/2026/25/bar
- Demo: https://js1024.fun/demos/2026/25
- Live mirror: https://xerohour.github.io/skydreams/

Single self-contained HTML file (4,749 bytes), no external assets, no server calls.

## Mirror-only mobile additions

The game code is byte-identical to the origin. The mirror adds only:
- a viewport meta tag (the origin has none, so phones laid it out at 980px wide, scaled down);
- CSS to pin the canvas full-screen with no scrolling or pull-to-refresh;
- touch controls: drag anywhere on the canvas to steer, hold the on-screen JUMP button to bounce (a second thumb while steering). These dispatch the same mousemove / mousedown events the game already listens for;
- a resize handler so rotating the phone refits the canvas, and a fading "Drag to steer · Hold JUMP to bounce" hint.

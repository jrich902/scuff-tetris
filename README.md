# Scuff-Tetris — Web build

Pre-built Godot 4.8 Web (Wasm, no-threads) export. Just upload this folder.

## Host on GitHub Pages

1. Create a repo, e.g. `scuff-tetris`.
2. Copy everything in this `web/` folder to the repo root (keep `index.html` at the top level, alongside `index.wasm`, `index.pck`, etc.). `.nojekyll` is already included.
3. Push, then in the repo: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
4. Your game will be at `https://<your-username>.github.io/scuff-tetris/`.

No COOP/COEP headers needed — this build uses `thread_support=false`.

## Rebuild

```sh
./Godot_v4.8-stable_linux.x86_64 --headless --path tetris-demo --export-release Web
```

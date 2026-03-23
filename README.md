# Scope RIFE-Buffered

Real-time frame interpolation for [Daydream Scope](https://daydream.live) using RIFE HDv3.

Takes low-FPS diffusion output (6-10 fps) and interpolates to smooth high-FPS video (24-60+ fps) in real time. Postprocessor — add after your diffusion pipeline.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| Mode | auto/manual | auto | Auto targets FPS, Manual picks multiplier |
| Target FPS | 0-240 | 60 | Target output FPS (Auto mode) |
| Depth | x2-x16 | x8 | Frame rate multiplier (Manual mode) |

## Install

In Scope **Settings > Nodes**, paste:
```
git+https://github.com/555n/scope-rife-buffered.git
```

## Notes

- RIFE HDv3 model auto-downloads on first use (~40MB)
- ~1GB additional VRAM
- Best placed as last postprocessor in chain
- Works on CUDA and Apple Silicon MPS

MIT License

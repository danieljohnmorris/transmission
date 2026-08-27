# Transmission

A glass cube refracts the scene behind it in screen space: the frame is rendered, blurred into a pyramid, and read back through Snell refraction, chromatic dispersion and a Fresnel-weighted environment reflection. WebGPU with [vgpu](https://vgpu.sh/). Drag to orbit; controls top-right.

Source: adapted from the official `transmission` example (revision `8ca322aa`) in [vercel-labs/vgpu](https://github.com/vercel-labs/vgpu), MIT licensed. The React example wrapper was replaced with a vanilla entry point and an esbuild bundle. The example's WGSL module dialect (`import { fn } from "./env-common.wgsl"`) is inlined at build time by an esbuild plugin in `build.mjs`, because vgpu runtime shader strings cannot carry import statements.

Live: https://transmission.danieljohnmorris.com

## Build

```bash
npm install
npm run build   # bundles src/ into dist/ (index.js + index.html)
```

## Deploy

Multi-stage Dockerfile: node builds with esbuild, nginx serves `dist/`. Deployed on Dokploy as `transmission.danieljohnmorris.com`.

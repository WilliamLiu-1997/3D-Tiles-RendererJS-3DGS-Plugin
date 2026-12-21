<div align="center">

# 3d-tiles-rendererjs-3dgs-plugin

[![npm version](https://img.shields.io/npm/v/3d-tiles-rendererjs-3dgs-plugin)](https://www.npmjs.com/package/3d-tiles-rendererjs-3dgs-plugin)
[![CI](https://github.com/WilliamLiu-1997/3D-Tiles-RendererJS-3DGS-Plugin/actions/workflows/ci.yml/badge.svg)](https://github.com/WilliamLiu-1997/3D-Tiles-RendererJS-3DGS-Plugin/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**3D Tiles Gaussian Splatting · WebGPU · WebGL2 · GIS / ECEF**

<img src="https://raw.githubusercontent.com/WilliamLiu-1997/3D-Tiles-RendererJS-3DGS-Plugin/main/3D-Tiles-RendererJS-3DGS-Plugin.png" alt="3D-Tiles-RendererJS-3DGS-Plugin" width="960" />

</div>

Stream 3D Gaussian Splatting tiles into Three.js on WebGPU or WebGL2 with
[`3d-tiles-renderer`](https://github.com/NASA-AMMOS/3DTilesRendererJS) and
[`Gaussian Splat Lite`](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite) (GSL).

The plugin loads standard uncompressed and SPZ-compressed Gaussian splat
tiles in glTF/GLB format. It supports explicit and implicit 3D Tiles, tile
disposal and memory accounting, large GIS/ECEF coordinates, and
`TilesFadePlugin` transitions.

> [!IMPORTANT]
> **Upgrading to 0.3?** Check the [dependency versions](#requirements)
> and review the renderer and raycast default changes in the
> [0.2.x to 0.3.x migration guide](docs/migration-0.3.md).
> For applications still on 0.1.x, follow the
> [Spark-to-GSL migration guide](migration.md) first.

## Rendering backends

| Renderer | Backend | Default sorting |
| --- | --- | --- |
| `WebGPURenderer` | Native WebGPU | GPU sorting before drawing |
| `WebGPURenderer` with `forceWebGL`, or automatic fallback | WebGL2 | Asynchronous sorting |
| `WebGLRenderer` | WebGL2 | Asynchronous sorting |

The same `GaussianSplatPlugin` setup works with all three paths. On WebGL2,
GSL 1.x sorts in a worker using WebAssembly. GSL 2.0 sorts on the GPU.

## Requirements

| Plugin | Gaussian Splat Lite | Three.js |
| --- | --- | --- |
| `0.3.1` or `0.3.2` | `^1.6.0` | `>=0.187.0` |
| `0.3.2` | `^2.0.0` | `>=0.188.0` |

- `3d-tiles-renderer@^0.5.0`
- Node.js `>=22.12.0` to install and build
- A browser with WebAssembly, Web Workers, ES modules, and WebGPU or WebGL2
- Native WebGPU requires a compatible browser/GPU and a secure context
  (HTTPS or localhost)

## Installation

With GSL 1.x

```bash
npm install 3d-tiles-rendererjs-3dgs-plugin@^0.3.2 gaussian-splat-lite@^1.6.0 three@^0.187.0 3d-tiles-renderer@^0.5.0
```

With GSL 2.x

```bash
npm install 3d-tiles-rendererjs-3dgs-plugin@^0.3.2 gaussian-splat-lite@^2.0.0 three@^0.188.0 3d-tiles-renderer@^0.5.0
```

## Quick start

### WebGPU

```ts
import { Scene, PerspectiveCamera, Vector2 } from 'three';
import { WebGPURenderer } from 'three/webgpu';
import { TilesRenderer } from '3d-tiles-renderer';
import { TilesFadePlugin } from '3d-tiles-renderer/plugins';
import { GaussianSplatRenderer } from 'gaussian-splat-lite';
import { GaussianSplatPlugin } from '3d-tiles-rendererjs-3dgs-plugin';

const renderer = new WebGPURenderer({ antialias: false });
await renderer.init(); // Initialize before creating GaussianSplatRenderer.
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(window.innerWidth, window.innerHeight);
document.body.appendChild(renderer.domElement);

const scene = new Scene();
const camera = new PerspectiveCamera(
  60,
  window.innerWidth / window.innerHeight,
  0.1,
  10000,
);
camera.position.set(0, 0, 3); // Adjust the camera to your tileset's coordinates.

const tiles = new TilesRenderer('https://example.com/tileset.json');
tiles.setCamera(camera);
const size = new Vector2();
tiles.setResolution(camera, renderer.getSize(size));

// The application owns one scene-level Gaussian renderer.
const splatRenderer = new GaussianSplatRenderer({ renderer });
scene.add(splatRenderer);
tiles.registerPlugin(new TilesFadePlugin());
tiles.registerPlugin(new GaussianSplatPlugin());

scene.add(tiles.group);

renderer.setAnimationLoop(() => {
  tiles.update();
  renderer.render(scene, camera);
});

window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
  tiles.setResolution(camera, renderer.getSize(size));
});
```

`WebGPURenderer` automatically falls back to WebGL2 when WebGPU is unavailable.
The example uses `setResolution(camera, renderer.getSize(size))` so it also
type-checks with `3d-tiles-renderer@0.5.0`, whose `setResolutionFromRenderer`
declaration accepts only `WebGLRenderer`.

### WebGL2

To force the WebGL2 backend of `WebGPURenderer`, change its constructor:

```ts
const renderer = new WebGPURenderer({ antialias: false, forceWebGL: true });
await renderer.init();
```

For the classic WebGL renderer, replace the WebGPU import, constructor, and
initialization with:

```ts
import { WebGLRenderer } from 'three';

const renderer = new WebGLRenderer({ antialias: false });
```

Keep the remaining scene, tile, and `GaussianSplatRenderer` setup unchanged.

## WebXR / VR

The Gaussian splat renderer is WebXR-aware when `renderer.xr.isPresenting`.
WebXR applications must switch `TilesRenderer` between the normal camera and
Three.js' XR `ArrayCamera` as sessions start and end. See the
[WebXR / VR integration guide](docs/webxr.md) for the complete setup.

## Gaussian Splat Lite renderer

Your application owns the scene-level `GaussianSplatRenderer`. Add it to
the scene before rendering. Without it, tiles load but remain invisible.

```ts
const splatRenderer = new GaussianSplatRenderer({ renderer });
scene.add(splatRenderer);

tiles.registerPlugin(new GaussianSplatPlugin());
```

At shutdown, dispose of the splat renderer before the Three.js renderer.
Starting with GSL 2.0, `splatRenderer.dispose()` returns a promise.

```ts
await splatRenderer.dispose();
renderer.dispose();
```

Pass render settings such as `preBlurAmount`, `blurAmount`, and
`focalAdjustment` to `GaussianSplatRenderer`, not to this plugin. For the
complete list of options, defaults, runtime properties, and on-demand
rendering setup, see the `GaussianSplatRenderer` settings page for
[GSL 1.x](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite/blob/v1.11.1/docs/GaussianSplatRenderer.md)
or [GSL 2.x](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite/blob/v2.0.0/docs/GaussianSplatRenderer.md).

## Supported content

Standard uncompressed and SPZ-compressed Gaussian splat tiles are supported
in glTF/GLB format. Both work with the same plugin setup.

Uncompressed tiles currently require sRGB colors. Other compression formats
are not supported.

## API

```ts
new GaussianSplatPlugin({
  minRaycastOpacity: 0.15,
});
```

| Option | Default | Description |
| --- | --- | --- |
| `minRaycastOpacity` | GSL default (`0.1` since GSL 1.3) | Minimum per-splat opacity for Three.js raycasting. Higher values narrow the area that can be hit. |

Three.js raycasts against tiles return GSL hits. With GSL 2.x, read the splat
index from `hit.splat.index`; GSL 1.x uses `hit.index`.

Public exports:

```ts
import {
  GaussianSplatPlugin,
  type GaussianSplatPluginOptions,
} from '3d-tiles-rendererjs-3dgs-plugin';
```

## Example and development

The [`examples/`](examples/) WebGL2 demo includes explicit and implicit sample
tilesets, a globe, tileset switching, and LOD controls.

The sample data in [`data/`](data/) was converted from PLY-format 3D Gaussian
Splatting files with
[`3DGS-PLY-3DTiles-Converter`](https://github.com/WilliamLiu-1997/3DGS-PLY-3DTiles-Converter).

```bash
npm ci
npm start               # Run the demo with Vite
npm run check           # Type-check the package
npm run build           # Build the npm package
npm run build-examples  # Build the static demo
```

## License

Apache-2.0

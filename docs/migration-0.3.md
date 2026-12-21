# Migrating from 0.2.x to 0.3.x

The `GaussianSplatPlugin` constructor is unchanged. Existing SPZ-compressed
glTF/GLB tiles need no conversion. Plugin `0.3.1` also supports uncompressed
Gaussian glTF/GLB tiles.

## Update dependencies

Use Node.js `22.12.0` or newer. For plugin `0.3.2` with GSL 1.x, follow the
[installation instructions](../README.md#installation) to install Gaussian
Splat Lite (GSL) `^1.6.0` and Three.js `>=0.187.0`.

### Optional: GSL 2.x

Starting with `0.3.2`, the plugin also accepts GSL `^2.0.0`. GSL 2.x requires
Three.js `>=0.188.0` and changes code that handles raycast hits or renderer
disposal:

- Read the splat index from `hit.splat.index` instead of `hit.index`.
- Call `await splatRenderer.dispose()` before disposing the Three.js renderer.

See the
[GSL 2.0.0 release notes](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite/blob/v2.0.0/CHANGELOG.md)
for its other breaking changes.

## Choose a renderer

Existing `WebGLRenderer` applications can keep their renderer setup. To use
WebGPU, initialize `WebGPURenderer` before constructing the scene-level Splat
renderer:

```ts
import { WebGPURenderer } from 'three/webgpu';
import { GaussianSplatRenderer } from 'gaussian-splat-lite';

const renderer = new WebGPURenderer({ antialias: false });
await renderer.init();
const splatRenderer = new GaussianSplatRenderer({ renderer });
scene.add(splatRenderer);
```

`WebGPURenderer` supports native WebGPU, automatic WebGL2 fallback, and
`forceWebGL: true`. The application still owns the Splat renderer and must
dispose it before the Three.js renderer.
Native WebGPU requires a compatible browser/GPU and HTTPS or localhost.

For camera resolution, use the overload supported by both renderer types:

```ts
import { Vector2 } from 'three';

const size = new Vector2();
tiles.setCamera(camera);
tiles.setResolution(camera, renderer.getSize(size));
// Repeat after resizing the renderer.
```

This avoids the WebGL-only TypeScript parameter on
`setResolutionFromRenderer` in `3d-tiles-renderer@0.5.0`.

## Review appearance and picking

The plugin inherits the defaults of the installed GSL version.

| Setting | GSL 1.6 and newer | Upgrade guidance |
| --- | --- | --- |
| `preBlurAmount` / `blurAmount` | Defaults are `0.3` / `0` | Set `0` / `0.3` on `GaussianSplatRenderer` to restore the GSL 0.1 defaults, or retain your application's explicit values. |
| `minPixelRadius` | Measures screen pixels independently of `focalAdjustment` | Divide the previous value by `focalAdjustment` to retain the previous effective cutoff. The numeric default remains `1`. |
| `minRaycastOpacity` | Defaults to `0.1` | Plugin 0.2.x used `0.05` with GSL before 0.1.16 and `0.1` with GSL 0.1.16 or newer. Plugin 0.3.0 with GSL 1.0–1.2 used `0.15`. Pass your previous value to `GaussianSplatPlugin` to keep it. |

Native WebGPU sorts before drawing. Both WebGL2 paths sort asynchronously
by default. Small appearance differences between backends are possible, and
equal-depth splats have no guaranteed source order on native WebGPU.

GSL `1.1.5` removed the `vertexShader`, `fragmentShader`, and `extraUniforms`
options from `GaussianSplatRenderer` on all backends. With GSL 2.x, use
[shader modifiers](https://github.com/WilliamLiu-1997/Gaussian-Splat-Lite/blob/v2.0.0/docs/SplatModifiers.md)
to move, rotate, resize, or recolor splats.

## Tile integration

Explicit and implicit 3D Tiles, GIS/ECEF transforms, `TilesFadePlugin`, tile
disposal, and memory accounting remain supported.
`targetCoverageBoostScale` still defaults to `0.1`.

This plugin loads glTF/GLB tile content with `KHR_gaussian_splatting`, either
uncompressed with sRGB colors or compressed with
`KHR_gaussian_splatting_compression_spz_2`.
GSL's standalone PLY, SOG, RAD, and streaming scheduler APIs do not add new
3D Tiles payload formats to this plugin.

For applications still using plugin 0.1.x, first apply the
[Spark-to-GSL migration](../migration.md), then the dependency and renderer
changes above.

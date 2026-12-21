# Grass and draw pipes

Draw what meshes can't with a `DrawPipe`: a source of draws that shares the view's camera, depth buffer and passes, with no scene node for anything it draws. `GrassPipe` is a ready-made one; write your own for grids, GPU-driven effects and procedural geometry.

## Quick Start

A 40 metre field of swaying, shadowed grass with a cube standing in it.

```ts
import { CubeGeometry, DirectionalLight, Material3D, Mesh3D, PlaneGeometry, View3D } from '@pixi/3d';
import { GrassPipe, OrbitCamera } from '@pixi/3d/extras';
import { Application } from 'pixi.js';

const app = new Application();
await app.init({ resizeTo: window, backgroundColor: 0xbfdcf2, antialias: true });
document.body.appendChild(app.canvas);

// Blades draw with an ordinary material. A blade is a flat strip, so it needs both faces.
const grass = new GrassPipe({
  material: new Material3D({ baseColor: 0x6fa03c, roughness: 0.9, doubleSided: true }),
  size: 40, // side of the square field, in metres
  density: 40, // blades per square metre
  bladeHeight: 0.5,
  wind: { direction: [1, 0, 0.3], strength: 0.4 },
  castShadow: true, // each shadow cascade draws the field again
});

// A view takes its pipes only here; there is no way to add one later.
const view3d = new View3D({
  autoResize: true,
  pipes: [grass],
  environment: { skyColor: 0xcfe6ff, groundColor: 0x4c5a2c, intensity: 0.7 },
});
app.stage.addChild(view3d);

const sun = new DirectionalLight({ color: 0xfff2dc, intensity: 3, castShadow: true });
sun.rotation.set(-0.9, 0.6, 0);
view3d.root.addChild(sun);

// The pipe draws blades only, so put soil under them.
view3d.root.addChild(
  new Mesh3D({
    geometry: new PlaneGeometry({ width: 40, height: 40 }),
    material: new Material3D({ baseColor: 0x3f4f22, roughness: 1 }),
    rotation: { x: -Math.PI / 2, y: 0, z: 0 },
    castShadow: false,
    receiveShadow: true,
  }),
  new Mesh3D({
    geometry: new CubeGeometry({ width: 1.5, height: 1.5, depth: 1.5 }),
    material: new Material3D({ baseColor: 0xd9534f, roughness: 0.6 }),
    position: { x: 0, y: 0.75, z: 0 },
  }),
);

view3d.camera.position.set(0, 2.5, 9);
new OrbitCamera({ view: view3d, target: { x: 0, y: 0.6, z: 0 }, enableDamping: true });

app.ticker.add((ticker) => {
  grass.time += ticker.deltaMS / 1000; // the blades stand still until you advance it
});
```

## GrassPipe rules

- The field is flat, centred on the origin at y 0. It has no position: move the scene around it.
- `size`, `density`, `bladeHeight`, `bladeWidth` and `castShadow` are fixed at construction. `wind.direction`, `wind.strength`, `time`, `drawDistance` (default 60) and `thinDistance` (default 10, where the field starts to thin) can change every frame, and so can the material's values, such as `baseColor`.
- For leaf-shaped blades, give the material a `baseColorTexture` with transparency and `alphaMode: 'mask'`; the shadows take the same shape. `'blend'` throws.
- Each blade costs 16 bytes of GPU memory. Lower `drawDistance` and `density` before anything else on phones, and leave `castShadow` off there.
- The view never destroys its pipes: call `view3d.destroy()`, then `grass.destroy()`.

For a few hundred hand-placed plants, use `BatchedMesh3D` instead ([instancing](instancing.md)).

## A pipe of your own

A pipe brings a pixi.js `Geometry` and a shader, and draws with `renderer.encoder`. `compileViewShader` adds the view's `global` and `camera` bind groups, so the shader reads the camera without declaring it. This one draws a grid of lines that meshes hide correctly:

```ts
import { DrawModeBit, RenderPassBit, View3D } from '@pixi/3d';
import type { DrawPipe, PipeDrawOptions, RenderSession, ShaderBit, ShaderBitTemplate } from '@pixi/3d';
import { BindGroup, Geometry, State, UniformGroup } from 'pixi.js';
import type { Shader } from 'pixi.js';

const gridBit: ShaderBit = {
  name: 'grid',
  attributes: { aPosition: 'float32x3' },
  bindings: { grid: { uColor: 'vec3<f32>' } }, // a bind group of the pipe's own, named `grid`
};

const gridTemplate: ShaderBitTemplate = {
  bindGroups: [{ name: 'global', ubo: true }, 'camera', 'grid'],
  gpu: /* wgsl */ `
    {{header}}
    @vertex
    fn mainVertex(input: VertexInput) -> VertexOutput {
      var output: VertexOutput;
      output.position = camera.uViewProjectionMatrix * vec4<f32>(input.aPosition, 1.0);
      return output;
    }
    @fragment
    fn mainFragment(input: FragmentInput) -> @location(0) vec4<f32> {
      return vec4<f32>(grid.uColor, 1.0);
    }`,
  gl: {
    vertex: /* glsl */ `#version 300 es
      {{header}}
      void main() { gl_Position = uViewProjectionMatrix * vec4(aPosition, 1.0); }`,
    fragment: /* glsl */ `#version 300 es
      {{header}}
      out vec4 fragColor;
      void main() { fragColor = vec4(uColor, 1.0); }`,
  },
};

class GridPipe implements DrawPipe {
  public readonly modes = DrawModeBit.SHADED; // colour passes; add DrawModeBit.DEPTH for shadow maps
  private readonly _uniforms = new UniformGroup({
    uColor: { value: new Float32Array([0.55, 0.36, 0.96]), type: 'vec3<f32>' },
  });
  private readonly _bindGroup = new BindGroup({ grid: this._uniforms });
  private readonly _geometry: Geometry;
  private readonly _state = new State();
  private _shader: Shader | null = null;

  constructor(size: number, cells: number) {
    const positions = new Float32Array((cells + 1) * 12);
    const half = size / 2;

    for (let i = 0; i <= cells; i++) {
      const at = -half + (size * i) / cells;
      positions.set([at, 0, -half, at, 0, half, -half, 0, at, half, 0, at], i * 12);
    }
    this._geometry = new Geometry({
      attributes: { aPosition: { buffer: positions, format: 'float32x3' } },
      topology: 'line-list',
    });
    this._state.depthTest = true; // so meshes in front hide the lines
    this._state.blend = false;
  }

  public hasDraws(passBit: number): boolean {
    return passBit === RenderPassBit.OPAQUE;
  }

  public draw(options: PipeDrawOptions, session: RenderSession): void {
    if (options.passBit !== RenderPassBit.OPAQUE) return; // every colour pass calls draw

    this._shader ??= session.renderer.material3d.compileViewShader([gridBit], gridTemplate);
    this._shader.groups[0] = session.globalBindGroup;
    this._shader.groups[1] = options.cameraData.bindGroup; // this pass's camera
    this._shader.groups[2] = this._bindGroup;
    session.renderer.encoder.draw({ geometry: this._geometry, shader: this._shader, state: this._state });
  }
}

const view3d = new View3D({ autoResize: true, pipes: [new GridPipe(20, 20)] });
```

- `hasDraws` decides whether a pass runs, but `draw` is called in every pass of the pipe's `modes`, so check `options.passBit` in both.
- Bind `options.cameraData.bindGroup` in every `draw`. On WebGPU a camera matrix copied into your own uniforms holds the last camera written, so every pass draws from that one.
- Compile once and keep the shader: `compileViewShader` doesn't cache. The shader belongs to one renderer.
- After a GPU reset, pixi remakes its buffers, textures and shaders from their CPU data. Anything made straight from `renderer.gpu.device`, such as a compute pipeline or a bind group, is gone. Free it in the pipe's `unload`, which the view calls when pixi replaces a lost device, and make it again on its next use.
- The colour goes to the screen as written, with no lights, fog or tone mapping.

To light, shadow and fog your own vertices like the scene's meshes, compile a material's shader around them with `renderer.material3d.compilePassShader`. That, shadow casting, compute passes, render bundles and scene nodes handled by a pipe (`renderPipeId`) are in the Draw pipes guide; find it in `https://3d.pixijs.download/release/docs/llms.txt`.

To change how a mesh looks or moves, you don't need a pipe: add a shader bit to its material ([custom-shaders](custom-shaders.md)).

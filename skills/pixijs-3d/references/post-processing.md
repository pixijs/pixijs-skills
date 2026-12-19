# Post-processing

Full-screen effects on a `View3D`: bloom, ambient occlusion, depth of field (and tilt-shift), motion blur, tint, FXAA. Effects come from `@pixi/3d/extras` and go in the view's `passes` array, never in pixi `filters`.

## Quick Start

```ts
import { DirectionalLight, Material3D, Mesh3D, PlaneGeometry, SphereGeometry, View3D } from '@pixi/3d';
import { BloomEffect, OrbitCamera, SsaoEffect } from '@pixi/3d/extras';
import { Application } from 'pixi.js';

const app = new Application();
// antialias carries through post effects: the scene keeps the canvas's MSAA.
await app.init({ resizeTo: window, backgroundColor: 0x0b0d12, antialias: true });
document.body.appendChild(app.canvas);

// Both read the scene as linear light, before the view's tone curve, in array order.
const ssao = new SsaoEffect({ radius: 0.5, intensity: 1.2 });
const bloom = new BloomEffect({ intensity: 1.5, radius: 0.7 });

const view3d = new View3D({
  autoResize: true,
  environment: { skyColor: 0x223344, groundColor: 0x0a0a0a },
  passes: [ssao, bloom],
});
app.stage.addChild(view3d);

view3d.camera.fov = 40;
view3d.camera.position.set(0, 4, 11);
new OrbitCamera({ view: view3d, target: { x: 0, y: 0.6, z: 0 }, enableDamping: true });

// Lit surfaces stay below 1, under bloom's default threshold, so only emissive light glows.
const key = new DirectionalLight({ color: 0xffffff, intensity: 0.8 });
key.position.set(4, 8, 6);
key.lookAt({ x: 0, y: 0, z: 0 });
view3d.root.addChild(key);

const sphere = new SphereGeometry({ radius: 0.5, widthSegments: 32, heightSegments: 24 });
const colors = [0xff4d3d, 0xffa62b, 0x7cff5e, 0x38e6ff, 0x5c7cff, 0xe25cff];
const orbs: Mesh3D[] = [];

for (let i = 0; i < colors.length; i++) {
  const angle = (i / colors.length) * Math.PI * 2;
  // Emissive strength past 1 is light brighter than white: that is what blooms.
  const orb = new Mesh3D({
    geometry: sphere,
    material: new Material3D({ baseColor: 0x101010, emissive: { color: colors[i], strength: 3 } }),
  });
  orb.position.set(Math.cos(angle) * 3.5, 0.6, Math.sin(angle) * 3.5);
  view3d.root.addChild(orb);
  orbs.push(orb);
}

const plain = new Mesh3D({ geometry: sphere, material: new Material3D({ baseColor: 0x9aa4b0, roughness: 0.6 }) });
plain.position.set(0, 0.5, 0);
view3d.root.addChild(plain);

// PlaneGeometry lies in XY facing +Z: rotate it to make a floor.
const floor = new Mesh3D({
  geometry: new PlaneGeometry({ width: 24, height: 24 }),
  material: new Material3D({ baseColor: 0x2a303a, roughness: 0.85 }),
});
floor.rotation.set(-Math.PI / 2, 0, 0);
view3d.root.addChild(floor);

// Settings toggles: flipping `enabled` rebuilds the render graph once.
window.addEventListener('keydown', (e) => {
  if (e.key === '1') ssao.enabled = !ssao.enabled;
  if (e.key === '2') bloom.enabled = !bloom.enabled;
});

let time = 0;
app.ticker.add((ticker) => {
  time += ticker.deltaMS / 1000;
  // Effect properties are uniform writes: safe to animate every frame.
  bloom.intensity = 1.5 + Math.sin(time * 2) * 0.5;
  for (let i = 0; i < orbs.length; i++) {
    orbs[i].position.y = 0.6 + Math.sin(time * 1.3 + i * 1.1) * 0.35;
  }
});
```

## Linear light and the tone curve

A view's default `toneMapping` is `'none'`: the sRGB encode alone, so colours show as authored and anything brighter than 1 clips to white. Bloom, SSAO, depth of field, motion blur and custom effects run at the `'beforeToneMapping'` stage: the scene draws as linear light into a float texture, the effects see brightness above 1, and an output pass applies the curve once at the end. `TintEffect` and `FxaaEffect` run at `'afterToneMapping'`, on the picture as it shows.

Set `toneMapping: 'aces'` (or `'reinhard'`, `'uncharted2'`) when strong emissive or lights push colour past 1 and glow cores clip to flat white. A filmic curve rolls bright light off, and it also shifts and darkens ordinary colours.

## Making things bloom

`BloomEffect`'s `threshold` defaults to `1`, white in linear light, with a soft knee from half the threshold to one and a half times it. Give glowing objects an `emissive` group with `strength` past 1 on a near-black `baseColor`, and keep ordinary lighting under 1. Lower `threshold` (around `0.5`) for a hazy look where bright lit surfaces glow too.

```ts
const glow = new Material3D({ baseColor: 0x101010, emissive: { color: 0x38e6ff, strength: 4 } });
// Runtime control exists only if the material was built with an `emissive` group.
if (glow.emissive) glow.emissive.strength = 6;
```

`material.emissive` is `undefined` on a material created without `emissive`; build a new material to add glow. `threshold`, `intensity` and `radius` can change every frame. `levels` and `resolution` are fixed at construction: build a new effect, assign a new `passes` array, and call `destroy()` on the old one (same for `SsaoEffect`'s `resolution` and `sceneNormals`).

## Toggling and replacing effects

Three levers, from cheapest to most expensive:

```ts
bloom.threshold = 0.4; // uniform write, every frame is fine
ssao.enabled = false; // rebuilds the graph once: a settings toggle
view3d.passes = [bloom]; // new array: rebuilds the graph
view3d.passes = []; // no enabled post effect: renders straight to screen
```

`view3d.passes` is a `readonly Pass3D[]` copied on assignment; mutating it in place does nothing, so assign a new array. Replacing the list never destroys the effects, and one instance can serve several views. Animate an effect's own properties, and keep `enabled` for toggles.

## Ordering

Effects run stage by stage: every `'beforeToneMapping'` effect in array order, then the tone curve, then every `'afterToneMapping'` effect in array order. Array order matters only within one stage. Put `SsaoEffect` before `BloomEffect` so occlusion darkens the light before it glows, and `FxaaEffect` last among the after-curve effects. Non-post passes in the same array (`OutlinePass`, `MeshPass`, `PortalPass`) run at their own stage, so their position does not matter. Move one instance with `stage`: `new TintEffect({ tint: 0xffaa66, stage: 'beforeToneMapping' })` tints the light rather than the picture.

## Anti-aliasing

With `antialias: true` on `app.init`, the scene stays multisampled through post effects, so most apps need no `FxaaEffect`. Add `new FxaaEffect()` last in `passes` when the canvas has `antialias: false`, or alongside `new SsaoEffect({ sceneNormals: true })` on WebGL, where the normals attachment turns the scene's MSAA off.

## Depth of field and tilt-shift

`DepthOfFieldEffect` is a camera lens's depth of field: one depth in front of the camera is sharp, and everything nearer or farther blurs. Everything within `focusRange` of `focusDistance` stays sharp; past it the blur grows over `focusFalloff` to `maxBlur` physical pixels. Sharp edges stay sharp against a blurred background, a blurred foreground spreads over what's behind it, and over a view with no background the blurred edges fade to transparent. There is no separate tilt-shift effect: the miniature look is this effect with a narrow `focusRange`, a long `focusFalloff` and a high, angled camera. It needs the camera's default `mode: 'perspective'`; under `'orthographic'`, common for isometric views, it reads wrong depths and blurs the wrong parts of the frame, with no error.

```ts
import { Vector3 } from '@pixi/3d';
import { DepthOfFieldEffect } from '@pixi/3d/extras';

const depthOfField = new DepthOfFieldEffect({
  focusRange: 0.5,
  focusFalloff: 3,
  maxBlur: 16 * app.renderer.resolution,
});
view3d.passes = [depthOfField];

const world = new Vector3();
const local = new Vector3();
app.ticker.add(() => {
  // focusDistance is a depth along the view, -z in camera space, not a straight-line distance.
  hero.getGlobalPosition(world);
  view3d.camera.toLocal(world, undefined, local);
  depthOfField.focusDistance = -local.z;
});
// D toggles the zone view: white line = focus depth, green = sharp zone, orange/blue = blur in front/behind.
window.addEventListener('keydown', (e) => {
  if (e.key === 'd') depthOfField.debug = !depthOfField.debug;
});
```

For tilt-shift from an `OrbitCamera`, focus on its target: `orbit.on('change', () => (depthOfField.focusDistance = orbit.distance))`, with something like `{ focusRange: 1.5, focusFalloff: 5.5 }`.

`quality` is fixed at construction: `'high'` takes 48 taps a pixel in one pass at the scene's resolution, `'low'` 16 taps at half the scene's resolution and a merge back up to the scene's, and the default `'auto'` picks `'low'` when pixi's `isMobile.any` is true. `'low'` costs much less and looks grainy only at large `maxBlur`. A larger `maxBlur` can cost more.

## Other effects

```ts
import { MotionBlurEffect, SsaoEffect, TintEffect } from '@pixi/3d/extras';

new MotionBlurEffect({ intensity: 0.5 }); // camera motion only; call camera.resetHistory() on a cut
new SsaoEffect({ radius: 0.5, fadeDistance: [40, 80] }); // fades out with depth, skips far pixels
new TintEffect({ tint: 0xffd9b3 }); // multiplies the finished picture
```

## Lower scene resolution

`View3D.resolution` draws the scene at fewer texels and stretches it back at the end, for dynamic resolution on slow devices. It defaults to `'inherit'`, the canvas's resolution.

```ts
view3d.resolution = app.renderer.resolution * 0.67;
```

## Custom effects

Extend `PostEffect` and set `fragment`, an `EffectFragment` with a GLSL (`gl`) and a WGSL (`gpu`) body that each define `effect(uv)` and read `sampleColor(uv)`. Pass `stage: 'afterToneMapping'` to `super` for an effect that judges the picture as shown, such as a colour grade or edge detection.

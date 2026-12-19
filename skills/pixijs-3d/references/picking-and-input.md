# Picking and Input

Click, hover and drag 3D meshes with pixi's federated events, cast rays yourself, convert between screen and world, read the keyboard, and edit nodes with `TransformGizmo` handles (last section).

## Quick Start

```ts
import { CubeGeometry, DirectionalLight, Material3D, Mesh3D, Plane, PlaneGeometry } from '@pixi/3d';
import { SphereGeometry, TorusGeometry, Vector3, View3D } from '@pixi/3d';
import type { Pointer3DEvent } from '@pixi/3d';
import { Application } from 'pixi.js';

const app = new Application();
await app.init({ resizeTo: window, backgroundColor: 0x10131a, antialias: true });
document.body.appendChild(app.canvas);

const view3d = new View3D({ autoResize: true, environment: { skyColor: 0x334466, groundColor: 0x1a1a14 } });
app.stage.addChild(view3d);
view3d.camera.position.set(0, 6, 10);
view3d.camera.lookAt({ x: 0, y: 0, z: 0 });

const sun = new DirectionalLight({ intensity: 2.2, castShadow: true });
sun.position.set(5, 10, 4);
sun.lookAt({ x: 0, y: 0, z: 0 });
view3d.root.addChild(sun);

// PlaneGeometry lies in XY facing +Z: rotate it flat to make a floor.
const ground = new Mesh3D({
  geometry: new PlaneGeometry({ width: 20, height: 20 }),
  material: new Material3D({ baseColor: 0x262b38, roughness: 1 }),
  receiveShadow: true,
  parent: view3d.root,
});
ground.rotation.set(-Math.PI / 2, 0, 0);

// Clickable shapes. 3D nodes default to eventMode 'passive': set 'static' or nothing picks.
const colors = [0xd96c4f, 0x4f9ed9, 0x6fbf5c];
const shapes = colors.map((color, i) => {
  const material = new Material3D({ baseColor: color, roughness: 0.5 }); // one per mesh, so highlights stay separate
  const geometry =
    i === 1 ? new SphereGeometry({ radius: 0.7 }) : new CubeGeometry({ width: 1.2, height: 1.2, depth: 1.2 });
  const mesh = new Mesh3D({ geometry, material, castShadow: true, eventMode: 'static', cursor: 'pointer' });
  mesh.position.set((i - 1) * 3, 0.7, 0);
  mesh.on('pointerover', () => (material.baseColor = 0xffffff));
  mesh.on('pointerout', () => (material.baseColor = color));
  mesh.on('pointertap', (e: Pointer3DEvent) => {
    if (e.button !== 0) return; // pointertap fires for every button, right click included
    selected = mesh;
    if (e.hit3D) console.log('hit', i, e.hit3D.point.x, e.hit3D.point.y, e.hit3D.point.z);
  });
  view3d.root.addChild(mesh);
  return mesh;
});
let selected: Mesh3D = shapes[0];

// A ring that follows the pointer across the y = 0 floor.
const floorPlane = new Plane(new Vector3(0, 1, 0), 0);
const pointerOnFloor = new Vector3();
const ring = new Mesh3D({ geometry: new TorusGeometry({ radius: 0.5, tube: 0.05 }), material: new Material3D() });
view3d.root.addChild(ring);

view3d.on('pointermove', (e) => {
  const hit = view3d.screenToWorld(e.global, floorPlane, pointerOnFloor);
  ring.visible = hit !== null;
  if (hit) ring.position.set(hit.x, 0.02, hit.z);
});

// Keyboard is plain DOM: keep a set of held keys and read it in the ticker.
const held = new Set<string>();
window.addEventListener('keydown', (e) => held.add(e.code));
window.addEventListener('keyup', (e) => held.delete(e.code));

app.ticker.add((ticker) => {
  const step = 4 * (ticker.deltaMS / 1000);
  if (held.has('ArrowLeft') || held.has('KeyA')) selected.position.x -= step;
  if (held.has('ArrowRight') || held.has('KeyD')) selected.position.x += step;
  if (held.has('ArrowUp') || held.has('KeyW')) selected.position.z -= step;
  if (held.has('ArrowDown') || held.has('KeyS')) selected.position.z += step;
});
```

Pointer events on 3D nodes are pixi's own: `on('pointertap')`, `wheel`, `contextmenu`, `onpointerenter = fn`, `cursor`, `stopPropagation()`, capture listeners. A View3D adds `hit3D` (what the ray struck), `target3D` (the picked 3D node) and `currentTarget3D` (the node whose listener is running, an ancestor of `target3D` while the event bubbles) to the event. `eventMode`, `cursor` and `hitVolume` are also `Mesh3D` constructor options. There is no keyboard system: use `window` listeners.

### Nothing picks until you set eventMode

Every 3D node defaults to `'passive'`, and the renderer's `eventMode` option does not change that. Set `'static'` (or `interactive = true`) on the nodes that need events. With nothing interactive, `view3d.raycast` always returns `null`.

A `'passive'` child under a `'static'` parent is still ray-tested, and the hit goes to the parent. So one line makes a whole loaded model clickable:

```ts
const robot = new Model3D(source);
robot.eventMode = 'static'; // its meshes need no setup; e.target3D is robot
robot.on('pointertap', (e) => console.log('robot hit at', e.hit3D?.point));
outline.eventMode = 'none'; // decoration under an interactive mesh: skipped with its children, blocks nothing
```

Use `'dynamic'` for a node that moves under a still pointer, so `pointerover` / `pointerout` fire as it passes. It re-picks the scene while the pointer rests, so keep it to the nodes that move.

### Hit shape: bounding box by default

A Mesh3D is picked against its geometry's axis-aligned bounding box, so a sphere's corners count as hits, `hit3D.normal` and `uv` are zero and `triangleIndex` is -1. Set `hitVolume` for anything better:

```ts
mesh.hitVolume = 'geometry'; // per triangle: exact silhouette, real normal, uv and triangleIndex
mesh.hitVolume = new Sphere(new Vector3(0, 0, 0), 1.5); // one cheap test, in local space
mesh.hitVolume = lowPolyGeometry; // any Geometry3D as a per-triangle stand-in for a detailed mesh
group.interactiveChildren = false; // on a static group with a hitVolume: one test for the subtree
```

Per-triangle picking on a geometry of 64 triangles or more builds `geometry.bvh`, a bounding volume hierarchy, the first time a ray reaches its bounding box. Smaller and `dynamic: true` geometry tests every triangle on every pick, so give a large deforming mesh a `Box`, `Sphere` or low-poly stand-in. A build takes about 20 to 40 ms per 100,000 triangles on a laptop: call `geometry.buildBvh()` while loading to keep it off the first click, and again after a large reshape, which leaves a refitted tree correct but slower. After an in-place edit, the `geometry.unload()` that redraws the mesh also makes the next pick refit the tree, in about a tenth of a build; until then, picks test the old boxes. New position or index arrays rebuild the tree on the next read.

A class with `boundingRadiusSq` and `raycast(localRay, out)` (`IHitVolume3D`) plugs in a shape of your own, such as a physics collider. A volume set on an ancestor clips its descendants' hits.

### Raycast without an event, and clicks on empty space

`view3d.raycast(point)` returns the closest `RaycastHit3D` or `null`; hidden nodes (`visible = false`) are skipped and don't block hits behind them: `target` (the node the event would go to), `node` (the node struck, such as one mesh of a model whose root is interactive), `point` (world space), `localPoint` (the struck node's space), `normal`, `uv`, `distance` (from the camera) and `triangleIndex`. An event's `hit3D` has the same shape and belongs to the event object, which pixi reuses, so copy what you keep: `lastHit.copyFrom(e.hit3D.point)`.

Its argument is a point in `event.global` space, and pixi keeps the live pointer at `app.renderer.events.pointer.global`. Pass an `out` from `createRaycastHit3D()` to pick every frame without garbage. It uses transforms from the last render:

```ts
const pointer = app.renderer.events.pointer.global;
const hover = createRaycastHit3D();
app.ticker.add(() => {
  if (view3d.raycast(pointer, hover)) ring.position.copyFrom(hover.point);
});
// Listeners on the View run after the 3D dispatch; target3D is null over empty space
view3d.on('pointerdown', (e) => {
  if (!e.target3D) deselect();
});
```

Use `view3d.on(...)`, not `view3d.onpointerdown`: the View's `on*` handlers run before the 3D dispatch and see `null` 3D fields.

### A ray from anywhere, every hit: ground height, click-through

`view3d.raycast` casts only from the camera and finds only interactive nodes and the meshes under them. `view3d.raycastAll(ray, hits, options?)` takes any world ray with a unit direction and tests the triangles of every visible mesh, whatever its `eventMode`. It writes every triangle it crosses into `hits`, nearest first, and returns how many. A closed mesh is hit going in and again coming out. `hits` grows and is never shortened, so pass the same array each time and read only the first `count`. Each hit's `node` is the mesh struck. The options narrow it: `layers` (matched against each mesh's `layers` bit mask, default 1; the option defaults to every bit), `filter(node)` and `maxDistance` (world units):

```ts
const TERRAIN = 1 << 1;
terrain.layers = TERRAIN;
const down = new Ray(new Vector3(), new Vector3(0, -1, 0)); // world space, unit direction
const hits: RaycastHit3D[] = [];
const groundOnly = { layers: TERRAIN, maxDistance: 10 }; // made once, like hits, so the tick allocates nothing

app.ticker.add(() => {
  down.origin.set(player.position.x, player.position.y + 2, player.position.z);
  if (view3d.raycastAll(down, hits, groundOnly) > 0) player.position.y = hits[0].point.y;
});

// Clicking the same spot again selects the next mesh back along the ray.
const pickRay = new Ray();
const order: Container3D[] = []; // each mesh once, by its nearest hit: a closed mesh is hit going in and coming out
let selected: Container3D | null = null;
view3d.on('pointertap', (e) => {
  const count = view3d.raycastAll(view3d.screenToRay(e.global, pickRay), hits);
  order.length = 0;
  for (let i = 0; i < count; i++) if (!order.includes(hits[i].node)) order.push(hits[i].node);
  const at = selected ? order.indexOf(selected) : -1;
  selected = order.length > 0 ? order[(at + 1) % order.length] : null;
});
```

`raycastAll` ignores `hitVolume`, tests triangles as stored, before skinning and morph targets, and never hits billboarded meshes (a `Sprite3D` by default), `ParticleContainer3D` particles or `BatchedMesh3D` slots. Like `hitVolume: 'geometry'`, it never hits a geometry with quantized or `interleave: true` positions. For one mesh in its own space, cast at its `geometry.bvh`:

```ts
const localToWorld = terrain.getGlobalTransform(); // redo both matrices if the terrain moves
const worldToLocal = new Matrix4().getInverse(localToWorld);
const down = new Ray(new Vector3(), new Vector3(0, -1, 0)); // world space, unit direction
const localRay = new Ray();
const ground = new Vector3();

function groundHeight(x: number, z: number): number | null {
  down.origin.set(x, 1000, z); // above the highest ground
  down.applyMatrix4(worldToLocal, localRay);
  const t = terrain.geometry.bvh?.raycast(localRay) ?? -1; // closest hit, front or back face; -1 on a miss
  return t < 0 ? null : localRay.at(t, ground).applyAffineMatrix4(localToWorld).y; // back to world space
}

app.ticker.add(() => {
  player.position.y = groundHeight(player.position.x, player.position.z) ?? player.position.y;
});
```

`bvh` has four queries, all in the mesh's local space and units:

- `raycast(localRay, maxDistance?)` returns the distance to the closest hit, front or back face, or `-1`.
- `closestPointToPoint(point, out, maxDistance?)` writes the nearest point on the triangles to `out` and returns its distance, or `-1` when none is within `maxDistance`.
- `intersectsSphere(sphere)` returns whether any triangle lies within the sphere. A sphere wholly inside a closed mesh touches none.
- `traverse(intersectsBox, visitTriangle)` walks the boxes `intersectsBox` accepts and passes `visitTriangle` each triangle number in them; return `true` from `visitTriangle` to stop. It covers what the other three don't, such as the triangles in a region.

A `raycast` or `closestPointToPoint` hit sets `bvh.triangle`, the triangle number, and `bvh.u`, `bvh.v`, the weights of its second and third vertices (the first gets `1 - u - v`). `bvh` is `null` unless the geometry is a triangle list with `Float32Array` positions, so quantized and `interleave: true` geometry has none. It ignores `eventMode`, `visible`, skinning and morph targets.

To keep a ball out of a wall, push it away from the closest point on the wall's triangles:

```ts
const wallToWorld = wall.getGlobalTransform();
const worldToWall = new Matrix4().getInverse(wallToWorld);
const body = new Sphere(new Vector3(), 0.4); // the ball, in world space
const local = new Sphere();
const nearest = new Vector3();

function keepOutOfWall(ball: Mesh3D): void {
  body.center.copyFrom(ball.position); // the ball sits in view3d.root, so this is world space
  body.applyMatrix4(worldToWall, local); // into the wall's space, radius scaled to match
  const d = wall.geometry.bvh?.closestPointToPoint(local.center, nearest, local.radius) ?? -1;
  if (d <= 0) return;
  local.center.subtract(nearest).setLength(local.radius).add(nearest); // out along the shortest way
  ball.position.copyFrom(local.center.applyAffineMatrix4(wallToWorld));
}
```

For line of sight, move both ends into the wall's space and cast between them, limited to the gap there. That limit is in the wall's units, so scale needs no extra step:

```ts
const aim = new Vector3();
const sight = new Ray();

function wallBlocks(from: Vector3, to: Vector3): boolean {
  from.applyAffineMatrix4(worldToWall, sight.origin); // worldToWall from the snippet above
  to.applyAffineMatrix4(worldToWall, aim);
  aim.subtract(sight.origin, sight.direction).normalize();
  return (wall.geometry.bvh?.raycast(sight, sight.origin.distanceTo(aim)) ?? -1) >= 0;
}
```

Filter what `traverse` hands over with your own test, such as a vertex inside the region. That test misses a triangle that spans the region with no vertex in it:

```ts
const footprint = new Box(new Vector3(-2, -1, -2), new Vector3(2, 1, 2)); // in the terrain's local space
const candidates: number[] = [];
terrain.geometry.bvh?.traverse(
  (box) => box.intersectsBox(footprint), // one reused box: read it here, copy it to keep it
  (triangle) => {
    candidates.push(triangle); // vertices at indices[3 * triangle] to indices[3 * triangle + 2]
  },
);
```

### Screen to world

`screenToWorld(global, plane, out?)` intersects the pointer ray with a `Plane` and returns `null` when it misses. `screenToWorld(global, distance)` returns the point that many units from the camera, and `screenToRay(global)` returns the `Ray` itself. Build a level plane at any height from a point on it:

```ts
const tablePlane = new Plane().setFromNormalAndCoplanarPoint({ x: 0, y: 1, z: 0 }, { x: 0, y: 0.8, z: 0 });
const spot = view3d.screenToWorld(e.global, tablePlane) ?? view3d.screenToWorld(e.global, 10);
```

These and `raycast` work in the view's logical pixels, so `view3d.resolution` and the app's `resolution` never change them. For the reverse, `worldToScreen` to pin 2D labels on 3D objects, see `2d-and-3d-together.md`.

### Dragging a mesh

On press, lay a plane through the grabbed point and follow the pointer across it. Stop the press so the `OrbitCamera` on the view stays still, listen for `globalpointermove` (it arrives wherever the pointer goes), and end on both `pointerup` and `pointerupoutside`:

```ts
const dragPlane = new Plane();
const grabOffset = new Vector3();
const dragPoint = new Vector3();

function startDrag(mesh: Mesh3D, e: Pointer3DEvent): void {
  e.stopPropagation(); // the orbit camera never hears this press
  if (!e.hit3D || e.button !== 0) return;
  dragPlane.setFromNormalAndCoplanarPoint({ x: 0, y: 1, z: 0 }, e.hit3D.point); // level, at the grabbed height
  grabOffset.copyFrom(e.hit3D.point).subtract(mesh.position);
  const move = (ev: Pointer3DEvent): void => {
    // null above the horizon. The mesh's parent is view3d.root, so world and local positions match.
    if (view3d.screenToWorld(ev.global, dragPlane, dragPoint)) mesh.position.copyFrom(dragPoint.subtract(grabOffset));
  };
  const end = (): void => {
    mesh.off('globalpointermove', move);
    mesh.off('pointerup', end);
    mesh.off('pointerupoutside', end);
  };
  mesh.on('globalpointermove', move);
  mesh.on('pointerup', end);
  mesh.on('pointerupoutside', end);
}
for (const mesh of shapes) mesh.on('pointerdown', (e) => startDrag(mesh, e));
```

Without a drag handler, an orbit drag that starts and ends on one mesh still fires `pointertap`. To tell a tap from an orbit, store `e.global` on `pointerdown` and act on `pointerup` only when the pointer moved under about 6 px.

### Move, rotate and scale handles

For editor handles, `TransformGizmo` from `@pixi/3d/extras` does the drag for you. It draws arrows, squares and rings over the scene, the same size on screen unless `fixedSize` is off. It claims a press on a handle, so the `OrbitCamera` and the scene never see it:

```ts
import { Quaternion, Vector3 } from '@pixi/3d';
import { TransformGizmo } from '@pixi/3d/extras';
import { Point } from 'pixi.js';

const gizmo = new TransformGizmo({ view: view3d, target: crate, translationSnap: 0.5 });

gizmo.mode = 'rotate'; // 'translate' | 'rotate' | 'scale'
gizmo.space = 'local'; // handles follow the target's own axes
gizmo.colors = { active: 0xffffff }; // three.js's setColors: x, y, z and active, drawn unlit
gizmo.fixedSize = false; // `size` in world units, so it grows and shrinks with the scene (Babylon's updateScale off)
gizmo.size = 1.5;

// Save the whole pose: a turn writes `quaternion`, not `rotation`
gizmo.on('start', () => {
  const node = gizmo.target!;
  undo.push({
    node,
    position: new Vector3().copyFrom(node.position),
    quaternion: new Quaternion().copyFrom(node.quaternion),
    scale: new Vector3().copyFrom(node.scale),
  });
});

// Escape mid-drag puts the target back and ends the drag
window.addEventListener('keydown', (e) => e.key === 'Escape' && gizmo.cancel());

// pixi taps the view at the end of an orbit drag too, so select only when the pointer barely moved
const pressedAt = new Point();
view3d.on('pointerdowncapture', (e) => pressedAt.copyFrom(e.global));
view3d.on('pointertap', (e) => {
  if (Math.hypot(e.global.x - pressedAt.x, e.global.y - pressedAt.y) < 6) gizmo.target = e.target3D;
});
```

A turn writes the target's `quaternion`; its `rotation` and `angle` keep their old values. The handles skip the view's lights, exposure and tone curve, but while a `'beforeToneMapping'` effect such as bloom is on, the tone curve runs over them too.

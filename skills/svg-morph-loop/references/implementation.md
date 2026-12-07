# Implementation notes

## Timeline

One grid drives every track. Each scene contributes a point where it starts morphing from the previous shape (`u = -1`), then evenly spaced hold samples (`u` from 0 to 1). The track closes with the first value so the loop is seamless.

```ts
const SCENE = 2.2, MORPH = 0.6, STEPS = 18, TOTAL = SCENE * scenes.length;
const grid = scenes.flatMap((_, i) => [
  { t: i * SCENE, scene: i, u: -1 },
  ...Array.from({ length: STEPS + 1 }, (_, k) => ({ t: i * SCENE + MORPH + (k / STEPS) * (SCENE - MORPH), scene: i, u: k / STEPS })),
]);
const keyTimes = [...grid.map(g => (g.t / TOTAL).toFixed(4)), '1'].join(';');
const track = (value: (g: (typeof grid)[number]) => string) => [...grid.map(value), value(grid[0])].join(';');
// Ease the morphs, keep holds linear. One spline per interval: values.length - 1 entries.
const keySplines = grid.map((_, i) => (grid[i + 1]?.u === 0 ? '0.45 0 0.2 1' : '0 0 1 1')).join(';');
const previous = (i: number) => (i - 1 + scenes.length) % scenes.length;

const d = track(g => shapes[g.u < 0 ? previous(g.scene) : g.scene]);
const fill = track(g => scenes[g.u < 0 ? previous(g.scene) : g.scene].fill);
const opacity = (i: number) => track(g => (g.scene === i && g.u >= 0 ? String(Math.min(1, g.u / 0.12, (1 - g.u) / 0.12)) : '0'));
```

Shared attributes for every `<animate>` and `<animateTransform>`:

```tsx
const timing = { dur: `${TOTAL}s`, repeatCount: 'indefinite', keyTimes, calcMode: 'spline', keySplines } as const;
```

## Resampling

```ts
type Point = [number, number];
function resample(outline: Point[], n = 48, centerX = 100): Point[] {
  const area = outline.reduce((sum, [x, y], i) => { const [nx, ny] = outline[(i + 1) % outline.length]; return sum + x * ny - nx * y; }, 0);
  let pts = area < 0 ? [...outline].reverse() : outline; // clockwise in screen coordinates
  const score = ([x, y]: Point) => y - Math.abs(x - centerX) * 0.01;
  const start = pts.reduce((best, p, i) => (score(p) < score(pts[best]) ? i : best), 0);
  pts = [...pts.slice(start), ...pts.slice(0, start)];
  const edges = pts.map((p, i) => { const q = pts[(i + 1) % pts.length]; return Math.hypot(q[0] - p[0], q[1] - p[1]); });
  const total = edges.reduce((a, b) => a + b, 0);
  const out: Point[] = [];
  for (let k = 0, edge = 0, walked = 0; k < n; k++) {
    const target = (k / n) * total;
    while (walked + edges[edge] < target) walked += edges[edge++];
    const p = pts[edge], q = pts[(edge + 1) % pts.length], f = edges[edge] ? (target - walked) / edges[edge] : 0;
    out.push([p[0] + (q[0] - p[0]) * f, p[1] + (q[1] - p[1]) * f]);
  }
  return out;
}
const toPath = (pts: Point[]) => `M${pts.map(([x, y]) => `${x.toFixed(1)} ${y.toFixed(1)}`).join('L')}Z`;
```

## Shapes

- Circles: 120 vertices starting at -90°.
- Compound silhouettes (a snowman's head and body): keep each circle's vertices that fall outside the other circle, then sort all of them by angle around a point inside both.
- Stars and polygons: list the vertices directly; resampling spreads points along the edges.
- A rotating star turns by a multiple of its symmetry (72° for five points) so its last frame matches the next morph's start.

## Size and timing

- `values` grow with points × keyframes. Keep the `d` and `fill` tracks to the coarse grid when they get large, round to one decimal, and stay near 48 points; motion and opacity tracks can use the dense grid.
- SMIL timelines start with the document, so a loader mounted later starts mid-loop. That is fine for a loop; use `begin="indefinite"` plus `beginElement()` only when a fixed starting scene matters.
- In React, SMIL attributes pass through as written (`attributeName`, `keyTimes`, `keySplines`, `calcMode`, `repeatCount`).

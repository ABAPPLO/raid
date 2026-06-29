# SP-A Sim Core Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the pure-TypeScript authoritative simulation for SP-A (草精抢新娘 3D): 3v3 fighters, ground-AoE bubble combat with knockdown, bride snatch/carry/escort CTF, and bot AI — all deterministic, fixed-tick, zero rendering dependency, fully unit-tested.

**Architecture:** A 2D ground-plane sim (`Vec2 = {x, y}`; the renderer in Plan 2 maps `sim.y → world.z`, `world.y = 0`). `MatchSim` owns all authoritative game state and steps at a fixed `dt`; pure modules (geometry, movement, combat, explosion, bride logic) are testable in isolation. Bots produce intents from `SimState`. **No Babylon/DOM dependency in `src/sim/**`.**

**Tech Stack:** TypeScript, Vite, Vitest, SvelteKit (shell only).

## Global Constraints

- 2D ground-plane sim; `Vec2 = { x: number; y: number }`. Renderer maps `sim (x, y) → world (x, 0, y)`.
- Sim is pure TS: **no** Babylon/three/DOM/Svelte imports in `src/sim/**`.
- Fixed tick `dt = 1/60`; all time-based logic takes `dt` in seconds.
- All tunable values live in `config.ts`; no magic numbers in logic modules.
- Package manager: **pnpm**.
- TDD: every logic module gets a failing test first.
- Conventional commit messages (`feat:`, `test:`, `chore:`).

---

## File Structure (this plan)

```
package.json, vite.config.ts, svelte.config.js, tsconfig.json, vitest.config.ts
src/app.html
src/routes/+page.ts            # export const ssr = false
src/routes/+page.svelte        # stub (filled in Plan 2)
src/sim/
  types.ts       # Vec2, enums, Intent, SimState, snapshots
  config.ts      # MatchConfig + AbilityDefs defaults
  geom.ts        # distance, len, normalize, circleHit, resolveAabb, pointInRect
  fighter.ts     # Fighter class (hp, state, cooldowns, timers)
  bubble.ts      # Bubble class (fuse, exploded)
  bride.ts       # Bride class + state machine
  arena.ts       # ArenaModel interface + sampleArena()
  movement.ts    # integrate velocity + wall collision
  combat.ts      # basicAttack + skill resolution
  explosion.ts   # resolveAoE + chain detonation
  brideLogic.ts  # tryGrab / carryFollow / tryScore / dropCarrier
  matchSim.ts    # MatchSim class (tick)
  botBrain.ts    # decideBotIntent(state, botId, config)
  index.ts       # re-exports
tests/sim/<module>.test.ts
```

---

## Task 1: Project Scaffold

**Files:**
- Create: `package.json`, `vite.config.ts`, `svelte.config.js`, `tsconfig.json`, `vitest.config.ts`, `src/app.html`, `src/routes/+page.ts`, `src/routes/+page.svelte`, `tests/sim/sanity.test.ts`

**Interfaces:**
- Produces: a runnable SvelteKit+Vitest project (`pnpm test`, `pnpm dev`).

- [ ] **Step 1: Write `package.json`**

```json
{
  "name": "raid",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite dev",
    "build": "vite build",
    "preview": "vite preview",
    "test": "vitest run",
    "test:watch": "vitest",
    "check": "svelte-kit sync && svelte-check --tsconfig ./tsconfig.json"
  },
  "devDependencies": {
    "@sveltejs/adapter-auto": "^3.0.0",
    "@sveltejs/kit": "^2.0.0",
    "@sveltejs/vite-plugin-svelte": "^4.0.0",
    "svelte": "^5.0.0",
    "svelte-check": "^4.0.0",
    "typescript": "^5.5.0",
    "vite": "^5.0.0",
    "vitest": "^2.0.0"
  }
}
```

- [ ] **Step 2: Write `svelte.config.js`**

```js
import adapter from '@sveltejs/adapter-auto';
import { vitePreprocess } from '@sveltejs/vite-plugin-svelte';

/** @type {import('@sveltejs/kit').Config} */
const config = {
  preprocess: vitePreprocess(),
  kit: { adapter: adapter() }
};
export default config;
```

- [ ] **Step 3: Write `vite.config.ts`**

```ts
import { sveltekit } from '@sveltejs/vite-plugin-svelte';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [sveltekit()],
  test: {
    include: ['tests/**/*.test.ts']
  }
});
```

- [ ] **Step 4: Write `tsconfig.json`**

```json
{
  "extends": "./.svelte-kit/tsconfig.json",
  "compilerOptions": {
    "allowJs": true,
    "checkJs": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "skipLibCheck": true,
    "sourceMap": true,
    "strict": true,
    "moduleResolution": "bundler"
  }
}
```

- [ ] **Step 5: Write `vitest.config.ts`**

```ts
import { defineConfig } from 'vitest/config';
import { sveltekit } from '@sveltejs/vite-plugin-svelte';

export default defineConfig({
  plugins: [sveltekit()],
  test: { include: ['tests/**/*.test.ts'] }
});
```

- [ ] **Step 6: Write `src/app.html`**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    %sveltekit.head%
  </head>
  <body data-sveltekit-preload-data="hover">
    <div style="display: contents">%sveltekit.body%</div>
  </body>
</html>
```

- [ ] **Step 7: Write `src/routes/+page.ts`**

```ts
export const ssr = false;
```

- [ ] **Step 8: Write `src/routes/+page.svelte` (stub for Plan 2)**

```svelte
<h1>raid — SP-A</h1>
<p>Sim core under construction. Presentation layer arrives in Plan 2.</p>
```

- [ ] **Step 9: Write `tests/sim/sanity.test.ts`**

```ts
import { describe, it, expect } from 'vitest';

describe('sanity', () => {
  it('runs vitest', () => {
    expect(1 + 1).toBe(2);
  });
});
```

- [ ] **Step 10: Install and verify**

Run: `pnpm install && pnpm test`
Expected: `1 passed`. (Ignore `pnpm check` warnings about the stub page.)

- [ ] **Step 11: Commit**

```bash
git add -A
git commit -m "chore: scaffold SvelteKit + Vitest project"
```

---

## Task 2: Types & Config

**Files:**
- Create: `src/sim/types.ts`, `src/sim/config.ts`, `tests/sim/config.test.ts`

**Interfaces:**
- Produces: `Vec2`, `TeamId`, `FighterState`, `BrideState`, `Intent`, `SimState`, `MatchConfig`, `AbilityDefs`, `defaultConfig`.

- [ ] **Step 1: Write `src/sim/types.ts`**

```ts
export type Vec2 = { x: number; y: number };

export type TeamId = 0 | 1;

export type FighterState = 'alive' | 'down' | 'dead';

export type BrideState = 'grabbable' | 'carried' | 'dropped' | 'scored';

/** A player or bot's requested actions for one tick. */
export type Intent = {
  /** Normalized move direction; magnitude 0..1 (0 = stand still). */
  move: Vec2;
  dodge: boolean;
  basicAttack: boolean;
  skill: boolean;
  placeBubble: boolean;
};

export type FighterSnapshot = {
  id: number;
  team: TeamId;
  pos: Vec2;
  facing: number;
  hp: number;
  state: FighterState;
  isBot: boolean;
};

export type BubbleSnapshot = { id: number; pos: Vec2; owner: number; fuse: number };

export type BrideSnapshot = { id: number; pos: Vec2; state: BrideState; carrier: number | null; team: TeamId };

export type SimState = {
  fighters: FighterSnapshot[];
  bubbles: BubbleSnapshot[];
  brides: BrideSnapshot[];
  score: [number, number];
  matchTime: number;
  winner: TeamId | null;
};
```

- [ ] **Step 2: Write `src/sim/config.ts`**

```ts
export type MatchConfig = {
  tickDt: number;
  fighterHp: number;
  moveSpeed: number;        // m/s
  dodgeSpeed: number;       // m/s burst
  dodgeDuration: number;    // s
  dodgeCd: number;          // s
  bubbleDamage: number;
  bubbleFuse: number;       // s
  bubbleRadius: number;     // m (ground circle)
  bubbleMaxConcurrent: number;
  bubbleCd: number;         // s
  knockdownDuration: number; // s
  respawnTime: number;      // s
  brideSpawnInterval: number; // s per team
  brideCarrySlowdown: number; // 0..1 fraction removed from moveSpeed
  grabRadius: number;       // m
  winBrides: number;
  matchTimeLimit: number;   // s
};

export type AbilityDefs = {
  basic: { range: number; arc: number; damage: number; cd: number };
  skill: { range: number; damage: number; knockback: number; cd: number };
};

export const defaultConfig: MatchConfig = {
  tickDt: 1 / 60,
  fighterHp: 100,
  moveSpeed: 6,
  dodgeSpeed: 12,
  dodgeDuration: 0.25,
  dodgeCd: 3,
  bubbleDamage: 25,
  bubbleFuse: 2.5,
  bubbleRadius: 3,
  bubbleMaxConcurrent: 1,
  bubbleCd: 3,
  knockdownDuration: 1.2,
  respawnTime: 5,
  brideSpawnInterval: 15,
  brideCarrySlowdown: 0.4,
  grabRadius: 2,
  winBrides: 3,
  matchTimeLimit: 5 * 60
};

export const defaultAbilities: AbilityDefs = {
  basic: { range: 2.5, arc: Math.PI / 4, damage: 12, cd: 0.5 },
  skill: { range: 3.5, damage: 30, knockback: 4, cd: 8 }
};
```

- [ ] **Step 3: Write `tests/sim/config.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { defaultConfig, defaultAbilities } from '../../src/sim/config';

describe('config', () => {
  it('uses 60Hz tick', () => {
    expect(defaultConfig.tickDt).toBeCloseTo(1 / 60);
  });
  it('win threshold is 3 brides for SP-A', () => {
    expect(defaultConfig.winBrides).toBe(3);
  });
  it('basic attack arc is 90 degrees total', () => {
    expect(defaultAbilities.basic.arc).toBeCloseTo(Math.PI / 4); // half-angle
  });
});
```

- [ ] **Step 4: Run test (passes — config is data)**

Run: `pnpm test tests/sim/config.test.ts`
Expected: `3 passed`.

- [ ] **Step 5: Commit**

```bash
git add src/sim/types.ts src/sim/config.ts tests/sim/config.test.ts
git commit -m "feat(sim): add core types and tunable config"
```

---

## Task 3: Geometry Helpers

**Files:**
- Create: `src/sim/geom.ts`, `tests/sim/geom.test.ts`
- Consumes: `Vec2` from `types.ts`

**Interfaces:**
- Produces: `dist(a,b)`, `len(v)`, `normalize(v)`, `add/sub/scale`, `circleHit(a,ar,b,br)`, `pointInRect(p, rect)`, `resolveCircleAabb(pos, radius, box)`.

- [ ] **Step 1: Write failing test `tests/sim/geom.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { dist, normalize, circleHit, pointInRect, resolveCircleAabb } from '../../src/sim/geom';

describe('geom', () => {
  it('distance', () => {
    expect(dist({ x: 0, y: 0 }, { x: 3, y: 4 })).toBe(5);
  });
  it('normalize unit vector', () => {
    const n = normalize({ x: 3, y: 4 });
    expect(n.x).toBeCloseTo(0.6);
    expect(n.y).toBeCloseTo(0.8);
  });
  it('normalize zero stays zero', () => {
    expect(normalize({ x: 0, y: 0 })).toEqual({ x: 0, y: 0 });
  });
  it('circleHit detects overlap', () => {
    expect(circleHit({ x: 0, y: 0 }, 1, { x: 1.5, y: 0 }, 1)).toBe(true);
    expect(circleHit({ x: 0, y: 0 }, 1, { x: 3, y: 0 }, 1)).toBe(false);
  });
  it('pointInRect', () => {
    const r = { x: 0, y: 0, w: 4, h: 2 };
    expect(pointInRect({ x: 2, y: 1 }, r)).toBe(true);
    expect(pointInRect({ x: 5, y: 1 }, r)).toBe(false);
  });
  it('resolveCircleAabb pushes circle outside box', () => {
    const box = { x: 0, y: 0, w: 4, h: 4 };
    const out = resolveCircleAabb({ x: 2, y: 2 }, 1, box);
    expect(out.x <= 1 || out.x >= 3 || out.y <= 1 || out.y >= 3).toBe(true);
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm test tests/sim/geom.test.ts`
Expected: FAIL — `Cannot find module '../../src/sim/geom'`.

- [ ] **Step 3: Write `src/sim/geom.ts`**

```ts
import type { Vec2 } from './types';

export type Rect = { x: number; y: number; w: number; h: number };

export const dist = (a: Vec2, b: Vec2): number => Math.hypot(a.x - b.x, a.y - b.y);

export const len = (v: Vec2): number => Math.hypot(v.x, v.y);

export const normalize = (v: Vec2): Vec2 => {
  const l = len(v);
  return l < 1e-9 ? { x: 0, y: 0 } : { x: v.x / l, y: v.y / l };
};

export const add = (a: Vec2, b: Vec2): Vec2 => ({ x: a.x + b.x, y: a.y + b.y });
export const sub = (a: Vec2, b: Vec2): Vec2 => ({ x: a.x - b.x, y: a.y - b.y });
export const scale = (v: Vec2, s: number): Vec2 => ({ x: v.x * s, y: v.y * s });

export const circleHit = (a: Vec2, ar: number, b: Vec2, br: number): boolean =>
  dist(a, b) <= ar + br;

export const pointInRect = (p: Vec2, r: Rect): boolean =>
  p.x >= r.x && p.x <= r.x + r.w && p.y >= r.y && p.y <= r.y + r.h;

/** Push a circle out of an axis-aligned box along the shortest axis. Returns the resolved center. */
export const resolveCircleAabb = (pos: Vec2, radius: number, box: Rect): Vec2 => {
  const nearestX = Math.max(box.x, Math.min(pos.x, box.x + box.w));
  const nearestY = Math.max(box.y, Math.min(pos.y, box.y + box.h));
  const dx = pos.x - nearestX;
  const dy = pos.y - nearestY;
  const d = Math.hypot(dx, dy);
  if (d > radius && !pointInRect(pos, box)) return pos; // no overlap
  if (pointInRect(pos, box)) {
    const left = pos.x - box.x;
    const right = box.x + box.w - pos.x;
    const top = pos.y - box.y;
    const bottom = box.y + box.h - pos.y;
    const m = Math.min(left, right, top, bottom);
    if (m === left) return { x: box.x - radius, y: pos.y };
    if (m === right) return { x: box.x + box.w + radius, y: pos.y };
    if (m === top) return { x: pos.x, y: box.y - radius };
    return { x: pos.x, y: box.y + box.h + radius };
  }
  const nx = d < 1e-9 ? 1 : dx / d;
  const ny = d < 1e-9 ? 0 : dy / d;
  return { x: nearestX + nx * radius, y: nearestY + ny * radius };
};
```

- [ ] **Step 4: Run test to verify it passes**

Run: `pnpm test tests/sim/geom.test.ts`
Expected: `6 passed`.

- [ ] **Step 5: Commit**

```bash
git add src/sim/geom.ts tests/sim/geom.test.ts
git commit -m "feat(sim): add geometry helpers"
```

---

## Task 4: Entity Models

**Files:**
- Create: `src/sim/fighter.ts`, `src/sim/bubble.ts`, `src/sim/bride.ts`, `tests/sim/entities.test.ts`
- Consumes: `types.ts`, `config.ts`

**Interfaces:**
- Produces: `Fighter` class with `takeDamage(d): boolean` (true if newly dead), `startDown(s)`, `startRespawn(pos, s, hp)`, `tickTimers(dt)`, `alive` getter; `Bubble` class with `tick(dt): boolean` (true when fuse expired); `Bride` class with `grab(by)`, `follow(pos)`, `dropAt(pos)`, `score()`, `isGrabbable()`.

- [ ] **Step 1: Write failing test `tests/sim/entities.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { Fighter } from '../../src/sim/fighter';
import { Bubble } from '../../src/sim/bubble';
import { Bride } from '../../src/sim/bride';

describe('Fighter', () => {
  it('takes damage and dies at 0 hp', () => {
    const f = new Fighter(1, 0, { x: 0, y: 0 }, 100, false);
    expect(f.takeDamage(100)).toBe(true);
    expect(f.state).toBe('dead');
  });
  it('down state is not dead', () => {
    const f = new Fighter(1, 0, { x: 0, y: 0 }, 100, false);
    f.startDown(1.2);
    expect(f.state).toBe('down');
    expect(f.alive).toBe(false);
  });
  it('tickTimers recovers from down', () => {
    const f = new Fighter(1, 0, { x: 0, y: 0 }, 100, false);
    f.startDown(1.0);
    f.tickTimers(1.5);
    expect(f.state).toBe('alive');
  });
  it('startRespawn counts down then revives', () => {
    const f = new Fighter(1, 0, { x: 0, y: 0 }, 100, false);
    f.startRespawn({ x: 5, y: 5 }, 1.0, 100);
    expect(f.state).toBe('dead');
    f.tickTimers(1.5);
    expect(f.state).toBe('alive');
    expect(f.hp).toBe(100);
    expect(f.pos).toEqual({ x: 5, y: 5 });
  });
});

describe('Bubble', () => {
  it('ticks fuse and signals explode at 0', () => {
    const b = new Bubble(0, { x: 0, y: 0 }, 1, 2.5);
    expect(b.tick(2.4)).toBe(false);
    expect(b.tick(0.2)).toBe(true);
    expect(b.exploded).toBe(true);
  });
});

describe('Bride', () => {
  it('can be grabbed, followed, scored', () => {
    const br = new Bride(0, { x: 10, y: 10 }, 1);
    expect(br.isGrabbable()).toBe(true);
    br.grab(5);
    expect(br.state).toBe('carried');
    expect(br.carrier).toBe(5);
    br.follow({ x: 1, y: 1 });
    expect(br.pos).toEqual({ x: 1, y: 1 });
    br.score();
    expect(br.state).toBe('scored');
  });
  it('drop puts it back on the ground grabbable', () => {
    const br = new Bride(0, { x: 10, y: 10 }, 1);
    br.grab(5);
    br.dropAt({ x: 3, y: 3 });
    expect(br.state).toBe('dropped');
    expect(br.isGrabbable()).toBe(true);
    expect(br.pos).toEqual({ x: 3, y: 3 });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pnpm test tests/sim/entities.test.ts`
Expected: FAIL — modules not found.

- [ ] **Step 3: Write `src/sim/fighter.ts`**

```ts
import type { Vec2, FighterState, TeamId } from './types';

export class Fighter {
  id: number;
  team: TeamId;
  pos: Vec2;
  vel: Vec2 = { x: 0, y: 0 };
  facing = 0;
  hp: number;
  maxHp: number;
  state: FighterState = 'alive';
  stateTimer = 0;
  isBot: boolean;
  dodgeCd = 0;
  basicCd = 0;
  skillCd = 0;
  bubbleCd = 0;
  carriedBrideId: number | null = null;
  private respawnHp = 0;

  constructor(id: number, team: TeamId, pos: Vec2, hp: number, isBot: boolean) {
    this.id = id;
    this.team = team;
    this.pos = { ...pos };
    this.hp = hp;
    this.maxHp = hp;
    this.isBot = isBot;
  }

  get alive(): boolean {
    return this.state === 'alive';
  }

  /** Apply damage; returns true if this damage killed the fighter. */
  takeDamage(d: number): boolean {
    if (this.state === 'dead') return false;
    this.hp -= d;
    if (this.hp <= 0) {
      this.hp = 0;
      this.state = 'dead';
      return true;
    }
    return false;
  }

  startDown(duration: number): void {
    this.state = 'down';
    this.stateTimer = duration;
    this.vel = { x: 0, y: 0 };
  }

  startRespawn(pos: Vec2, duration: number, hp: number): void {
    this.state = 'dead';
    this.stateTimer = duration;
    this.pos = { ...pos };
    this.respawnHp = hp;
    this.carriedBrideId = null;
  }

  /** Advance timers by dt seconds (cooldowns, down-recovery, respawn). */
  tickTimers(dt: number): void {
    this.dodgeCd = Math.max(0, this.dodgeCd - dt);
    this.basicCd = Math.max(0, this.basicCd - dt);
    this.skillCd = Math.max(0, this.skillCd - dt);
    this.bubbleCd = Math.max(0, this.bubbleCd - dt);
    if (this.stateTimer > 0) {
      this.stateTimer -= dt;
      if (this.stateTimer <= 0) {
        if (this.state === 'down') {
          this.state = 'alive';
        } else if (this.state === 'dead') {
          this.state = 'alive';
          this.hp = this.respawnHp || this.maxHp;
        }
        this.stateTimer = 0;
      }
    }
  }
}
```

- [ ] **Step 4: Write `src/sim/bubble.ts`**

```ts
import type { Vec2 } from './types';

export class Bubble {
  id: number;
  pos: Vec2;
  owner: number;
  fuse: number;
  exploded = false;

  constructor(id: number, pos: Vec2, owner: number, fuse: number) {
    this.id = id;
    this.pos = { ...pos };
    this.owner = owner;
    this.fuse = fuse;
  }

  /** Advance fuse by dt; returns true the tick it should explode. */
  tick(dt: number): boolean {
    if (this.exploded) return false;
    this.fuse -= dt;
    if (this.fuse <= 0) {
      this.exploded = true;
      return true;
    }
    return false;
  }
}
```

- [ ] **Step 5: Write `src/sim/bride.ts`**

```ts
import type { Vec2, BrideState, TeamId } from './types';

export class Bride {
  id: number;
  pos: Vec2;
  state: BrideState = 'grabbable';
  carrier: number | null = null;
  team: TeamId;

  constructor(id: number, pos: Vec2, team: TeamId) {
    this.id = id;
    this.pos = { ...pos };
    this.team = team;
  }

  isGrabbable(): boolean {
    return this.state === 'grabbable' || this.state === 'dropped';
  }

  grab(by: number): void {
    this.state = 'carried';
    this.carrier = by;
  }

  follow(pos: Vec2): void {
    if (this.state === 'carried') this.pos = { ...pos };
  }

  dropAt(pos: Vec2): void {
    this.state = 'dropped';
    this.carrier = null;
    this.pos = { ...pos };
  }

  score(): void {
    this.state = 'scored';
    this.carrier = null;
  }
}
```

- [ ] **Step 6: Run test to verify it passes**

Run: `pnpm test tests/sim/entities.test.ts`
Expected: `7 passed`.

- [ ] **Step 7: Commit**

```bash
git add src/sim/fighter.ts src/sim/bubble.ts src/sim/bride.ts tests/sim/entities.test.ts
git commit -m "feat(sim): add Fighter, Bubble, Bride entity models"
```

---

## Task 5: Arena Model

**Files:**
- Create: `src/sim/arena.ts`, `tests/sim/arena.test.ts`
- Consumes: `geom.ts` (`Rect`), `types.ts`

**Interfaces:**
- Produces: `ArenaModel` interface (`{ size: Vec2; walls: Rect[]; brideZone: [Rect, Rect]; spawnZone: [Vec2, Vec2]; bounds: Rect }`), `sampleArena()`.

- [ ] **Step 1: Write failing test `tests/sim/arena.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { sampleArena } from '../../src/sim/arena';

describe('arena', () => {
  it('sample arena is 40x40 with two bride zones at opposite ends', () => {
    const a = sampleArena();
    expect(a.size.x).toBe(40);
    expect(a.size.y).toBe(40);
    expect(a.walls.length).toBeGreaterThan(0);
    expect(a.brideZone[0]).not.toEqual(a.brideZone[1]);
    expect(a.spawnZone.length).toBe(2);
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `pnpm test tests/sim/arena.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Write `src/sim/arena.ts`**

```ts
import type { Vec2, TeamId } from './types';
import type { Rect } from './geom';

export type ArenaModel = {
  size: Vec2;
  walls: Rect[];
  /** brideZone[team] — where that team's brides spawn. */
  brideZone: [Rect, Rect];
  /** spawnZone[team] — respawn point for that team. */
  spawnZone: [Vec2, Vec2];
  bounds: Rect;
};

export const sampleArena = (): ArenaModel => ({
  size: { x: 40, y: 40 },
  walls: [
    { x: 16, y: 16, w: 8, h: 1.2 },
    { x: 16, y: 22.8, w: 8, h: 1.2 },
    { x: 10, y: 18, w: 1.2, h: 4 },
    { x: 28.8, y: 18, w: 1.2, h: 4 }
  ],
  brideZone: [
    { x: 1, y: 18, w: 4, h: 4 },   // team 0 (left)
    { x: 35, y: 18, w: 4, h: 4 }   // team 1 (right)
  ],
  spawnZone: [
    { x: 3, y: 3 },
    { x: 37, y: 37 }
  ],
  bounds: { x: 0, y: 0, w: 40, h: 40 }
});
```

- [ ] **Step 4: Run to verify it passes**

Run: `pnpm test tests/sim/arena.test.ts`
Expected: `1 passed`.

- [ ] **Step 5: Commit**

```bash
git add src/sim/arena.ts tests/sim/arena.test.ts
git commit -m "feat(sim): add arena model and sample arena"
```

---

## Task 6: Movement

**Files:**
- Create: `src/sim/movement.ts`, `tests/sim/movement.test.ts`
- Consumes: `geom.ts`, `fighter.ts`, `arena.ts`, `config.ts`, `types.ts`

**Interfaces:**
- Produces: `moveFighter(fighter, intent, dt, config, arena)` — applies dodge or walk, integrates position, resolves walls and bounds.

- [ ] **Step 1: Write failing test `tests/sim/movement.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { Fighter } from '../../src/sim/fighter';
import { moveFighter } from '../../src/sim/movement';
import { sampleArena } from '../../src/sim/arena';
import { defaultConfig } from '../../src/sim/config';
import type { Intent } from '../../src/sim/types';

const idle: Intent = { move: { x: 0, y: 0 }, dodge: false, basicAttack: false, skill: false, placeBubble: false };

describe('movement', () => {
  it('walks east at moveSpeed', () => {
    const f = new Fighter(1, 0, { x: 20, y: 20 }, 100, false);
    moveFighter(f, { ...idle, move: { x: 1, y: 0 } }, 1, defaultConfig, sampleArena());
    expect(f.pos.x).toBeCloseTo(20 + defaultConfig.moveSpeed);
  });
  it('dodge is faster and sets cooldown', () => {
    const f = new Fighter(1, 0, { x: 20, y: 20 }, 100, false);
    moveFighter(f, { ...idle, move: { x: 1, y: 0 }, dodge: true }, 1, defaultConfig, sampleArena());
    expect(f.pos.x).toBeGreaterThan(20 + defaultConfig.moveSpeed);
    expect(f.dodgeCd).toBe(defaultConfig.dodgeCd);
  });
  it('cannot dodge while on cooldown', () => {
    const f = new Fighter(1, 0, { x: 20, y: 20 }, 100, false);
    f.dodgeCd = 1;
    const startX = f.pos.x;
    moveFighter(f, { ...idle, move: { x: 1, y: 0 }, dodge: true }, 1, defaultConfig, sampleArena());
    expect(f.pos.x).toBeCloseTo(startX + defaultConfig.moveSpeed);
  });
  it('clamps to arena bounds', () => {
    const f = new Fighter(1, 0, { x: 39.5, y: 20 }, 100, false);
    moveFighter(f, { ...idle, move: { x: 1, y: 0 } }, 1, defaultConfig, sampleArena());
    expect(f.pos.x).toBeLessThanOrEqual(40);
  });
  it('carrying a bride slows movement', () => {
    const f = new Fighter(1, 0, { x: 20, y: 20 }, 100, false);
    f.carriedBrideId = 5;
    moveFighter(f, { ...idle, move: { x: 1, y: 0 } }, 1, defaultConfig, sampleArena());
    const expected = 20 + defaultConfig.moveSpeed * (1 - defaultConfig.brideCarrySlowdown);
    expect(f.pos.x).toBeCloseTo(expected);
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `pnpm test tests/sim/movement.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Write `src/sim/movement.ts`**

```ts
import type { Intent } from './types';
import type { Fighter } from './fighter';
import type { ArenaModel } from './arena';
import type { MatchConfig } from './config';
import { normalize, scale, resolveCircleAabb } from './geom';

const FIGHTER_RADIUS = 0.6;

export function moveFighter(f: Fighter, intent: Intent, dt: number, cfg: MatchConfig, arena: ArenaModel): void {
  if (!f.alive) {
    f.vel = { x: 0, y: 0 };
    return;
  }
  const dir = normalize(intent.move);
  if (dir.x !== 0 || dir.y !== 0) f.facing = Math.atan2(dir.y, dir.x);

  const canDodge = intent.dodge && f.dodgeCd <= 0;
  let speed = canDodge ? cfg.dodgeSpeed : cfg.moveSpeed;
  if (f.carriedBrideId !== null) speed *= 1 - cfg.brideCarrySlowdown;

  f.vel = scale(dir, speed);
  f.pos.x += f.vel.x * dt;
  f.pos.y += f.vel.y * dt;

  if (canDodge) f.dodgeCd = cfg.dodgeCd;

  for (const w of arena.walls) {
    f.pos = resolveCircleAabb(f.pos, FIGHTER_RADIUS, w);
  }
  f.pos.x = Math.max(FIGHTER_RADIUS, Math.min(arena.size.x - FIGHTER_RADIUS, f.pos.x));
  f.pos.y = Math.max(FIGHTER_RADIUS, Math.min(arena.size.y - FIGHTER_RADIUS, f.pos.y));
}
```

- [ ] **Step 4: Run to verify it passes**

Run: `pnpm test tests/sim/movement.test.ts`
Expected: `5 passed`.

- [ ] **Step 5: Commit**

```bash
git add src/sim/movement.ts tests/sim/movement.test.ts
git commit -m "feat(sim): add fighter movement and wall/bounds collision"
```

---

## Task 7: Combat (melee)

**Files:**
- Create: `src/sim/combat.ts`, `tests/sim/combat.test.ts`
- Consumes: `fighter.ts`, `config.ts`, `geom.ts`, `types.ts`

**Interfaces:**
- Produces: `resolveBasicAttack(attacker, targets, defs)` and `resolveSkill(attacker, targets, defs)`.

- [ ] **Step 1: Write failing test `tests/sim/combat.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { Fighter } from '../../src/sim/fighter';
import { resolveBasicAttack, resolveSkill } from '../../src/sim/combat';
import { defaultAbilities } from '../../src/sim/config';

describe('combat', () => {
  it('basic attack hits a target in range and arc', () => {
    const a = new Fighter(1, 0, { x: 0, y: 0 }, 100, false);
    a.facing = 0;
    const t = new Fighter(2, 1, { x: 2, y: 0 }, 100, false);
    resolveBasicAttack(a, [t], defaultAbilities);
    expect(t.hp).toBe(100 - defaultAbilities.basic.damage);
    expect(a.basicCd).toBe(defaultAbilities.basic.cd);
  });
  it('basic attack misses target behind (outside arc)', () => {
    const a = new Fighter(1, 0, { x: 0, y: 0 }, 100, false);
    a.facing = 0;
    const t = new Fighter(2, 1, { x: -2, y: 0 }, 100, false);
    resolveBasicAttack(a, [t], defaultAbilities);
    expect(t.hp).toBe(100);
  });
  it('basic attack on cooldown does nothing', () => {
    const a = new Fighter(1, 0, { x: 0, y: 0 }, 100, false);
    a.basicCd = 0.2;
    const t = new Fighter(2, 1, { x: 2, y: 0 }, 100, false);
    resolveBasicAttack(a, [t], defaultAbilities);
    expect(t.hp).toBe(100);
  });
  it('skill hits within range regardless of arc and sets cd', () => {
    const a = new Fighter(1, 0, { x: 0, y: 0 }, 100, false);
    a.facing = 0;
    const t = new Fighter(2, 1, { x: 3, y: 0.5 }, 100, false);
    resolveSkill(a, [t], defaultAbilities);
    expect(t.hp).toBe(100 - defaultAbilities.skill.damage);
    expect(a.skillCd).toBe(defaultAbilities.skill.cd);
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `pnpm test tests/sim/combat.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Write `src/sim/combat.ts`**

```ts
import type { Fighter } from './fighter';
import type { AbilityDefs } from './config';
import { dist } from './geom';

function angleDelta(a: number, b: number): number {
  let d = b - a;
  while (d > Math.PI) d -= Math.PI * 2;
  while (d < -Math.PI) d += Math.PI * 2;
  return d;
}

export function resolveBasicAttack(attacker: Fighter, targets: Fighter[], defs: AbilityDefs): void {
  if (!attacker.alive || attacker.basicCd > 0) return;
  const { range, arc, damage } = defs.basic;
  for (const t of targets) {
    if (!t.alive || t.team === attacker.team) continue;
    if (dist(attacker.pos, t.pos) > range) continue;
    const angleTo = Math.atan2(t.pos.y - attacker.pos.y, t.pos.x - attacker.pos.x);
    if (Math.abs(angleDelta(attacker.facing, angleTo)) <= arc) {
      t.takeDamage(damage);
    }
  }
  attacker.basicCd = defs.basic.cd;
}

export function resolveSkill(attacker: Fighter, targets: Fighter[], defs: AbilityDefs): void {
  if (!attacker.alive || attacker.skillCd > 0) return;
  const { range, damage, cd } = defs.skill;
  for (const t of targets) {
    if (!t.alive || t.team === attacker.team) continue;
    if (dist(attacker.pos, t.pos) <= range) {
      t.takeDamage(damage);
    }
  }
  attacker.skillCd = cd;
}
```

- [ ] **Step 4: Run to verify it passes**

Run: `pnpm test tests/sim/combat.test.ts`
Expected: `4 passed`.

- [ ] **Step 5: Commit**

```bash
git add src/sim/combat.ts tests/sim/combat.test.ts
git commit -m "feat(sim): add melee basic attack and skill resolution"
```

---

## Task 8: Explosion (AoE + chain)

**Files:**
- Create: `src/sim/explosion.ts`, `tests/sim/explosion.test.ts`
- Consumes: `bubble.ts`, `fighter.ts`, `config.ts`, `geom.ts`

**Interfaces:**
- Produces: `explode(bubble, bubbles, fighters, cfg)` — damages/knocks down fighters in radius, chain-detonates overlapping bubbles; returns exploded ids.

- [ ] **Step 1: Write failing test `tests/sim/explosion.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { Bubble } from '../../src/sim/bubble';
import { Fighter } from '../../src/sim/fighter';
import { explode } from '../../src/sim/explosion';
import { defaultConfig } from '../../src/sim/config';

describe('explosion', () => {
  it('damages and knocks down fighters in radius', () => {
    const b = new Bubble(0, { x: 0, y: 0 }, 1, 0);
    const f = new Fighter(1, 0, { x: 2, y: 0 }, 100, false);
    explode(b, [], [f], defaultConfig);
    expect(f.hp).toBe(100 - defaultConfig.bubbleDamage);
    expect(f.state).toBe('down');
  });
  it('does not affect fighters outside radius', () => {
    const b = new Bubble(0, { x: 0, y: 0 }, 1, 0);
    const f = new Fighter(1, 0, { x: 5, y: 0 }, 100, false);
    explode(b, [], [f], defaultConfig);
    expect(f.hp).toBe(100);
    expect(f.state).toBe('alive');
  });
  it('chain-detonates overlapping bubbles', () => {
    const b0 = new Bubble(0, { x: 0, y: 0 }, 1, 0);
    const b1 = new Bubble(1, { x: 2, y: 0 }, 1, 5);
    const far = new Bubble(2, { x: 20, y: 0 }, 1, 5);
    const chained = explode(b0, [b1, far], [], defaultConfig);
    expect(chained).toContain(1);
    expect(b1.exploded).toBe(true);
    expect(far.exploded).toBe(false);
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `pnpm test tests/sim/explosion.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Write `src/sim/explosion.ts`**

```ts
import type { Bubble } from './bubble';
import type { Fighter } from './fighter';
import type { MatchConfig } from './config';
import { circleHit } from './geom';

const BUBBLE_HIT_RADIUS = 0.5;

export function explode(
  bubble: Bubble,
  bubbles: Bubble[],
  fighters: Fighter[],
  cfg: MatchConfig
): number[] {
  const exploded: number[] = [];
  const queue: Bubble[] = [bubble];
  const seen = new Set<number>();

  while (queue.length > 0) {
    const cur = queue.shift()!;
    if (seen.has(cur.id)) continue;
    seen.add(cur.id);
    cur.exploded = true;
    exploded.push(cur.id);

    for (const f of fighters) {
      if (!f.alive) continue;
      if (circleHit(cur.pos, cfg.bubbleRadius, f.pos, BUBBLE_HIT_RADIUS)) {
        f.takeDamage(cfg.bubbleDamage);
        if (f.state !== 'dead') f.startDown(cfg.knockdownDuration);
      }
    }
    for (const other of bubbles) {
      if (other.id === cur.id || other.exploded || seen.has(other.id)) continue;
      if (circleHit(cur.pos, cfg.bubbleRadius, other.pos, BUBBLE_HIT_RADIUS)) {
        queue.push(other);
      }
    }
  }
  return exploded;
}
```

- [ ] **Step 4: Run to verify it passes**

Run: `pnpm test tests/sim/explosion.test.ts`
Expected: `3 passed`.

- [ ] **Step 5: Commit**

```bash
git add src/sim/explosion.ts tests/sim/explosion.test.ts
git commit -m "feat(sim): add bubble AoE explosion with chain detonation"
```

---

## Task 9: Bride Logic

**Files:**
- Create: `src/sim/brideLogic.ts`, `tests/sim/brideLogic.test.ts`
- Consumes: `fighter.ts`, `bride.ts`, `arena.ts`, `config.ts`, `geom.ts`

**Interfaces:**
- Produces: `tryBrideInteract(fighter, brides, arena, cfg)` (returns `{grabbed, scored}`), `carryFollow(brides, fighters)`, `dropCarrier(fighter, brides)`.

- [ ] **Step 1: Write failing test `tests/sim/brideLogic.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { Fighter } from '../../src/sim/fighter';
import { Bride } from '../../src/sim/bride';
import { tryBrideInteract, carryFollow, dropCarrier } from '../../src/sim/brideLogic';
import { sampleArena } from '../../src/sim/arena';
import { defaultConfig } from '../../src/sim/config';

describe('brideLogic', () => {
  it('grabs an adjacent enemy bride', () => {
    const f = new Fighter(1, 0, { x: 2.5, y: 20 }, 100, false);
    const br = new Bride(0, { x: 3, y: 20 }, 1);
    const out = tryBrideInteract(f, [br], sampleArena(), defaultConfig);
    expect(out.grabbed).toBe(true);
    expect(br.state).toBe('carried');
    expect(f.carriedBrideId).toBe(0);
  });
  it('scores when carrying bride into home zone', () => {
    const f = new Fighter(1, 0, { x: 3, y: 19 }, 100, false); // inside brideZone[0]={x:1,y:18,w:4,h:4}
    f.carriedBrideId = 0;
    const br = new Bride(0, { x: 3, y: 19 }, 1);
    br.grab(1);
    const out = tryBrideInteract(f, [br], sampleArena(), defaultConfig);
    expect(out.scored).toBe(true);
    expect(br.state).toBe('scored');
  });
  it('carryFollow moves carried bride to carrier pos', () => {
    const f = new Fighter(1, 0, { x: 7, y: 8 }, 100, false);
    f.carriedBrideId = 0;
    const br = new Bride(0, { x: 0, y: 0 }, 1);
    br.grab(1);
    carryFollow([br], [f]);
    expect(br.pos).toEqual({ x: 7, y: 8 });
  });
  it('dropCarrier drops bride at carrier pos and clears link', () => {
    const f = new Fighter(1, 0, { x: 5, y: 5 }, 100, false);
    f.carriedBrideId = 0;
    const br = new Bride(0, { x: 5, y: 5 }, 1);
    br.grab(1);
    dropCarrier(f, [br]);
    expect(br.state).toBe('dropped');
    expect(f.carriedBrideId).toBeNull();
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `pnpm test tests/sim/brideLogic.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Write `src/sim/brideLogic.ts`**

```ts
import type { Fighter } from './fighter';
import type { Bride } from './bride';
import type { ArenaModel } from './arena';
import type { MatchConfig } from './config';
import { dist, pointInRect } from './geom';

export type BrideInteractResult = { grabbed: boolean; scored: boolean };

export function tryBrideInteract(
  f: Fighter,
  brides: Bride[],
  arena: ArenaModel,
  cfg: MatchConfig
): BrideInteractResult {
  const result: BrideInteractResult = { grabbed: false, scored: false };
  if (!f.alive) return result;

  if (f.carriedBrideId !== null) {
    const carried = brides.find((b) => b.id === f.carriedBrideId);
    if (carried && pointInRect(f.pos, arena.brideZone[f.team])) {
      carried.score();
      f.carriedBrideId = null;
      result.scored = true;
      return result;
    }
  }

  for (const b of brides) {
    if (b.team === f.team) continue;
    if (!b.isGrabbable()) continue;
    if (dist(f.pos, b.pos) <= cfg.grabRadius) {
      b.grab(f.id);
      f.carriedBrideId = b.id;
      result.grabbed = true;
      return result;
    }
  }
  return result;
}

export function carryFollow(brides: Bride[], fighters: Fighter[]): void {
  for (const b of brides) {
    if (b.state !== 'carried' || b.carrier === null) continue;
    const carrier = fighters.find((f) => f.id === b.carrier);
    if (carrier) b.follow(carrier.pos);
  }
}

export function dropCarrier(f: Fighter, brides: Bride[]): void {
  if (f.carriedBrideId === null) return;
  const b = brides.find((x) => x.id === f.carriedBrideId);
  if (b) b.dropAt(f.pos);
  f.carriedBrideId = null;
}
```

- [ ] **Step 4: Run to verify it passes**

Run: `pnpm test tests/sim/brideLogic.test.ts`
Expected: `4 passed`.

- [ ] **Step 5: Commit**

```bash
git add src/sim/brideLogic.ts tests/sim/brideLogic.test.ts
git commit -m "feat(sim): add bride grab/carry/score/drop logic"
```

---

## Task 10: MatchSim Orchestrator

**Files:**
- Create: `src/sim/matchSim.ts`, `src/sim/index.ts`, `tests/sim/matchSim.test.ts`
- Consumes: all prior sim modules

**Interfaces:**
- Produces: `MatchSim` class — `constructor(config, arena, abilities)`, `addFighter(team, isBot)`, `tick(dt, intents)`, `snapshot(): SimState`, `winner`. Includes test helpers `spawnBrideForTest(team, pos)` and `requestBrideInteract(fighterId)`.

- [ ] **Step 1: Write failing test `tests/sim/matchSim.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { MatchSim } from '../../src/sim/matchSim';
import { sampleArena } from '../../src/sim/arena';
import { defaultConfig, defaultAbilities } from '../../src/sim/config';
import type { Intent } from '../../src/sim/types';

const idle: Intent = { move: { x: 0, y: 0 }, dodge: false, basicAttack: false, skill: false, placeBubble: false };

function newMatch(): MatchSim {
  return new MatchSim(defaultConfig, sampleArena(), defaultAbilities);
}

describe('MatchSim', () => {
  it('adds fighters and returns them in snapshot', () => {
    const m = newMatch();
    m.addFighter(0, false);
    m.addFighter(1, true);
    const s = m.snapshot();
    expect(s.fighters.length).toBe(2);
    expect(s.score).toEqual([0, 0]);
    expect(s.winner).toBeNull();
  });
  it('a bubble explodes and knocks down a nearby fighter', () => {
    const m = newMatch();
    const a = m.addFighter(0, false); a.pos = { x: 10, y: 10 };
    const victim = m.addFighter(1, false); victim.pos = { x: 11, y: 10 };
    const place: Intent = { ...idle, placeBubble: true };
    m.tick(defaultConfig.tickDt, [place, idle]);
    const ticks = Math.ceil(defaultConfig.bubbleFuse / defaultConfig.tickDt) + 1;
    for (let i = 0; i < ticks; i++) m.tick(defaultConfig.tickDt, [idle, idle]);
    expect(victim.hp).toBeLessThan(100);
    expect(victim.state).toBe('down');
  });
  it('scores and declares a winner at winBrides', () => {
    const m = newMatch();
    const scorer = m.addFighter(0, false);
    scorer.pos = { x: 3, y: 19 };
    m.spawnBrideForTest(1, { x: 3, y: 19 }); // enemy bride adjacent
    m.requestBrideInteract(scorer.id);        // grab
    expect(scorer.carriedBrideId).not.toBeNull();
    m.requestBrideInteract(scorer.id);        // score (already in home zone brideZone[0])
    expect(m.snapshot().score[0]).toBe(1);
    for (let n = 1; n < defaultConfig.winBrides; n++) {
      m.spawnBrideForTest(1, { x: 3, y: 19 });
      scorer.pos = { x: 3, y: 19 };
      m.requestBrideInteract(scorer.id);      // grab
      m.requestBrideInteract(scorer.id);      // score
    }
    expect(m.snapshot().winner).toBe(0);
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `pnpm test tests/sim/matchSim.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Write `src/sim/matchSim.ts`**

```ts
import type { Intent, SimState, TeamId, FighterSnapshot, BubbleSnapshot, BrideSnapshot } from './types';
import type { MatchConfig, AbilityDefs } from './config';
import type { ArenaModel } from './arena';
import { Fighter } from './fighter';
import { Bubble } from './bubble';
import { Bride } from './bride';
import { moveFighter } from './movement';
import { resolveBasicAttack, resolveSkill } from './combat';
import { explode } from './explosion';
import { tryBrideInteract, carryFollow, dropCarrier } from './brideLogic';

export class MatchSim {
  cfg: MatchConfig;
  arena: ArenaModel;
  abilities: AbilityDefs;
  fighters: Fighter[] = [];
  bubbles: Bubble[] = [];
  brides: Bride[] = [];
  score: [number, number] = [0, 0];
  matchTime = 0;
  winner: TeamId | null = null;
  private nextFighterId = 1;
  private nextBubbleId = 1;
  private nextBrideId = 1;
  private brideTimers: [number, number] = [0, 0];

  constructor(cfg: MatchConfig, arena: ArenaModel, abilities: AbilityDefs) {
    this.cfg = cfg;
    this.arena = arena;
    this.abilities = abilities;
  }

  addFighter(team: TeamId, isBot: boolean): Fighter {
    const f = new Fighter(this.nextFighterId++, team, this.arena.spawnZone[team], this.cfg.fighterHp, isBot);
    this.fighters.push(f);
    return f;
  }

  /** TEST HELPER: spawn a bride for a team at a position. */
  spawnBrideForTest(team: TeamId, pos: { x: number; y: number }): Bride {
    const b = new Bride(this.nextBrideId++, { ...pos }, team);
    this.brides.push(b);
    return b;
  }

  /** Player-driven bride interaction (walk-over grab/score). */
  requestBrideInteract(fighterId: number): void {
    const f = this.fighters.find((x) => x.id === fighterId);
    if (f) {
      const r = tryBrideInteract(f, this.brides, this.arena, this.cfg);
      if (r.scored) this.score[f.team] += 1;
    }
    this.checkWin();
  }

  private spawnBrideFor(team: TeamId): void {
    const z = this.arena.brideZone[team];
    this.brides.push(new Bride(this.nextBrideId++, { x: z.x + z.w / 2, y: z.y + z.h / 2 }, team));
  }

  private checkWin(): void {
    if (this.winner !== null) return;
    if (this.score[0] >= this.cfg.winBrides) this.winner = 0;
    else if (this.score[1] >= this.cfg.winBrides) this.winner = 1;
    else if (this.matchTime >= this.cfg.matchTimeLimit) {
      this.winner = this.score[0] === this.score[1] ? null : this.score[0] > this.score[1] ? 0 : 1;
    }
  }

  /** Advance the simulation by one fixed step. intents[i] aligns with fighters[i]. */
  tick(dt: number, intents: Intent[]): void {
    if (this.winner !== null) return;
    this.matchTime += dt;

    for (const team of [0, 1] as TeamId[]) {
      this.brideTimers[team] -= dt;
      if (this.brideTimers[team] <= 0) {
        this.spawnBrideFor(team);
        this.brideTimers[team] = this.cfg.brideSpawnInterval;
      }
    }

    for (let i = 0; i < this.fighters.length; i++) {
      const f = this.fighters[i];
      const intent = intents[i] ?? { move: { x: 0, y: 0 }, dodge: false, basicAttack: false, skill: false, placeBubble: false };

      if (!f.alive) {
        if (f.carriedBrideId !== null) dropCarrier(f, this.brides);
        f.tickTimers(dt);
        continue;
      }

      if (intent.placeBubble && f.bubbleCd <= 0) {
        const active = this.bubbles.filter((b) => b.owner === f.id && !b.exploded).length;
        if (active < this.cfg.bubbleMaxConcurrent) {
          this.bubbles.push(new Bubble(this.nextBubbleId++, { ...f.pos }, f.id, this.cfg.bubbleFuse));
          f.bubbleCd = this.cfg.bubbleCd;
        }
      }
      if (intent.basicAttack) resolveBasicAttack(f, this.fighters, this.abilities);
      if (intent.skill) resolveSkill(f, this.fighters, this.abilities);

      moveFighter(f, intent, dt, this.cfg, this.arena);

      const r = tryBrideInteract(f, this.brides, this.arena, this.cfg);
      if (r.scored) this.score[f.team] += 1;

      f.tickTimers(dt);
    }

    carryFollow(this.brides, this.fighters);

    const toExplode: Bubble[] = [];
    for (const b of this.bubbles) if (b.tick(dt)) toExplode.push(b);
    for (const b of toExplode) explode(b, this.bubbles, this.fighters, this.cfg);

    for (const f of this.fighters) {
      if (!f.alive && f.carriedBrideId !== null) dropCarrier(f, this.brides);
    }
    for (const f of this.fighters) {
      if (f.state === 'dead' && f.stateTimer === 0) {
        f.startRespawn(this.arena.spawnZone[f.team], this.cfg.respawnTime, this.cfg.fighterHp);
      }
    }
    this.bubbles = this.bubbles.filter((b) => !b.exploded);

    this.checkWin();
  }

  snapshot(): SimState {
    const fighters: FighterSnapshot[] = this.fighters.map((f) => ({
      id: f.id, team: f.team, pos: { ...f.pos }, facing: f.facing, hp: f.hp, state: f.state, isBot: f.isBot
    }));
    const bubbles: BubbleSnapshot[] = this.bubbles.map((b) => ({
      id: b.id, pos: { ...b.pos }, owner: b.owner, fuse: b.fuse
    }));
    const brides: BrideSnapshot[] = this.brides
      .filter((b) => b.state !== 'scored')
      .map((b) => ({ id: b.id, pos: { ...b.pos }, state: b.state, carrier: b.carrier, team: b.team }));
    return { fighters, bubbles, brides, score: [...this.score] as [number, number], matchTime: this.matchTime, winner: this.winner };
  }
}
```

- [ ] **Step 4: Write `src/sim/index.ts`**

```ts
export * from './types';
export * from './config';
export * from './geom';
export * from './fighter';
export * from './bubble';
export * from './bride';
export * from './arena';
export * from './movement';
export * from './combat';
export * from './explosion';
export * from './brideLogic';
export * from './matchSim';
export * from './botBrain';
```

- [ ] **Step 5: Run to verify it passes**

Run: `pnpm test tests/sim/matchSim.test.ts`
Expected: `3 passed`. (The win test's `{x:3,y:19}` sits inside `brideZone[0] = {x:1,y:18,w:4,h:4}`.)

- [ ] **Step 6: Commit**

```bash
git add src/sim/matchSim.ts src/sim/index.ts tests/sim/matchSim.test.ts
git commit -m "feat(sim): add MatchSim orchestrator (tick lifecycle)"
```

---

## Task 11: Bot Brain

**Files:**
- Create: `src/sim/botBrain.ts`, `tests/sim/botBrain.test.ts`
- Consumes: `types.ts`, `config.ts`, `geom.ts`

**Interfaces:**
- Produces: `decideBotIntent(state: SimState, bot: FighterSnapshot, cfg: MatchConfig): Intent`.

- [ ] **Step 1: Write failing test `tests/sim/botBrain.test.ts`**

```ts
import { describe, it, expect } from 'vitest';
import { decideBotIntent } from '../../src/sim/botBrain';
import { defaultConfig } from '../../src/sim/config';
import type { SimState, FighterSnapshot, BrideSnapshot } from '../../src/sim/types';

const mkState = (fighters: FighterSnapshot[], brides: BrideSnapshot[]): SimState => ({
  fighters, bubbles: [], brides, score: [0, 0], matchTime: 0, winner: null
});

describe('botBrain', () => {
  it('moves toward the nearest enemy bride when not carrying', () => {
    const bot: FighterSnapshot = { id: 1, team: 0, pos: { x: 20, y: 20 }, facing: 0, hp: 100, state: 'alive', isBot: true };
    const brides: BrideSnapshot[] = [{ id: 0, pos: { x: 35, y: 20 }, state: 'grabbable', carrier: null, team: 1 }];
    const intent = decideBotIntent(mkState([bot], brides), bot, defaultConfig);
    expect(intent.move.x).toBeGreaterThan(0);
  });
  it('produces a normalized move vector', () => {
    const bot: FighterSnapshot = { id: 1, team: 0, pos: { x: 20, y: 20 }, facing: 0, hp: 100, state: 'alive', isBot: true };
    const brides: BrideSnapshot[] = [{ id: 0, pos: { x: 30, y: 30 }, state: 'grabbable', carrier: null, team: 1 }];
    const intent = decideBotIntent(mkState([bot], brides), bot, defaultConfig);
    expect(Math.hypot(intent.move.x, intent.move.y)).toBeCloseTo(1, 1);
  });
  it('idle intent when dead', () => {
    const bot: FighterSnapshot = { id: 1, team: 0, pos: { x: 20, y: 20 }, facing: 0, hp: 0, state: 'dead', isBot: true };
    const intent = decideBotIntent(mkState([bot], []), bot, defaultConfig);
    expect(intent.move).toEqual({ x: 0, y: 0 });
  });
});
```

- [ ] **Step 2: Run to verify it fails**

Run: `pnpm test tests/sim/botBrain.test.ts`
Expected: FAIL — module not found.

- [ ] **Step 3: Write `src/sim/botBrain.ts`**

```ts
import type { SimState, Intent, FighterSnapshot, BrideSnapshot } from './types';
import type { MatchConfig } from './config';
import { dist, sub, normalize } from './geom';

const idle = (): Intent => ({ move: { x: 0, y: 0 }, dodge: false, basicAttack: false, skill: false, placeBubble: false });

export function decideBotIntent(state: SimState, bot: FighterSnapshot, cfg: MatchConfig): Intent {
  const intent = idle();
  if (bot.state !== 'alive') return intent;

  const carrying = state.brides.find((b) => b.carrier === bot.id);
  let target: { x: number; y: number } | null = null;

  if (carrying) {
    target = bot.team === 0 ? { x: 3, y: 20 } : { x: 37, y: 20 }; // run home
  } else {
    const candidates = state.brides.filter((b) => b.team !== bot.team && (b.state === 'grabbable' || b.state === 'dropped'));
    let best: BrideSnapshot | null = null;
    let bestD = Infinity;
    for (const b of candidates) {
      const d = dist(bot.pos, b.pos);
      if (d < bestD) { bestD = d; best = b; }
    }
    if (best) target = best.pos;
  }

  if (target) intent.move = normalize(sub(target, bot.pos));

  const enemy = state.fighters.find((f) => f.team !== bot.team && f.state === 'alive' && dist(bot.pos, f.pos) < 3);
  if (enemy) intent.basicAttack = true;
  if (enemy && dist(bot.pos, enemy.pos) < 2.5 && Math.random() < 0.02) intent.placeBubble = true;

  return intent;
}
```

> Note: `Math.random()` bubble jitter is acceptable for SP-A. For SP-B determinism, replace with a seeded RNG. The bot reads only `SimState`, staying decoupled from `MatchSim` internals. `cfg` is accepted for future tuning (range thresholds) even if lightly used now.

- [ ] **Step 4: Run to verify it passes**

Run: `pnpm test tests/sim/botBrain.test.ts`
Expected: `3 passed`.

- [ ] **Step 5: Run the full suite**

Run: `pnpm test`
Expected: all suites pass (sanity + config + geom + entities + arena + movement + combat + explosion + brideLogic + matchSim + botBrain).

- [ ] **Step 6: Commit**

```bash
git add src/sim/botBrain.ts src/sim/index.ts tests/sim/botBrain.test.ts
git commit -m "feat(sim): add bot AI intent producer"
```

---

## Self-Review

**1. Spec coverage** (against `docs/superpowers/specs/2026-06-29-caojing-3d-action-design.md`):
- §2 Architecture (sim/render split, sim authoritative, fixed-tick, knockdown-as-state, simple TS geometry, no Havok) → Tasks 2–10. ✅
- §3 Components — Sim layer (`MatchSim`, `Fighter`, `Bubble`, `Bride`, `ArenaModel`, `explosion`, `combat`, `movement`, `brideLogic`, `botBrain`, config/abilityDefs, Intent) → Tasks 2–11. ✅ The spec's `intent.ts` is realized as the `Intent` type inside `types.ts` (DRY — no separate file). Presentation components (`GameRenderer`, `hud`) belong to Plan 2.
- §3.1 key interface `MatchSim.tick(dt, intents) → SimState` → Task 10. ✅
- §4.1 accumulator app loop → the `tick(dt)` is here (Task 10); the rAF accumulator wrapper is Plan 2 (wiring).
- §4.2 lifecycle (spawn / bride-spawn / respawn / win) → Task 10. ✅
- §4.3 bride mechanic (enemy-zone grab, carry slowdown, home-zone score, drop on down/death) → Task 6 (slowdown), Task 9 (grab/score/drop), Task 10 (drop-on-explode, respawn). ✅
- §5.1 default values → Task 2 `defaultConfig`/`defaultAbilities` (verbatim). ✅
- §5.2 testing (per-module Vitest unit tests + headless integration) → every task is TDD; the matchSim test is the headless integration. ✅
- §5.3 edge cases (OOB clamp, bubble-on-cd ignore, bot stuck fallback) → Task 6 (clamp), Task 10 (bubble cd), Task 11 (always moves toward a target). Sim-tick error isolation is a Plan 2 wiring concern (wrap `tick` in try/catch in the app loop). ✅
- Gaps: none for the sim core. Presentation / wiring / HUD are Plan 2 (out of scope here by design).

**2. Placeholder scan:** No TBD/TODO/“add error handling”/“similar to Task N”. All steps contain real code. ✅

**3. Type consistency:**
- `Vec2 = {x,y}` consistent throughout. `Intent` fields (`move, dodge, basicAttack, skill, placeBubble`) identical in types, movement, combat, matchSim, botBrain. ✅
- `MatchConfig` field names (`moveSpeed, dodgeSpeed, bubbleRadius, knockdownDuration, brideCarrySlowdown, grabRadius, winBrides, respawnTime, brideSpawnInterval`) match across config, movement, explosion, brideLogic, matchSim. ✅
- `AbilityDefs` (`basic.{range,arc,damage,cd}`, `skill.{range,damage,knockback,cd}`) match across config and combat. ✅
- `Fighter` API (`takeDamage, startDown, startRespawn, tickTimers, alive, carriedBrideId`, cooldown fields) consistent across fighter, movement, combat, explosion, brideLogic, matchSim. ✅
- `Bride` API (`grab, follow, dropAt, score, isGrabbable, carrier, state, team`) consistent across bride, brideLogic, matchSim. ✅

No issues. Plan is internally consistent and covers the sim-core scope of the spec.

---

## Execution Handoff

Plan complete and saved to `docs/superpowers/plans/2026-06-29-sp-a-sim-core.md`. It produces a fully-tested, headless-runnable sim core. Plan 2 (Babylon presentation + SvelteKit wiring) builds on top of this later.

**Two execution options:**

1. **Subagent-Driven (recommended)** — I dispatch a fresh subagent per task, review between tasks, fast iteration.
2. **Inline Execution** — Execute tasks in this session using executing-plans, batch execution with checkpoints.

**Which approach?**

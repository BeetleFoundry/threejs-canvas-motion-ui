# Interactive WebGL Canvas Scenes, Three.js Shaders & 60fps UI Motion

Interactive WebGL Canvas Scenes, Three.js Shaders & 60fps UI Motion — curated by Beetle Foundry (@BeetleFoundry) covering threejs-kit, threejs, canvas, animation.

- **Repository**: `BeetleFoundry/threejs-canvas-motion-ui`
- **Skills**: 11 domain-native Agent Skills
- **Stacks**: CSS / Compositor-Only Keyframes, @property Tokens & Scroll View Timelines (1), Cursor MDC / Glob-Scoped Agent Rules, Monorepo Boundaries & Verification Contracts (1), GLSL 450 / HLSL Physically Based Rendering (Cook-Torrance GGX & Specular AA) (1), GLSL ES 3.00 / WebGL2 Instanced Draw Calls, UBOs & Context-Loss Recovery (1), HTML5 2D Canvas / HiDPI DPR Scaling, `ResizeObserver`, `requestAnimationFrame` & `Path2D` (1), Modern CSS / `@layer` Cascade Control, `@container` Queries, OKLCH Tokens & Logical Properties (1), Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing (1), TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets (1), TypeScript / Cloudflare Workers, Durable Object Limiters, Cache API & WaitUntil (1), TypeScript / Three.js InstancedMesh, Bounded DPR, ACES Tone Mapping & GPU Disposal (1), TypeScript / Three.js r170, InstancedMesh Batching, ACESFilmic Color & GPU Disposal (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add BeetleFoundry/threejs-canvas-motion-ui
```

List available skills or install specific skills selectively:

```bash
npx skills add BeetleFoundry/threejs-canvas-motion-ui --list
npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill threejs-kit
npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill threejs-kit --skill threejs
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`threejs-kit`](./skills/threejs-kit/SKILL.md) | Three.js Kit | 3D Web Graphics & WebGL/WebGPU | TypeScript / Three.js InstancedMesh, Bounded DPR, ACES Tone Mapping & GPU Disposal | [`check-threejs-kit.mjs`](./skills/threejs-kit/scripts/check-threejs-kit.mjs) | `npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill threejs-kit` |
| 2 | [`threejs`](./skills/threejs/SKILL.md) | Three.js | Browser 3D Graphics | TypeScript / Three.js r170, InstancedMesh Batching, ACESFilmic Color & GPU Disposal | [`check-threejs.mjs`](./skills/threejs/scripts/check-threejs.mjs) | `npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill threejs` |
| 3 | [`canvas`](./skills/canvas/SKILL.md) | Canvas | Browser UI & Canvas | HTML5 2D Canvas / HiDPI DPR Scaling, `ResizeObserver`, `requestAnimationFrame` & `Path2D` | [`check-canvas.mjs`](./skills/canvas/scripts/check-canvas.mjs) | `npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill canvas` |
| 4 | [`animation`](./skills/animation/SKILL.md) | Animation | Motion And Animation | CSS / Compositor-Only Keyframes, @property Tokens & Scroll View Timelines | [`check-animation.mjs`](./skills/animation/scripts/check-animation.mjs) | `npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill animation` |
| 5 | [`webgl`](./skills/webgl/SKILL.md) | WebGL | Web 3d And Shaders | GLSL ES 3.00 / WebGL2 Instanced Draw Calls, UBOs & Context-Loss Recovery | [`check-webgl.mjs`](./skills/webgl/scripts/check-webgl.mjs) | `npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill webgl` |
| 6 | [`shaders`](./skills/shaders/SKILL.md) | Shaders | Web 3d And Shaders | GLSL 450 / HLSL Physically Based Rendering (Cook-Torrance GGX & Specular AA) | [`check-shaders.mjs`](./skills/shaders/scripts/check-shaders.mjs) | `npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill shaders` |
| 7 | [`css`](./skills/css/SKILL.md) | CSS | Core Web Languages | Modern CSS / `@layer` Cascade Control, `@container` Queries, OKLCH Tokens & Logical Properties | [`check-css.mjs`](./skills/css/scripts/check-css.mjs) | `npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill css` |
| 8 | [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | AI Video Gen Kit | AI Video Generation | Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill ai-video-gen-kit` |
| 9 | [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Claude Agent Kit | AI Agents & Tool Use | TypeScript / Anthropic Messages API, Bounded Tool Loop, Prompt Caching & Budgets | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill claude-agent-kit` |
| 10 | [`cloudflare-edge-kit`](./skills/cloudflare-edge-kit/SKILL.md) | Cloudflare Edge Kit | Edge Computing & Serverless | TypeScript / Cloudflare Workers, Durable Object Limiters, Cache API & WaitUntil | [`check-cloudflare-edge-kit.mjs`](./skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs) | `npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill cloudflare-edge-kit` |
| 11 | [`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md) | Cursor Rules Hub | AI Coding Workflows & Rules | Cursor MDC / Glob-Scoped Agent Rules, Monorepo Boundaries & Verification Contracts | [`check-cursor-rules-hub.mjs`](./skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs) | `npx skills add BeetleFoundry/threejs-canvas-motion-ui --skill cursor-rules-hub` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`threejs-kit`](./skills/threejs-kit/SKILL.md) | Production Three.js 3D graphics kit implementing batched `InstancedMesh` rendering, clamped pixel-ratio sizing, `ACESFilmicToneMapping` + `SRGBColorSpace` color management, and leak-free GPU `.dispose()` teardown. | [Architecture](./skills/threejs-kit/references/architecture-rules.md) · [Checklist](./skills/threejs-kit/references/verification-checklist.md) |
| [`threejs`](./skills/threejs/SKILL.md) | Production Three.js 3D viewport engineering covering `InstancedMesh` draw-call collapsing, `ACESFilmicToneMapping` color management, DPR clamping, and deterministic GPU memory disposal. | [Architecture](./skills/threejs/references/architecture-rules.md) · [Checklist](./skills/threejs/references/verification-checklist.md) |
| [`canvas`](./skills/canvas/SKILL.md) | Production HTML5 2D Canvas rendering covering crisp `devicePixelRatio` backing-store sizing, `ResizeObserver` layout sync, clamped `requestAnimationFrame` loops, `Path2D` caching, and accessible fallbacks. | [Architecture](./skills/canvas/references/architecture-rules.md) · [Checklist](./skills/canvas/references/verification-checklist.md) |
| [`animation`](./skills/animation/SKILL.md) | Production UI and motion-graphics animation engineering enforcing compositor-only `transform`/`opacity` keyframes, physics-calibrated `linear()` spring curves, scroll-driven timelines, and reduced-motion accessibility. | [Architecture](./skills/animation/references/architecture-rules.md) · [Checklist](./skills/animation/references/verification-checklist.md) |
| [`webgl`](./skills/webgl/SKILL.md) | Production WebGL2 and GLSL ES 3.00 rendering patterns covering `std140` Uniform Buffer Objects, hardware instancing via VAOs, linear-to-sRGB pipelines, and `webglcontextlost` resource recovery. | [Architecture](./skills/webgl/references/architecture-rules.md) · [Checklist](./skills/webgl/references/verification-checklist.md) |
| [`shaders`](./skills/shaders/SKILL.md) | Production GPU fragment shader authoring in GLSL/HLSL covering energy-conserving Cook-Torrance GGX BRDFs, `dFdx`/`dFdy` geometric specular anti-aliasing, NaN-safe denominators, and low-divergence math. | [Architecture](./skills/shaders/references/architecture-rules.md) · [Checklist](./skills/shaders/references/verification-checklist.md) |
| [`css`](./skills/css/SKILL.md) | Production modern CSS architecture using explicit `@layer` cascade ordering, semantic OKLCH design tokens, `@container` responsive components, logical spacing properties, and reduced-motion accessibility guards. | [Architecture](./skills/css/references/architecture-rules.md) · [Checklist](./skills/css/references/verification-checklist.md) |
| [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V adapters with pinned seeds, VRAM isolation, and atomic FFmpeg concat mastering. | [Architecture](./skills/ai-video-gen-kit/references/architecture-rules.md) · [Checklist](./skills/ai-video-gen-kit/references/verification-checklist.md) |
| [`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md) | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral prompt caching, strict tool allowlists, and token/iteration circuit breakers. | [Architecture](./skills/claude-agent-kit/references/architecture-rules.md) · [Checklist](./skills/claude-agent-kit/references/verification-checklist.md) |
| [`cloudflare-edge-kit`](./skills/cloudflare-edge-kit/SKILL.md) | Production Cloudflare Workers edge kit combining Web Crypto HMAC request verification, Durable Object strongly consistent rate limiting, Cache API edge caching, and non-blocking `ctx.waitUntil` telemetry. | [Architecture](./skills/cloudflare-edge-kit/references/architecture-rules.md) · [Checklist](./skills/cloudflare-edge-kit/references/verification-checklist.md) |
| [`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md) | Production Cursor `.cursor/rules/*.mdc` authoring hub covering tight glob scoping, zero-bloat context budgets, enforceable architectural invariants, and deterministic post-edit verification gates. | [Architecture](./skills/cursor-rules-hub/references/architecture-rules.md) · [Checklist](./skills/cursor-rules-hub/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
threejs-canvas-motion-ui/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── threejs-kit/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-threejs-kit.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/threejs-kit/scripts/check-threejs-kit.mjs
node skills/threejs-kit/scripts/check-threejs-kit.mjs --json --cwd .
node skills/threejs-kit/scripts/check-threejs-kit.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Beetle Foundry. See [LICENSE](./LICENSE).

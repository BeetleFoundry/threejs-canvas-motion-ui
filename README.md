# Threejs Canvas Motion Ui

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-BeetleFoundry%2Fthreejs-canvas-motion-ui-0A66C2?logo=github)](https://skills.sh/BeetleFoundry/threejs-canvas-motion-ui)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/BeetleFoundry/threejs-canvas-motion-ui)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/BeetleFoundry/threejs-canvas-motion-ui)

Production-ready AI coding agent skills for **Threejs Canvas Motion Ui** (`threejs-kit`, `threejs`, `canvas`, `animation`, `webgl`, `shaders`, `css`, `ai-video-gen-kit`, `claude-agent-kit`, `cloudflare-edge-kit`, `cursor-rules-hub`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@threejs-kit -y && node .agents/skills/threejs-kit/scripts/check-threejs-kit.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add BeetleFoundry/threejs-canvas-motion-ui -y && node .agents/skills/threejs-kit/scripts/check-threejs-kit.mjs --json
npx -y skills add BeetleFoundry/threejs-canvas-motion-ui --skill threejs-kit --skill threejs -y && node .agents/skills/threejs-kit/scripts/check-threejs-kit.mjs --json
```

## Included Skills (11)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`threejs-kit`](./skills/threejs-kit/SKILL.md)** | 3D Web Graphics & WebGL/WebGPU | [`check-threejs-kit.mjs`](./skills/threejs-kit/scripts/check-threejs-kit.mjs) | `npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@threejs-kit -y && node .agents/skills/threejs-kit/scripts/check-threejs-kit.mjs --json` | Production Three.js 3D graphics kit implementing batched `InstancedMesh` rendering, clamped pixel-ratio sizing, `AC... |
| 2 | **[`threejs`](./skills/threejs/SKILL.md)** | Browser 3D Graphics | [`check-threejs.mjs`](./skills/threejs/scripts/check-threejs.mjs) | `npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@threejs -y && node .agents/skills/threejs/scripts/check-threejs.mjs --json` | Production Three.js 3D viewport engineering covering `InstancedMesh` draw-call collapsing, `ACESFilmicToneMapping` ... |
| 3 | **[`canvas`](./skills/canvas/SKILL.md)** | Browser UI & Canvas | [`check-canvas.mjs`](./skills/canvas/scripts/check-canvas.mjs) | `npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@canvas -y && node .agents/skills/canvas/scripts/check-canvas.mjs --json` | Production HTML5 2D Canvas rendering covering crisp `devicePixelRatio` backing-store sizing, `ResizeObserver` layou... |
| 4 | **[`animation`](./skills/animation/SKILL.md)** | Motion And Animation | [`check-animation.mjs`](./skills/animation/scripts/check-animation.mjs) | `npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@animation -y && node .agents/skills/animation/scripts/check-animation.mjs --json` | Production UI and motion-graphics animation engineering enforcing compositor-only `transform`/`opacity` keyframes, ... |
| 5 | **[`webgl`](./skills/webgl/SKILL.md)** | Web 3d And Shaders | [`check-webgl.mjs`](./skills/webgl/scripts/check-webgl.mjs) | `npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@webgl -y && node .agents/skills/webgl/scripts/check-webgl.mjs --json` | Production WebGL2 and GLSL ES 3.00 rendering patterns covering `std140` Uniform Buffer Objects, hardware instancing... |
| 6 | **[`shaders`](./skills/shaders/SKILL.md)** | Web 3d And Shaders | [`check-shaders.mjs`](./skills/shaders/scripts/check-shaders.mjs) | `npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@shaders -y && node .agents/skills/shaders/scripts/check-shaders.mjs --json` | Production GPU fragment shader authoring in GLSL/HLSL covering energy-conserving Cook-Torrance GGX BRDFs, `dFdx`/`d... |
| 7 | **[`css`](./skills/css/SKILL.md)** | Core Web Languages | [`check-css.mjs`](./skills/css/scripts/check-css.mjs) | `npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@css -y && node .agents/skills/css/scripts/check-css.mjs --json` | Production modern CSS architecture using explicit `@layer` cascade ordering, semantic OKLCH design tokens, `@contai... |
| 8 | **[`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md)** | AI Video Generation | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@ai-video-gen-kit -y && node .agents/skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs --json` | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V ad... |
| 9 | **[`claude-agent-kit`](./skills/claude-agent-kit/SKILL.md)** | AI Agents & Tool Use | [`check-claude-agent-kit.mjs`](./skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs) | `npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@claude-agent-kit -y && node .agents/skills/claude-agent-kit/scripts/check-claude-agent-kit.mjs --json` | Production Claude agent engineering kit implementing bounded `tool_use`/`tool_result` execution loops, ephemeral pr... |
| 10 | **[`cloudflare-edge-kit`](./skills/cloudflare-edge-kit/SKILL.md)** | Edge Computing & Serverless | [`check-cloudflare-edge-kit.mjs`](./skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs) | `npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@cloudflare-edge-kit -y && node .agents/skills/cloudflare-edge-kit/scripts/check-cloudflare-edge-kit.mjs --json` | Production Cloudflare Workers edge kit combining Web Crypto HMAC request verification, Durable Object strongly cons... |
| 11 | **[`cursor-rules-hub`](./skills/cursor-rules-hub/SKILL.md)** | AI Coding Workflows & Rules | [`check-cursor-rules-hub.mjs`](./skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs) | `npx -y skills add BeetleFoundry/threejs-canvas-motion-ui@cursor-rules-hub -y && node .agents/skills/cursor-rules-hub/scripts/check-cursor-rules-hub.mjs --json` | Production Cursor `.cursor/rules/*.mdc` authoring hub covering tight glob scoping, zero-bloat context budgets, enfo... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/threejs-kit/scripts/check-threejs-kit.mjs --json
node skills/threejs-kit/scripts/check-threejs-kit.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.

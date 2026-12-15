# GOAL: Desktop GUI for video-upscaler-cli (Electron + React, v1)

> **Status:** ready for execution
> **Written:** 2026-12-15 (goal-writer)
> **Pair with:** `goal-met` for independent completion audit
> **Decision (user-confirmed):** Electron + React, **separate project** in `Dev/electron/`, Python sidecar process bridging to the `video_upscaler` library.

---

## Goal: Desktop GUI for video-upscaler-cli — Electron + React vertical slice (v1)

### Objective

Ship a runnable, tested desktop application at `Dev/electron/video-upscaler-gui/` (Electron + React + TypeScript, modern dark UI) that drives the existing `video_upscaler` Python library through a JSON-over-stdio sidecar to probe a video, configure an upscale, execute it with live progress and cancel, and surface the result.

### Context

- `video-upscaler-cli` (v0.1.4, this repo) is a stable, zero-dependency Python library + CLI: `Upscaler`, `UpscaleConfig`, `VideoProbe`, `ResolutionCalculator`, and `BaseEngine.upscale(input, output, progress_callback)` already expose everything a UI needs except cancellation.
- User request: *"build desktop ui for this application, with modern design"*. Tech decision confirmed by user: **Electron + React in `Dev/electron/`** (new project per `Dev/rules.md` category conventions), with a **Python sidecar** talking to the library in-process.
- Constraints: Dev pillar rules — pnpm, TDD (no production code without failing test first), vertical slices, conventional commits, `CONTEXT.md` mandatory, dev-notes for governance docs. The Python library must stay free of GUI-related runtime dependencies; all JS/Node deps live in the new repo.
- Environment: Node v24.24.0, pnpm 11.5.1, Python 3.12 venv at `Dev/cli/video-upscaler-cli/.venv` (with `video_upscaler` importable), ffmpeg 6.1.1, `xvfb-run` available for headless E2E.

### Fixed Architecture Decisions

1. **New repo:** `Dev/electron/video-upscaler-gui/` — own git repo, kebab-case, UPPERCASE root files, `src/` camelCase internals.
2. **Stack:** Electron (latest stable, pinned) + `electron-vite` + React + TypeScript (`strict`) + Tailwind CSS (v4, CSS-first config) + ESLint 9 flat config + vitest + React Testing Library + Playwright (`_electron` launcher) for smoke E2E. pnpm workspaces not required — single package.
3. **Sidecar:** `sidecar/main.py` in the GUI repo — newline-delimited JSON over stdio. Imports `video_upscaler` from a Python interpreter provided at launch (dev default: `../../cli/video-upscaler-cli/.venv/bin/python`, overridable via `SIDECAR_PYTHON` env var). If the library is not importable, sidecar emits an error event with an actionable message and exits — no silent fallback, no CLI stdout scraping.
4. **Process model:** Electron main process spawns and supervises the sidecar (respawn on unexpected exit, request/response correlation IDs, event stream routing, cancel fan-out). Renderer ⇄ main over typed IPC via `contextBridge`. Renderer never touches the sidecar directly.

5. **Contract:** `src/shared/protocol.ts` (TS types) and the sidecar's method table describe the same JSON protocol; protocol is the single source of truth:

   ```
   → {"id":"1","method":"ping"}
   ← {"id":"1","ok":true,"result":{"libraryVersion":"0.1.4"}}
   → {"id":"2","method":"probe","params":{"path":"..."}}
   ← {"id":"2","ok":true,"result":{VideoInfo: width,height,duration,fps,codec,pix_fmt,audio_codec,...}}
   ← {"id":"2","ok":false,"error":{"type":"ProbeError","message":"..."}}
   → {"id":"3","method":"calculate","params":{"path":"...","config":{UpscaleConfig fields}}}
   ← {"id":"3","ok":true,"result":{"width":1280,"height":720,"scaledWidth":...,"scaledHeight":...}}
   → {"id":"4","method":"upscale","params":{"jobId":"j1","input":"...","output":"...","config":{...}}}
   ← {"event":"progress","jobId":"j1","percent":42.5,"message":"time=00:00:05.20"}
   ← {"event":"complete","jobId":"j1","result":{"outputPath":"...","width":...,"height":...,"duration":...}}
   ← {"event":"error","jobId":"j1","error":{"type":"UpscaleError|UpscaleCancelledError|...","message":"..."}}
   → {"id":"5","method":"cancel","params":{"jobId":"j1"}}
   ```

6. **Modern design baseline (binary-checkable):** dark theme by default (design tokens as CSS custom properties, single accent color), 8px spacing grid, Inter (or system-UI fallback) font, one primary action per view, visible focus states. Implemented with Tailwind utilities + tokens — no CSS framework soup.
7. **Library change (scoped, additive, in the CLI repo):** add optional `should_cancel: Optional[Callable[[], bool]]` parameter to `BaseEngine.upscale` / `FFmpegPrecisionEngine.upscale`; checked per stderr line; on cancel → terminate/kill ffmpeg child and raise new `UpscaleCancelledError` (subclass of `UpscaleError`). TDD'd in `tests/`, separate conventional commit, no breaking API change, no new runtime deps.

### Deliverables

**Phase 1 — Scaffold & contract**
- [ ] New repo `Dev/electron/video-upscaler-gui/` initialized: `package.json` (pnpm), `electron-vite` config, strict `tsconfig.json`, ESLint flat config (0-warnings policy), Tailwind, vitest config, `.gitignore`
- [ ] `src/shared/protocol.ts` — typed request/response/event union (contract above)
- [ ] `CONTEXT.md` at new repo root (domain terms: Sidecar, Job, Source, Target, UpscaleConfig mapping)

**Phase 2 — Python sidecar (TDD)**
- [ ] `sidecar/main.py` + protocol handler implementing `ping | probe | calculate | upscale | cancel` and `progress | complete | error` events per contract
- [ ] `sidecar/tests/` pytest suite: framing (one JSON per line), each method (probe/calculate against library), progress event emission (synthetic video), cancel path, library-missing error path
- [ ] CLI-side: additive `should_cancel` + `UpscaleCancelledError` in `video-upscaler-cli` with pytest coverage (separate commit in this repo)

**Phase 3 — Electron main + preload (TDD)**
- [ ] `src/main/sidecar.ts` — spawn/supervise, correlation IDs, event routing, cancel, crash → typed error to renderer
- [ ] `src/main/ipc.ts` — `ipcMain` handlers bridging renderer requests to sidecar
- [ ] `src/preload/index.ts` — typed `contextBridge` API (invoke + progress event subscription)
- [ ] vitest coverage for sidecar manager (fake child process: happy path, crash, cancel, out-of-order responses)

**Phase 4 — Renderer UI (modern dark design, TDD)**
- [ ] `src/renderer/` React app with components: `FilePicker` (+ stretch: drag & drop), `SourceCard` (resolution, fps, duration, codec from probe), `SettingsPanel` (preset, fit, quality, denoise, sharpen, deband, scale, custom W/H, DCI, output path — 1:1 mapping to `UpscaleConfig`), `ResolutionPreview` (live target size via `calculate`), `ProgressBar` (percent + cancel button), `ResultCard` (output path + reveal-in-folder via `shell.showItemInFolder`), `ErrorBanner` (typed errors incl. `LowResolutionError` hint)
- [ ] Component tests (React Testing Library): settings→config mapping, preview update, progress rendering, error rendering, cancel click wiring

**Phase 5 — E2E, docs, gates**
- [ ] `tests/e2e/smoke.spec.ts` (Playwright `_electron`, run under `xvfb-run`): generates synthetic 640×360 clip via `ffmpeg -f lavfi testsrc`, drives the real UI: pick file → verify probe card → run 720p upscale → progress reaches ≥ 90% → completion → `ffprobe` output = 1280×720
- [ ] `README.md` in new repo: prerequisites, setup, `SIDECAR_PYTHON`, dev/run/test/build commands
- [ ] Copy of this goal at `Dev/electron/video-upscaler-gui/dev-notes/GOAL.md`
- [ ] Conventional commits throughout; feature branch `feat/desktop-ui` in the new repo

### Definition of Done

- [ ] `pnpm lint` → 0 errors, 0 warnings
- [ ] `pnpm type-check` (`tsc --noEmit`) → 0 errors
- [ ] `pnpm test` (vitest) → all pass, sidecar manager and components covered
- [ ] `pytest sidecar/tests` (with library importable) → all pass
- [ ] CLI repo: `pytest tests/` → all pass including new cancellation tests
- [ ] `pnpm build` → production build succeeds without errors
- [ ] `xvfb-run --auto-servernum pnpm test:e2e` → smoke test passes end-to-end (output probed at 1280×720)
- [ ] `pnpm dev` (or xvfb) launches the window with the dark theme; all Phase 4 components present
- [ ] All deliverables exist and all Verification Steps have been executed

### Verification Steps

1. `cd /home/dimona/Dream-Pixels-Forge/Dev/electron/video-upscaler-gui && pnpm install`
2. `pnpm lint && pnpm type-check && pnpm test` — zero failures/warnings
3. `SIDECAR_PYTHON=/home/dimona/Dream-Pixels-Forge/Dev/cli/video-upscaler-cli/.venv/bin/python python -m pytest sidecar/tests -v` — all pass
4. In CLI repo: `.venv/bin/python -m pytest tests -v` — all pass (incl. cancellation)
5. `pnpm build` — exits 0
6. `xvfb-run --auto-servernum pnpm test:e2e` — exits 0; then `ffprobe` the E2E output file → `1280x720`
7. `xvfb-run pnpm dev` — window opens, dark theme visible, probe a file, settings render
8. Final: run the Goal Completion Check (below) and hand to `goal-met` for independent audit

### Anti-Drift Rules

- **v1 scope = one input file → one upscale job.** Batch queue, drag & drop (if not reached in Phase 4), Real-ESRGAN engine selection, settings persistence, multi-language, packaging/installers (electron-builder), auto-update → **separate goals**.
- Do **not** refactor or redesign the existing CLI/library beyond the scoped additive cancellation change; that change ships as its own tested commit in the CLI repo.
- No new runtime dependencies in `video-upscaler-cli`. All JS deps pinned in the GUI repo only.
- UI controls map 1:1 to existing `UpscaleConfig` fields — do not invent features the engine doesn't support.
- If the E2E gate is blocked by the environment (e.g., display/Electron issues), report the blocker explicitly — do not silently downgrade Definition of Done.
- Do not claim completion without executing every Verification Step.

### Estimated Effort

Large — five phases, roughly 1–2 focused agent sessions. Natural checkpoints after each phase; Phase 2 (sidecar) and Phase 4 (renderer) are parallelizable via subagents once the contract (`protocol.ts`) is frozen.

---

## Goal Completion Check

```
GOAL COMPLETION VERIFICATION
============================
Goal: Desktop GUI for video-upscaler-cli — Electron + React vertical slice (v1)
Date: ____-__-__

Deliverables:
- [ ] Phase 1 scaffold + contract complete
- [ ] Phase 2 sidecar + cancellation complete
- [ ] Phase 3 main/preload complete
- [ ] Phase 4 renderer UI complete
- [ ] Phase 5 E2E + docs complete

Definition of Done:
- [ ] lint 0 / type-check 0 / vitest pass / pytest pass (both repos)
- [ ] build passes / E2E passes (1280x720 verified) / dev window launches
- [ ] All deliverables exist

VERDICT: [ ] MET  [ ] NOT-MET  [ ] BLOCKED
Blockers/notes: ____________________________________________
```

---

## Execute-this-goal Task Template

```
Execute this goal: [paste full goal document above]

Requirements:
- Follow all Anti-Drift Rules in the goal
- Run Verification Steps before claiming completion
- Output the Goal Completion Check as your final response
- If blocked, report the blocker and stop — do not work around it
```
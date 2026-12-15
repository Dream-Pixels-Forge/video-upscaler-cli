# Shared language — video-upscaler-cli

Ubiquitous terms used across code, tests, and docs in this repo.

## Domain terms
- **video-upscaler-cli** — the distributable project/package (PyPI name `video-upscaler-cli`, version in `pyproject.toml`).
- **video_upscaler** — the importable Python package under `src/video_upscaler/`.
- **video-upscale** — the CLI binary entry point (`project.scripts`), also runnable as `python -m video_upscaler`.
- **probe** — ffprobe-based media inspection step (`VideoProbe.probe`) that extracts resolution, codec, pixel format, duration, FPS, audio, aspect ratio, color space.
- **calculator** — `ResolutionCalculator` that derives target dimensions from a preset/fit strategy/scale/custom size, enforcing even-integer dimensions (4:2:0 chroma subsampling) and the 360p minimum input.
- **filter chain** — the ffmpeg `-vf` graph assembled by `build_filter_chain`: optional denoise → lanczos scale (`lanczos+accurate_rnd+full_chroma_int+full_chroma_inp`) → optional unsharp sharpen → optional deband.
- **engine** — the execution layer. `FFmpegPrecisionEngine` is the default (`Upscaler` facade); `RealESRGANEngine` is an optional adapter around the `realesrgan-ncnn-vulkan` binary with graceful unavailability handling.
- **upscale** — the end-to-end transform: probe → calculate target → build filter chain → run ffmpeg → `UpscaleResult` (output path, resolution, duration).
- **preset** — target resolution: `720p`, `1080p`, `2k`, `4k`, `8k` plus `dci_2k`/`dci_4k`/`dci_8k` variants and `custom` (scale factor or width/height).
- **fit strategy** — `fit` (aspect-preserving, default), `pad` (letterbox/pillarbox to canvas), `crop` (center-crop to canvas).
- **quality profile** — `fast`/`medium`/`high`/`best`, mapped to x264 preset + CRF.
- **denoise level** — `none`/`gentle`/`medium`/`strong`.

## Verification gates (from `dev-notes/GOAL.md`)
1. Gate 1: code compiles / no syntax errors (no linter configured; `compileall` clean).
2. Gate 2: `pytest tests/ -v` passes.
3. Gate 3: real ffmpeg integration upscale 360p → 720p / 1080p / 2K verified.
4. Gate 4: aspect-ratio & even-dimension invariants hold (calculator tests).
5. Gate 5: CLI execution verified (`video-upscale --help` and actual upscale runs).

## Low-resolution rule
Inputs below 360p (`min(width, height) < 360`) raise `LowResolutionError` unless `allow_low_res` is set.

## Security baseline
FFmpeg/ffprobe always invoked via argv lists (`shell=False`); paths resolved/validated with `pathlib.Path`; media validated via ffprobe JSON before processing.

# Project structure and editing workflows

This document describes how the AI Video Editor codebase is organized and where to make common changes.

## Top-level folders

- `src/main/` — Electron **main process**. Owns native/file-system access, FFmpeg/FFprobe work, Whisper transcription, and export.
- `src/preload/` — Electron **preload** bridge. Exposes a typed `window.api` (`window.electron` also exposes Electron toolkit helpers) to the renderer via `contextBridge`.
- `src/renderer/` — React **renderer** (Vite). UI, timeline/player, AI chat, and client-side state.
- `src/shared/` — Shared TypeScript types and IPC channel constants used by main, preload, and renderer (`src/shared/types.ts`).
- `resources/` — App icons/assets bundled with Electron.
- `scripts/` — Build/install helpers (e.g. binary permission fixes run on `postinstall`).
- `build/` — Electron-builder packaging assets.
- Root config: `electron.vite.config.ts` (main/preload/renderer build), `tsconfig*.json`, `electron-builder.yml`, `eslint.config.mjs`.

## Main process (`src/main/`)

- `index.ts` — App lifecycle and window creation. Registers the `local-video://` protocol for safe local media playback, sets CSP, initializes IPC handlers, and creates the `BrowserWindow`.
- `ipc/handlers.ts` — Central IPC registration (`initializeIpcHandlers()`); registers video, export, and transcription handler groups.
- `ipc/video.ipc.ts` — Video open/load/metadata/screenshot/audio-level handlers (`ffmpeg`/`ffprobe`).
- `ipc/transcription.ipc.ts` — Transcription pipeline: extract audio (FFmpeg) -> run Whisper -> emit progress/complete events; model list/download handlers.
- `ipc/export.ipc.ts` — Save dialog, video export with cuts, EDL export, highlights-only export; reports progress to renderer.
- `services/ffmpeg.service.ts` — FFmpeg operations used by IPC/services (audio extraction, export helpers).
- `services/whisper.service.ts` — Whisper model management and transcription execution.
- `services/export.service.ts` — Cut/EDL/highlight export implementation and progress emission.
- `services/screenshot.service.ts` — Screenshot capture support.
- `utils/binary-paths.ts`, `utils/timecode.ts` — FFmpeg/FFprobe path resolution and time utilities.

**Extending main-process capabilities:** add/adjust a handler in `src/main/ipc/*.ipc.ts`, wire it in `handlers.ts` if needed, implement heavy work in `src/main/services/`, and keep channel names/payloads in sync with `src/shared/types.ts` and the preload bridge.

## Preload (`src/preload/`)

- `index.ts` — Defines the renderer-facing API (`api.video`, `api.transcription`, `api.whisper`, `api.export`) and exposes it as `window.api`.
- `index.d.ts` — Type declarations for the exposed API.

**Extending IPC surface:** add a channel in `src/shared/types.ts`, implement the handler in `src/main/ipc/`, expose a typed method in `src/preload/index.ts` + `index.d.ts`, then call it from the renderer via `src/renderer/src/lib/ipc.ts`.

## Renderer (`src/renderer/src/`)

- `main.tsx` / `routeTree.gen.ts` — App bootstrap (TanStack Router provider); generated route tree.
- `routes/` — TanStack Router routes (`index.tsx` renders `EditorLayout`).
- `components/layout/` — `EditorLayout` (main shell: preview/timeline + resizable sidebar), `TopBar`, `Sidebar`.
- `components/video/` — Playback and timeline UI: `VideoPlayer` (transport, cut overlay/skip), `Timeline` (ruler/waveform/markers/seek/zoom), plus marker and control components.
- `components/ai/` — AI panel: `AIChat`, `ContextInput`, message/status display, cut/chapter/highlight lists and batch actions.
- `components/transcript/`, `components/export/`, `components/settings/` — Transcript, export, and settings UI.
- `stores/` — Zustand stores (single source of UI state):
  - `video.store.ts` — loaded file/metadata, playback position/volume/rate, loading/error.
  - `transcript.store.ts` — transcript segments and transcription lifecycle.
  - `cuts.store.ts` — cut suggestions/decisions (`pending/accepted/rejected`), selection, derived helpers.
  - `chaptersStore.ts`, `highlightsStore.ts` — chapters and highlight ranges.
  - `ai.store.ts` — AI messages, agent status, video context.
  - `settings.store.ts` — persisted app settings (e.g. API key/model).
  - `index.ts` re-exports stores.
- `lib/ipc.ts` — Typed renderer access to `window.api`.
- `lib/ai/` — AI agent orchestration (`agent.ts`), tool definitions (`tools.ts`), prompts (`prompts.ts`), detection helpers (`detection.ts`). Tools read/write Zustand stores and call IPC (e.g. screenshots/audio levels) to produce/edit suggestions.
- `hooks/` — Reusable hooks: `useVideo.ts` (playback/cut skipping), `useTranscript.ts`, `useAIAgent.ts`, `useKeyboardShortcuts.ts`.
- `assets/` — Styles/static assets.

## Primary editing workflows

### 1. Load a video
1. User opens a file (`TopBar` or welcome screen) -> renderer calls `ipc.video.openDialog()` / `ipc.video.load()`.
2. `video.store.loadVideo()` validates via main process, fetches metadata (`VIDEO_GET_METADATA`), and stores `filePath`/`metadata`/duration.
3. `VideoPlayer` plays via the `local-video://` protocol; `Timeline` renders playhead, waveform, and markers against store state.

### 2. Transcribe audio
1. User starts transcription from the transcript/AI flow (`transcript.store.ts` calls `ipc.transcription.start` with the video path and Whisper model; progress/complete listeners are registered there).
2. Main process (`transcription.ipc.ts`) extracts audio with FFmpeg, runs Whisper (`whisper.service.ts`), and emits `TRANSCRIBE_PROGRESS` / completion events.
3. `transcript.store.ts` stores the resulting segments and status; `TranscriptPanel` and `useTranscript.ts` display/search them (word-level timestamps power text/cut analysis).

### 3. AI analysis and cut suggestions
1. User enters video context in `AIChat`/`ContextInput` and runs analysis via `hooks/useAIAgent.ts`.
2. `lib/ai/agent.ts` streams an OpenRouter model response with tools (`lib/ai/tools.ts`) and system/analysis prompts (`prompts.ts`).
3. Tools inspect transcript/audio/video (via stores + IPC) and mutate editing state: e.g. `suggestCutTool` adds pending cuts to `cuts.store`, chapter/highlight tools update their stores.
4. UI shows agent status/messages; `CutList`/timeline markers let the user review cuts. Batch actions accept/reject pending cuts; playback can skip accepted cut regions.

### 4. Manual timeline/editing actions
- Seek by clicking/dragging the timeline playhead; zoom/scroll the timeline.
- Select cuts/chapters/highlights from lists or markers to jump to timestamps.
- Add/edit chapters and highlights via their stores/components; adjust cut status (accept/reject/remove) in the cuts UI.

### 5. Export
1. User chooses export action (video with accepted cuts, EDL, or highlights-only).
2. Renderer gathers the relevant state (accepted cuts/highlights/project metadata) and calls `api.export.*` (save dialog + export).
3. Main process (`export.ipc.ts` -> `export.service.ts`/`ffmpeg.service.ts`) renders output and emits `EXPORT_PROGRESS` for UI feedback.

## Where to extend common features

- **New edit suggestion type or AI behavior:** update `src/renderer/src/lib/ai/tools.ts` (schema + execute), prompts in `prompts.ts`, and the corresponding store/UI component.
- **New timeline marker/interaction:** add/adjust `components/video/*Markers.tsx` or `Timeline.tsx`, backed by a store field/action.
- **New persisted setting:** `stores/settings.store.ts` + `components/settings/SettingsModal.tsx` (and preload/main only if it needs OS access).
- **New FFmpeg/OS capability:** main service + IPC handler + shared channel/type + preload method + renderer call.

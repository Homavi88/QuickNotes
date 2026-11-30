# QuickNotes — AI agent handoff (v0.1.8+)

Give this archive (or this repo at tag `v0.1.8` / `main`) to another coding agent to **modernize or extend** the app. This is **source only** — not the ~400 MB portable WebView2 zip.

**Version in this package:** `0.1.8`  
**Repo:** https://github.com/Homavi88/QuickNotes  
**Product goal:** Fast project notes on Windows — global hotkey → pick project → type → save → hide (2–3 s loop). Never lose a note.

---

## Stack (do not swap casually)

| Layer | Tech |
|--------|------|
| Shell | **Tauri 2** (Rust), tray-icon feature |
| UI | **React 18** + **TypeScript** + **Vite** |
| Styles | **Tailwind CSS 3** |
| Motion / icons | Framer Motion, lucide-react |
| State | **Zustand** |
| Package managers | **npm** (`package-lock.json`) + **Cargo** (`src-tauri/Cargo.lock`) |

Tauri plugins in use: `global-shortcut`, `autostart`, `single-instance`, `window-state`, `dialog`, `opener`, `notification`. Use **Tauri 2 APIs only** (no Tauri 1 `allowlist` / `tauri::api`).

Keep `@tauri-apps/*` npm packages and `tauri-plugin-*` crates on matching major versions.

---

## Top-level layout

```
package.json / package-lock.json   # frontend + scripts
index.html, vite.config.ts, tailwind.config.js, tsconfig*.json
src/                               # React UI (quick + main windows, store, API)
src-tauri/                         # Rust backend (notes, config, tray, hotkey, reminders)
  Cargo.toml / Cargo.lock
  tauri.conf.json
  src/*.rs                         # lib, commands, notes, models, …
scripts/package-portable.ps1       # Windows portable + Fixed WebView2 packager
.github/workflows/                 # windows-ci.yml, windows-release.yml
README.md                          # full product ТЗ (Russian) + download links
PORTABLE.md                        # portable runtime docs (not needed for source builds)
HANDOFF.md                         # this file
```

Lockfiles are committed on purpose. Prefer `npm ci` and respect `Cargo.lock`.

---

## Build on Windows (dev / release)

### Prerequisites

- Windows 10/11 x64
- [Node.js](https://nodejs.org/) LTS (npm)
- [Rust](https://rustup.rs/) stable (`rustup default stable`)
- [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) with “Desktop development with C++”
- WebView2: Evergreen Runtime is fine for local `tauri dev` / installer builds (portable release embeds Fixed Version — see `PORTABLE.md` / CI)

### Commands

```powershell
npm ci
npm run tauri dev          # hot reload
npm run build              # frontend only (tsc + vite)
npm run tauri build        # MSI + NSIS under src-tauri/target/release/bundle/
npm run test:notes         # cargo test --lib notes::
```

Portable zip (Fixed WebView2, large): CI / `scripts/package-portable.ps1` after a release build — **not** part of this handoff archive.

Linux/macOS: frontend `npm run build` and `cargo test` may work; full Tauri Windows UI/tray/hotkey needs Windows.

---

## Data layout (do not break on-disk formats)

### Installed (MSI/NSIS) defaults

| What | Path |
|------|------|
| Config | `%APPDATA%\QuickNotes\config.json` |
| Notes | `%USERPROFILE%\QuickNotes\<ProjectFolder>\notes.md` (or `settings.storageDir`) |
| Log | `%APPDATA%\QuickNotes\quicknotes.log` |

### Portable (`PORTABLE` marker next to exe)

| What | Path |
|------|------|
| Config | `<exeDir>\data\config.json` |
| Notes | `<exeDir>\data\notes\<Project>\notes.md` |
| Log / WebView2 profile | under `<exeDir>\data\` |

### Custom app data parent

Settings can relocate to `{ChosenParent}\QuickNotes\data\` via pointer file `data-root.txt` (see `src-tauri/src/data_root.rs`). Do not remove that mechanism without a migration path.

### `config.json` (camelCase JSON)

Atomic write via `.json.tmp` then rename (`config.rs`). Key settings fields:

- `hotkey` — global shortcut (default `Ctrl+Alt+N`)
- `saveHotkey` — in-window save (default `Ctrl+Enter`)
- `saveOnHide` — Esc/blur with text saves to project vs draft only
- `storageDir`, `autostart`, `theme`, `accentColor`, `hideOnBlur`, `glassEffect`, `lastProjectId`
- `remindersMode`: `off` | `relative` | `absolute` | `both`
- `reminderNotifications`: bool  
Plus `projects[]` (`id`, `name`, `folderName`, `color`, `emoji`, `order`) and optional `draft`.

### `notes.md` format (UTF-8, `\n`, append new notes at end)

```markdown
## 2026-11-26 05:52
<!--qn-reminder:{"kind":"relative","dueAt":"2026-11-28 14:30","relativeDays":2,"status":"pending"}-->
<!--qn-closed:{"at":"2026-11-27 10:00"}-->
Note body, may be multiline.
```

- Header: `## YYYY-MM-DD HH:mm`
- Body lines that look like headers are escaped with U+200B on write (`notes.rs`)
- **Reminders (v0.1.7+):** optional `<!--qn-reminder:{…json…}-->` under header — no sidecar files
- **Closed (v0.1.8+):** optional `<!--qn-closed:{"at":"…"}-->` (legacy `<!--qn-closed:true-->` OK); presence = closed; reopen removes the line
- Metadata comments must stay under the header and must not appear as note body text in the UI

Parser/serializer: `src-tauri/src/notes.rs` (+ tests). Extend markers carefully; keep forward-compat for unknown closed payloads.

---

## Feature map (where to look)

| Feature | Clues |
|---------|--------|
| Quick window | `src/components/quick/QuickWindow.tsx`, window label `quick` |
| Main window | `src/components/main/*`, label `main` |
| Zustand store | `src/store/useAppStore.ts` |
| Frontend ↔ Rust | `src/lib/api.ts`, `src-tauri/src/commands.rs` |
| Notes I/O + markers | `src-tauri/src/notes.rs` |
| Reminders poll / toast | `src-tauri/src/reminders.rs`, `ReminderDueBanner.tsx`, `ReminderEditor.tsx` |
| Closed filter UI | Notes view Active / Closed / All; `set_note_closed` |
| Config / paths | `config.rs`, `models.rs`, `data_root.rs` |
| Tray / hotkey / startup | `tray.rs`, `hotkey.rs`, `startup.rs`, `windows.rs` |
| Portable packaging | `scripts/package-portable.ps1`, `PORTABLE.md`, release workflow |

---

## What not to break

1. **Existing `notes.md` / `config.json`** — users upgrade portable zips in place; old notes without reminder/closed markers must remain valid.
2. **HTML comment markers** — `<!--qn-reminder:…-->` and `<!--qn-closed:…-->` contract; prefer additive changes + tests in `notes.rs`.
3. **Atomic config saves** — temp file + rename.
4. **Tray lifecycle** — close-to-tray; exit only from tray “Выход”; single-instance + global hotkey.
5. **Quick window reuse** — create once, `show`/`hide` (no recreate on each hotkey).
6. **Draft / `saveOnHide` behavior** — do not silently drop typed text on Esc/blur.
7. **Portable vs installed path rules** — `PORTABLE` marker and `data-root.txt` overrides.
8. **Tauri 2** — no regressions to Tauri 1 patterns.
9. **CI release assets** — do not confuse this source handoff with `*-portable.zip` (~400 MB WebView2).

---

## How another AI agent should start

1. Read this file, then skim `README.md` (product ТЗ) and `src-tauri/src/notes.rs` / `models.rs`.
2. `npm ci` → `npm run test:notes` → `npm run build` (and on Windows `npm run tauri dev`).
3. State the change plan; preserve on-disk formats; add/adjust Rust tests for any `notes.md` format change.
4. Bump version in `package.json`, `src-tauri/Cargo.toml`, and `src-tauri/tauri.conf.json` together when cutting a release.

**Not in this archive:** `node_modules/`, `target/`, WebView2 Fixed Runtime, built MSI/NSIS/portable binaries.

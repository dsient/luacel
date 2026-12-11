# LuaCel — plan

A tiny, fast, cross-platform framework for making text & 2D grid games/apps in
pure LuaJIT. Fantasy-console spirit (PICO-8/TIC-80 era), but designed for
LuaJIT from the ground up.

Design goals, in order:

1. **Ease of use** — a new project is 1 file + 1 command. Basic games need
   almost no framework knowledge.
2. **Progressive disclosure** — simple API on top; drop down to raw memory,
   FFI, buffers, and backend internals when needed. Nothing is hidden, but
   nothing is required.
3. **Modularity** — every subsystem is a tiny standalone module. Backends are
   swappable. Core has no hard dependency on any backend or OS API.
4. **Speed** — LuaJIT FFI for all OS interaction; `buffer` for byte storage;
   no C compilation required for the core engine.
5. **Cross-platform** — Windows / Linux / macOS, terminal and windowed.

## What it is NOT

- Not a fixed-limits fantasy console clone. Classic console limits (fixed
  2-byte cells, hardcoded memory maps, single callback language) are not
  binding constraints. We keep the *ideas* (flat byte memory, palette,
  in-memory font, simple callbacks) and design the rest for Lua.
- Not a game engine with scenes/assets/etc. It's a framework: a runtime, a
  display model, input, timing, and hooks. Games are Lua programs.

## Architecture

```
luacel/
├── bin/luacel            CLI entry (Lua script; + luacel.bat for Windows)
├── src/luacel/
│   ├── init.lua          public module: what `require "luacel"` returns
│   ├── cli.lua           argument parsing, init/run/new/version/help
│   ├── core.lua          runtime bootstrap, main loop, callback dispatch
│   ├── display.lua       cell grid model + drawing primitives
│   ├── memory.lua        flat byte banks (buffer-backed), poke/peek
│   ├── palette.lua       16-color palette (mutable, in memory)
│   ├── font.lua          built-in 5x7 font (original data), uploadable
│   ├── input.lua         key/mouse state, normalization, keymaps
│   ├── time.lua          high-res clock via FFI, delay/ticks/time
│   ├── audio.lua         sfx synthesis/playback (backend-dependent)
│   ├── backend/
│   │   ├── term.lua      terminal backend (ANSI + FFI raw input)
│   │   ├── imgui.lua     windowed backend via LuaJIT-ImGui (SDL2)
│   │   └── headless.lua  no-op backend (testing, embeddable, CI)
│   └── templates/        project templates: game/ app/ embeddable/
├── docs/                 documentation (per-module + guides)
├── samples/              runnable sample projects
├── example-src/          upstream research material — not shipped
├── plan.md               this file
├── README.md
└── LICENSE               MIT
```

### Module contracts

- **Backend interface** (all backends implement):
  `open(cfg) -> self`, `poll() -> events`, `present(display)`, `close()`,
  plus capability flags (`can_audio`, `glyphs`, `max_size`). Core never calls
  anything else on a backend.
- **Display** is backend-agnostic: a grid of `width*height` cells, each cell
  = 1 byte char + 1 byte attr (`fg | bg<<4`). Stored in a LuaJIT `buffer`.
  Terminal backend maps chars→ANSI (with fg/bg SGR); imgui backend draws
  glyphs from the in-memory font via ImDrawList; headless does nothing.
- **Memory**: flat address space per bank, `buffer.new()` backed. Users get
  `poke/peek` with bounds checking (checked in debug mode, unchecked fast
  path otherwise). Banks are just separate buffers; `luacel.bank(n)` switches
  the target of poke/peek. Display reads whichever bank it's bound to.
- **Timing**: FFI `clock_gettime`/`QueryPerformanceCounter`. Main loop is
  variable-step by default (`step(dt)`), with optional fixed-step mode.
  `luacel.delay(s)` paces the loop.

### User-facing API (the "easy" layer)

Globals injected into user scripts: `luacel` (the framework table).

```lua
luacel.config{ title="...", width=64, height=32, scale=8, backend="auto" }

function luacel.init()  end   -- once, after display is up
function luacel.step(dt) end  -- every frame
function luacel.key(k)  end   -- keydown: "a", "up", "f1", ...
function luacel.mouse(btn, x, y) end

luacel.print(x, y, str, fg, bg)   -- text at grid coords
luacel.cls()  luacel.fill(x,y,w,h,ch)
luacel.line(x0,y0,x1,y1)  luacel.rect(x,y,w,h)  luacel.circ(cx,cy,r)
luacel.get(x,y) -> ch, fg, bg     luacel.set(x,y,ch,fg,bg)
luacel.poke(addr, byte|str)       luacel.peek(addr [, n]) -> byte|str
luacel.rnd(n)  luacel.time()  luacel.ticks()  luacel.quit()
luacel.sfx(data)  luacel.music(data)  -- phase 5
```

Advanced escape hatches (documented, never required): `luacel.mem` (raw
buffer), `luacel.ffi`, `luacel.backend`, full Lua stdlib available to user code.

### CLI (uv-init style)

```
luacel init [name] [--game|--app|--embeddable]   scaffold a project
luacel run [file] [--backend auto|term|imgui|headless] [--width N --height N --scale N]
luacel version | help
```

- `--game`: fantasy-console project (display grid, callbacks, sample).
- `--app`: terminal app project (thin raw-mode API, no grid assumptions).
- `--embeddable`: library scaffold — shows embedding luacel modules into a
  host LuaJIT program (tests/CI use this too).

### GUI backend: LuaJIT-ImGui

- Uses [sonoro1234/LuaJIT-ImGui](https://github.com/sonoro1234/LuaJIT-ImGui)
  (MIT) FFI bindings, SDL2 backend (`cimgui_sdl`).
- Optional: if the native lib isn't present, `backend="auto"` falls back to
  terminal with a one-line notice. Never a hard dependency.
- Windows users without a C toolchain: w64devkit
  (https://github.com/skeeto/w64devkit) provides gcc; document the build.
- ImGui gives us: real window, mouse, text input, and (later) widgets for
  app-style UIs on top of the cell grid.

## Development phases (iterative slices, each ends runnable)

- **P0 skeleton** — repo layout, plan, README, LICENSE, git init, empty
  module stubs that load without error under LuaJIT.
- **P1 CLI** — `luacel init/run/help/version`, template generation for all
  three flavors. Slice ends with `luacel init demo --game && luacel run`
  launching a stub.
- **P2 core + terminal** — memory, palette, font, display grid, term backend
  (Windows VT via FFI + POSIX termios), main loop, callbacks. Slice ends
  with a working terminal game (snake-like sample).
- **P3 drawing + input** — line/rect/circ, clipping, mouse, keymap polish,
  samples (terminal app, grid game). Docs for the easy API.
- **P4 GUI** — LuaJIT-ImGui integration, windowed display, scale, mouse
  mapping, w64devkit build docs, fallback logic. Slice ends with the same
  samples running windowed.
- **P5 audio** — sfx from raw sample data; music tracker-lite (rows of notes)
  via backend audio; terminal fallback = bell/none.
- **P6 polish** — embeddable mode, docs site (docs/), packaging (rockspec +
  standalone bundle script), samples gallery, perf pass (JIT annotations,
  buffer hot paths), CI config.

## Conventions

- LuaJIT 2.1, 4-space indent, no trailing whitespace, LF endings.
- Every module: small, single-purpose, no cross-module require cycles.
- Errors: user-facing errors are Lua errors with clean messages; the runtime
  catches them, prints a readable traceback, and offers quit/retry in GUI.
- Tests: `tests/` with plain Lua scripts runnable by `luajit tests/run.lua`.
- No external Lua deps. Native deps (SDL2/ImGui) optional and detected.

## Open questions (track here, resolve in-phase)

- [ ] Font: ship 5x7 original font as Lua data; exact glyph set = ASCII 32..126.
- [ ] Color model: 16 palette indices in attrs; palette itself lives in memory
      (user-editable via poke). RGB565 vs RGB888 → decide in P2.
- [ ] Terminal mouse support: x10 mouse reporting on POSIX, console mouse
      events on Windows — P3/P4.
- [ ] Audio backend for terminal: none (documented) vs platform bell — P5.
- [ ] Packaging: rockspec + `luacel` standalone (luajit + zip of src) — P6.
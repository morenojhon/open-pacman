# AGENTS.md

Static vanilla JS Pac-Man game in `src/`. No package.json, build step, dependencies, or tests.

## Run & verify

- Serve `src/` with any static server (e.g. `python -m http.server -d src`) or open `src/index.html` directly.
- Verify changes manually in the browser: start, move with arrow keys, eat dots, lose a life, win/lose overlays.

## Architecture / wiring

- Load order in `src/index.html` is required: `maze.js` → `game.js` → `render.js` → `main.js`. There are no ES modules or imports; files share state through `window` globals (`MAZE`, `TUNNEL_ROW`, `PACMAN_START`, `GHOST_STARTS`, `createGame`, `update`, `DIRS`, `draw`). If you add a file, add its `<script>` tag in dependency order.
- `maze.js`: immutable maze template `MAZE` (28×31 numeric grid; 1=wall, 2=dot, 3=pen door) plus constants. `createGame()` in `game.js` deep-copies `MAZE` into `game.grid`; never mutate `MAZE` — eat dots on `game.grid`.
- `game.js`: pure state/rules (`createGame`, `update`). `render.js`: canvas drawing using `game.grid` and `TILE = 20` (canvas 560×620). `main.js`: rAF loop, keyboard, overlay/UI, game state transitions (`start` → `playing` → `won`/`lost`).
- Game logic is cell-based with fractional positions. Actors snap to integer cells when within `1e-3` (`aligned`), then pick turns. Changing `PACMAN_SPEED` / `GHOST_SPEED` requires keeping movement compatible with cell alignment.
- Actor collision rules differ: Pac-Man is blocked by walls and pen door (3); ghosts only by walls (1). Tunnel row wraps at edges (`TUNNEL_ROW`).
- UI text, overlays, and code comments are in Spanish; keep new user-facing strings and comments consistent.

## Spec-driven workflow

- Repo follows spec-driven development (see `README.md`). Skills live in `.agents/skills/spec/` and `.agents/skills/spec-impl/`, pinned in `skills-lock.json`; `specs/` does not exist yet.
- `/spec` writes numbered specs to `specs/NN-slug.md` and seeds `specs/.spec-config.yml` (`AutoCreateBranch: true`, `AutoCommitSteps: false`). `/spec-impl` only works on specs whose status means "Approved" and expects a git repo/branches — note the directory is currently not a git repository.

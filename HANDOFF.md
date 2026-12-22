# Golden Fortune (Claude-Proto) — Handoff

Where the project stands, how to work on it, and what is still open.
Last updated 2026-12-22.

## Links

| | |
|---|---|
| Play (public) | https://wstaufe-dev.github.io/Claude-Proto/ |
| Play (claude.ai artifact, shared by link) | https://claude.ai/artifact/84kUEjHb6Vzo3ZVvR7GWBN |
| Repository | https://github.com/wstaufe-dev/Claude-Proto (branch `ccr-6f94f30c-fsyar0`) |
| Download as zip | https://github.com/wstaufe-dev/Claude-Proto/archive/refs/heads/ccr-6f94f30c-fsyar0.zip |
| Rules and math results | [`docs/RULES.md`](docs/RULES.md) |
| Setup, tools and commands | [`README.md`](README.md) |
| Notes for coding agents | [`AGENTS.md`](AGENTS.md) (Claude also reads [`CLAUDE.md`](CLAUDE.md)) |

## What it is

A 5 × 3, 25-line slot prototype with an original East Asian theme, built on a
shared math engine: the playable game and the Monte Carlo simulator call the
same presentation-free code, so a reported return can't drift from what the
player sees. The Cash Collect and Golden Frame Collect prototypes were built
from it.

- **Bet** 80 cr at 1¢ ($0.80), fixed 25 lines, pays as listed in credits.
- **Scatter** (SC1, red envelope, at most one per reel): 3 or more award
  6 free games; 4 pay 400 cr and 5 pay 4,000 cr.
- **Money ball** (MB, coin): every coin that lands gets its value at once,
  from the MB table drawn for the round (**Low / Mid / High**, weights
  85 / 10 / 5). 6 or more coins start **Hold & Spin**; 1–5 get a trigger draw.
- **Hold & Spin**: one 3 × 5 board, 3 respins that reset when a coin lands,
  started by the player pressing SPIN each time. One open position per respin
  uses a weighted strip (a pacing control); the others land a coin 12% of the
  time. 15 coins win the Grand.
- **Free games**: their own reels with extra coins and stacks of M1;
  retriggers add 6 games; about 1 in 6 bonuses reach Hold & Spin.
- **Jackpots**: Mini 1,000 and Minor 2,500 (static); Major 50,000 + 0.7%
  and Grand 1,000,000 + 0.2% of each bet (progressive).

## State

Done and pushed to `ccr-6f94f30c-fsyar0` (pull request #1, the High-table and
free-games retune, is merged into it):

- Engine, simulator (MT19937, seeded from the clock; `--seed` replays a run),
  exact base-game analysis and 71 tests (`npm test`).
- PixiJS game in portrait (720 × 1280): jackpot meters, collection bowl with
  sparks from landed coins, values on spinning and landed coins, line-win
  cycling, auto-played free games (a slam speeds up one free game only),
  player-started Hold & Spin respins with dimmed non-coin symbols, Cash In /
  Cash Out (5,000 cr = $50), and a debug panel (⚙ or D) that forces each
  trigger and the coin table.
- Math workbook `math/Proto_v2.xlsx`, exported to
  `math/proto_v2.config.json`. Windows batch files for setup, export,
  simulation, results import and play, and the Excel macro module
  `tools/excel/ProtoTools.bas`.
- Two builds: GitHub Pages (deployed on every push) and the claude.ai
  artifact (republished by hand; it matches the current math).

Math, 100,000,000 rounds (details in `docs/RULES.md` §7):

| | Target | Result |
|---|---|---|
| RTP | 90% | 90.0% calculated; 89.96% ± 0.28% simulated |
| Base game (lines + scatter) | ≈ 35% | 35.7% (exact) |
| Free games | 1 in 120 | 1 in 121 (exact) |
| Hold & Spin (base game) | 1 in 120 | 1 in 120 (exact) |
| Free-game bonuses reaching Hold & Spin | 1 in 6 | 1 in 6.0 |
| MB per open Hold & Spin position | ≈ 12% | 12% |
| Major | 1 in 50,000 | 1 in 53,000 (calculated) |
| Grand | — | about 1 in 2,000,000 (48 hits) |
| Std dev per round | — | about 14× bet |

Return split: base game 35.7%, free games lines 14.6%, Hold & Spin credits
30.8% (base) and 5.1% (in free games), jackpots 3.8%.

## Open items

1. **Add the macros to the workbook.** There is no `math/Proto_v2.xlsm` yet.
   On a Windows PC with Excel, close Excel, run `Install Excel Tools.bat`,
   then commit `math/Proto_v2.xlsm` (README, "Adding the macros to the
   workbook"). From then on the `.xlsm` is the math source and the `.xlsx`
   a macro-free copy.
2. **Workflow update.** GitHub warns that the Pages workflow's actions
   target Node.js 20; bump them to current versions before GitHub drops it.
3. **Branches.** The repository has no `main`; `ccr-6f94f30c-fsyar0` is the
   default branch and the one Pages deploys from. The merged branch
   `retune-high-table-fg-stacks` can be deleted. If a `main` is created
   later, the Pages workflow already deploys from it too.
4. **Grand odds.** Too rare to measure well by simulation (48 hits in 100M
   rounds); an exact calculation of the Hold & Spin fill odds would pin down
   its share of RTP.
5. **Real art.** All art is drawn in code. Symbols and coins can be replaced
   through `web/public/assets/manifest.json` (see README).

## Working on it

Typical math loop (Windows): edit the workbook and save → **Export Math
Config** (macro button or `Export Math Config.bat`) → `Run Simulation.bat` →
**Import Sim Results** → `Play Prototype.bat`. Command-line equivalents:
`npm run export-config`, `npm run sim -- --rounds 10000000`, `npm run dev`.

Keep in step:

- **Math tables:** `tools/export-config.ts`, `src/engine/config.ts` and the
  VBA in `tools/excel/ProtoTools.bas` read and check the same tables. Change
  all three together. Never write the `.xlsm` back with ExcelJS (it drops the
  macros); use a tool that keeps the VBA project.
- **Math and rules:** `math/Proto_v2.xlsx` (or `.xlsm`) and `docs/RULES.md`
  describe the same game; update both, including the §7 math summary after a
  tuning run.
- **Builds:** after a game change, `npm test`, `npm run typecheck`, then
  `npm run build:artifact` and republish `dist-artifact/golden-fortune.html`
  to the artifact link above. Pushing redeploys GitHub Pages.
- **Award logic** lives only in `src/engine/`; `web/` animates engine events
  and never recalculates an outcome.
- **Line endings:** `.bat`, `.bas` and `.ps1` files keep CRLF
  (`.gitattributes` marks them `-text`).

## Rule: original content only

The game's look and names are its own. Nothing from other commercial games
goes into this repository: no game, studio or feature names, no copied text
or images, in files, file names, commit messages or branch names. Real art
can be added through the asset manifest only where it is the team's own or
properly licensed.

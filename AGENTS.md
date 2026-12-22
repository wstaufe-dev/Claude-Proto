# Project notes for coding agents

Golden Fortune (Claude-Proto): a 5 × 3 slot prototype whose playable game and
Monte Carlo simulator share one math engine. Read [`HANDOFF.md`](HANDOFF.md)
for status and open items, [`README.md`](README.md) for setup and commands,
and [`docs/RULES.md`](docs/RULES.md) for the game rules and math results.

## After a change that affects the game

For changes to the math workbook, engine, presentation or art:

1. `npm run export-config` if the math workbook changed
2. `npm test` and `npm run typecheck`
3. `npm run build` to confirm the game builds
4. Commit and push. GitHub Pages (https://wstaufe-dev.github.io/Claude-Proto/)
   redeploys from `.github/workflows/pages.yml` on every push.

## Working rules

- Math data lives in `math/Proto_v2.xlsx`; rules in `docs/RULES.md`. Keep both
  in sync, including the math summary in `docs/RULES.md` after a tuning run.
- If `math/Proto_v2.xlsm` exists, it is the math source and holds the Excel
  tool macros (source: `tools/excel/ProtoTools.bas`); `Proto_v2.xlsx` is kept
  as a copy without macros, with matching math. Edit the `.xlsm` only with a
  tool that keeps the VBA project (e.g. openpyxl with `keep_vba=True`);
  ExcelJS drops macros, so never write the workbook back with ExcelJS.
- The macro **Export Math Config** builds and checks the JSON itself, in VBA
  (no outside programs: the designer's laptop blocks them). Its table reading
  and checks copy `tools/export-config.ts` and `src/engine/config.ts`; change
  all three together. `Export Math Config.bat` and `Import Sim Results.bat`
  do the same jobs without macros; keep them working.
- The `.bat`, `.bas` and `.ps1` files must keep CRLF line endings
  (`.gitattributes` marks them `-text`).
- All award logic belongs in `src/engine/`; `web/` only animates engine events
  and never recalculates an outcome.
- Original content only: no names, text or images from other commercial games,
  in files, file names, commit messages or branch names.

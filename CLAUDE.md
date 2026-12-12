# Cribbage Coach

A browser cribbage game (you vs. a CPU) with a coach that grades every discard, pegging play and hand count. No build step, no dependencies, no server: each edition is one self-contained HTML file served by GitHub Pages.

## Files

- `index.html` – Minnesota edition (default board `mn`, loon/pine artwork). Live at https://pitvipers71.github.io/cribbage-coach/
- `packers.html` – Packers edition (football-field board `gb`, green-and-gold card back). Live at https://pitvipers71.github.io/cribbage-coach/packers.html
- `README.md` – short public description.

Each file holds its own `<style>` block, the HTML shell, and one `<script>` with all the game code. Images (default logo, card back) are embedded as base64 data URLs, so lines containing them are very long; don't print them in full.

## The two editions are near-copies

About 95% of the code is identical. The differences are:

- `<title>` and the `claude:search` meta description
- `const KEY` (localStorage key): `cribbageCoach.v1` vs `cribbageCoach.packers.v1`. Keep these different so each edition keeps its own stats and settings.
- `DEFAULT_LOGO` (and `DEFAULT_LOGO_BACK` in Packers only) and the default `board`/`back` in the settings object `S`
- Packers adds the football-board geometry (`polyGeo`, `rrLoop`, `GB_GEO`, `gbHoleS`), the `gb` board entry and its CSS (`body.back-gb` card back and extra `body.wideboard` rules).

**A gameplay, coach, stats or UI fix almost always has to be made in both files.** Make the change in one, then apply the same edit to the other and check with `diff index.html packers.html` that the only differences left are the ones listed above.

## Code layout (inside the `<script>`)

Sections are marked by `/* ================= name ================= */` banners, in this order:

constants & utilities, scoring, win probability table, discard analysis, pegging search, storage, board, rendering, game, coach report, modals, match flow, settings, lifetime stats, init.

Key facts:

- Cards are integers 0–51: `rk(c)=c%13` (rank, 0 = Ace), `st(c)=c/13|0` (suit). Helpers `val`, `cv`, `cname`, `ci`/`cis` (HTML).
- `CRIB_ME` / `CRIB_OPP` are 13×13 tables of expected crib value for a discarded pair; `BENCH` holds the "expert" benchmark numbers the coach compares against.
- CPU difficulty: `LEVELS` (Beginner–Expert) with softmax temperatures `TEMP`; `chooseByLevel` picks a move from evaluated options.
- Game flow is async (`playDeal`, `pegging`, `counting`, `runMatch`); `sleep` throws `Abort` when `ABORT` is set, and `GameOver` ends a game early. Keep new waits going through `sleep`/`userWait` so abandoning a match still works.
- State: `DB` (`{v, settings, games, hands, matches}`) is written to localStorage by `save()`, which keeps only the last 1500 hands; `S` is the settings merged over defaults. Stats export/import is plain JSON of `DB` (`importText` checks for `games` and `hands` arrays), so don't rename those fields without handling old backups.
- Dialogs use `ask()` / `say()` (custom modal), not `alert`/`confirm`.

## Style

The code is written compact on purpose: short names, many statements per line, arrow functions, template-string HTML. Match the surrounding style instead of reformatting, and don't add a framework, bundler or external scripts; the pages must keep working as standalone files opened straight from disk.

## Testing

There is no test suite. To check a change, open the file in a browser (or serve the folder with `python3 -m http.server` and load both pages) and play through a deal: discard, pegging, counting, the coach panel, settings and the stats screen. Check a narrow (phone) width too, since the layout changes below desktop size. In a headless environment, a Playwright script that loads the page and checks the console for errors is a quick smoke test.

## Deploying

GitHub Pages serves the `main` branch as is. Whatever is merged to `main` goes live, so test before merging.

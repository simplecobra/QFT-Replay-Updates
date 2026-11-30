# Suggestions tracker

Every suggestion Claude gives the owner is recorded here so nothing gets forgotten between chats. See "Suggestions tracker" in `CLAUDE.md` for how it is kept.

## Pending

### Simulator releases
- 2026-11-30 — SMC / ICT window Phase 1 BUILT (option B): owner compiles + tests (MT5 DLL: QFTSimUI_NEW.dll after closing MT5). Phase 2 after test: Order Blocks, sweep markers, Premium/Discount + OTE, internal structure.
- 2026-11-30 — SMC / ICT next ideas (owner to choose): A) Order Blocks + Breakers (score 1-5), Liquidity Sweep markers, Premium/Discount + OTE 62-79%, Strong/Weak High/Low; B) unique: auto-pause the replay when an ICT setup forms (killzone + sweep + CHoCH + FVG) so the student decides first, one-click presets (SMC / Silver Bullet / Clean); C) HTF candles / Power of 3, HTF bias panel, NWOG/NDOG, Inducement, IFVG + 50% CE line, colour per item.
- 2026-11-30 — v3.06 = freeze fixes + Smart Money Levels (Sessions window: swings HH/HL/LH/LL, BOS/CHoCH, open FVGs, swing size 3/5/10) + Blind Mode (New Simulation: random day, dates hidden; Presets tab to reveal). Owner compiles + tests MT5/MT4 (MT5 DLL: rename QFTSimUI_NEW.dll after closing MT5), then release 3.06.
- 2026-11-30 — Smart Money phase 2 (after test): Equal Highs/Lows (liquidity), Order Blocks, premium/discount zone, colour choice.
- 2026-11-30 — QFT TradingView Chart still hangs replay charts (v1.59 log: chart change 300 s) - continue fixing.
- 2026-11-29 — v3.06 test (2nd build: also busy-chart guard, slower auto refresh, QFT panel indicators not copied to all charts): replay freeze fix (economic calendar no longer blocks Next/Play, news cached per month in QFT_Sim\News, piled-up Next clicks run once, "slow step" watchdog in Experts log). Owner compiles + tests MT5 and MT4, sends Experts log if it still stops; then release 3.06.
- 2026-11-08 — Optional: re-run QFT_UpdateBuilder / _MT4 with real release notes (now "Improvements and fixes") and upload only update.txt / update_mt4.txt.
- 2026-11-08 — Update the simulator User Guide PDF (still v2.93, 31 pages) to v3.05: Smart Panel, Prop Firm, multi-symbol, MT4.

### EA/indicator
- 2026-11-29 — QFT Market Structure & Liquidity: replay-friendly patch (no full recalculation when the chart only reloads, max one full update per 0.8 s, timer/relayout throttled). Needs the latest .mq5 (Desktop copy is 0 KB; project has v2.31).
- 2026-11-29 — QFT TradingView Chart v1.56 (light mode for fast charts) built: owner compiles/tests with the simulator, then update the website download/page.
- 2026-11-08 — Prev Bar faster: reuse the loaded day instead of reading the tick file again on every click.
- 2026-11-08 — Speed: Next Bar takes 8–10 s; check the v3.06 "slow step" log lines, then optimize (heavy indicators on replay charts recalculate on every refresh).
- 2026-11-08 — v3.06: SMT pair shortcut (e.g. XAUUSD -> DXY, EURUSD -> GBPUSD chosen automatically, broker symbol names checked).

### Website/SEO
- 2026-11-08 — Owner: Search Console → URL Inspection → Request indexing for /simulator.html and /updates.html, and resubmit sitemap.xml (API can only read status; IndexNow already sent for Bing).
- 2026-11-08 — Simulator page: replace the two v3.05 mockup images with real MT5 screenshots of New Simulation (extra symbols) and the Market tab symbol list.
- 2026-11-08 — SaaSHub profile: logo, demo video, and the badge on qaziforextips.com (listing approved and verified; staying free).

## Done / Skipped
- skipped 2026-11-30 — Volume Profile inside the simulator (built, owner did not like it; code archived in D:\Claude Work\EAs\QFT Replay Simulator\source\_archive)

- 2026-11-08 — done — Website v3.05: new MT5/MT4 zips, What's new (4 pairs at once), versions, FAQ, JSON-LD, title/meta, sitemap, IndexNow.
- 2026-11-08 — done — v3.05 published on GitHub (MT5 + MT4), verified.
- 2026-11-08 — done — WhatsApp message for v3.05 (4 pairs at once).
- 2026-11-08 — done — v3.05 final: tested by owner; What's New 3.05 + Features PDFs, PRIVATE zip, release steps.
- 2026-11-08 — done — "Download missing data" (one button for all extra pairs) instead of a button per pair.
- 2026-11-08 — done — Smooth Prev Bar, clear "Allow DLL imports" message, one simulator per terminal, "chosen twice" check.
- 2026-11-08 — done — QFTSimUI.c DLL source rebuilt to v3.05 parity (PRIVATE zip + Project backup).
- 2026-11-08 — done — Per-pair status + tooltips in New Simulation (owner idea).
- 2026-11-08 — done — Block license 78010855 via signed control.txt on main (reason: "You are not eligible to use this software").
- 2026-11-08 — done — SaaSHub listing approved and verified with info@qaziforextips.com.
- 2026-11-08 — skipped — SaaSHub paid featured listing.
- 2026-11-08 — skipped — Publish MT4 v3.04 (replaced by v3.05).
- 2026-11-08 — skipped — Download button under every pair (owner chose one button).

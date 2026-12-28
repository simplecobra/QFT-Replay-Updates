# Suggestions tracker

Every suggestion Claude gives the owner is recorded here so nothing gets forgotten between chats. See "Suggestions tracker" in `CLAUDE.md` for how it is kept.

## Pending

### Simulator releases
- 2026-12-28 — v3.08 speed fix (hang after 1-2 trades + drawing sync on busy charts): MT5 ex5 compiled; MT4 needs F7 in MetaEditor; owner tests on a heavy-indicator chart with trailing stop, then release (UpdateBuilder MT5+MT4, signed manifests).
- 2026-12-08 — Send the 3.07 WhatsApp message (text in D:\Claude Work\Social Posts\2026-12-08_simulator_3.07_crypto_post.md); owner sends it himself.
- 2026-12-08 — TikTok photo post for 3.07 not done (TikTok web photo posts are unreliable); also Telegram / Bluesky / Google Business accounts still not created.
- 2026-12-08 — Update the Features PDF and User Guide PDF to 3.07 (crypto replay + search in lists); the 3.07 What's New PDF is done.
- 2026-12-08 — Later idea: Binance tokenized stocks (NVDA, TSLA, QQQ ... 24/7, about 120 pairs) were left out of the crypto list on purpose (short history); add as a separate "Stocks 24/7" part if owner wants.
- 2026-12-08 — Crypto later: MT4 version, typing any Binance coin, Binance monthly files for even faster first download, Bybit/OKX backup source.
- 2026-12-08 — Fix port.py (D drive copy is older than the 3.06 one; 2 patches fail) so MT4 can be generated again from the mq5.
- 2026-12-01 — SMC / ICT group C (later): HTF candles / PO3, SMT pair markers, own colours per element.
- 2026-12-01 — Update the Features PDF and User Guide PDF to 3.06 (SMC / ICT window section).
- 2026-11-30 — QFT TradingView Chart still hangs replay charts (v1.59 log: chart change 300 s) - continue fixing.
- 2026-11-08 — Update the simulator User Guide PDF (still v2.93, 31 pages) to v3.05: Smart Panel, Prop Firm, multi-symbol, MT4.

### EA/indicator
- 2026-11-29 — QFT Market Structure & Liquidity: replay-friendly patch (no full recalculation when the chart only reloads, max one full update per 0.8 s, timer/relayout throttled). Needs the latest .mq5 (Desktop copy is 0 KB; project has v2.31).
- 2026-11-29 — QFT TradingView Chart v1.56 (light mode for fast charts) built: owner compiles/tests with the simulator, then update the website download/page.
- 2026-11-08 — Prev Bar faster: reuse the loaded day instead of reading the tick file again on every click.
- 2026-11-08 — Speed: Next Bar takes 8–10 s; check the v3.06 "slow step" log lines, then optimize (heavy indicators on replay charts recalculate on every refresh).
- 2026-11-08 — v3.06: SMT pair shortcut (e.g. XAUUSD -> DXY, EURUSD -> GBPUSD chosen automatically, broker symbol names checked).

### Website/SEO
- 2026-11-08 — Simulator page: replace the two v3.05 mockup images with real MT5 screenshots of New Simulation (extra symbols) and the Market tab symbol list.
- 2026-11-08 — SaaSHub profile: logo, demo video, and the badge on qaziforextips.com (listing approved and verified; staying free).

## Done / Skipped
- 2026-12-08 — done — v3.07 released (MT5 + MT4): signed manifests pushed (c8c0d9b), What's New 3.07 PDF, PRIVATE zip; website post crypto-replay-simulator-mt5.html + simulator page + downloads, IndexNow + Google indexing; infographic posted on FB page, FB group, Instagram, Threads, X, LinkedIn, Pinterest, YouTube community (links in first comment).
- 2026-12-08 — done — 3.07: search inside the Symbol lists (Data Center, New Simulation, extra pairs) instead of separate boxes; all 393 trading Binance USDT coins (stablecoins, fiat, stock tokens left out; TON halted on Binance, removed); coins under 10 USD get a bigger lot (PEPE 1 lot = 10 000 000).
- 2026-12-08 — done — 3.07: 30 coins (tick size from Binance), gzip download (~1 year in 2:40), Forex / Crypto separate parts in all symbol lists, BNB "replay not moving" (Next Bar crash) fixed.
- 2026-12-01 — done — 3.06 FB group post + first comment live: https://www.facebook.com/groups/qaziforextips/posts/1857118455623670/
- 2026-12-01 — done — v3.06 released (MT5 + MT4): DLL hint fix, MT4 compiled, UpdateBuilder MT5 + MT4 (1), signed manifests pushed, What's New 3.06 PDF, PRIVATE zip.
- 2026-12-01 — done — Website 3.06: student zips (no source), simulator.html What's new + 2 screenshots, new post smc-ict-replay-simulator.html, updates/index/llms/sitemap, IndexNow, Google indexing requested.
- 2026-12-01 — done — SMC / ICT window phases 1 + 2 tested by owner and shipped in 3.06.
- 2026-12-01 — done — Style: "mehnat ka ehsas / dil se tareef" analysis (TradingView Chart post) in the style guide + skill proposals.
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

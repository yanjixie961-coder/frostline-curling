# Frostline Curling — make.fun submission notes

Contest: Make the best curling game
https://make.fun/bounty/best-curling-game-20261228-2125
Round 1 judging cutoff: 2026-12-30 23:25 CST. Final deadline: 2027-01-05 05:25 CST.
Prize pool $100 USDC, 50 paid places. Max 10 entries/day, 20 total; last entry counts.

## Entry description (paste-ready)

**Frostline Curling** — a complete top-down curling match in one offline HTML file.
You play Red against a CPU Yellow over 4 ends (tiebreak end if level), 8 stones
each per end, alternating throws with hammer swapping every end. Aim with a
predicted curl path and landing marker, set power and CW/CCW rotation, then
hold to sweep while the stone slides — sweeping leaves a visible brush trail
and genuinely reduces friction and curl, so release timing matters. Real
stone-stone collisions, hog-line and boundary removal, house scoring with the
currently-counting stones ringed, and a CPU that simulates draws, guards and
takeouts with both rotations before picking its shot. Scoreboard shows
End / Hammer / Score (YOU vs CPU) / Stone throughout. Mouse, keyboard and
touch friendly, zero network requests, no dependencies.

Controls: click/drag or ←/→ aim · ↑/↓ power · Q/E rotation · Space throw ·
hold S (or the button) to sweep · Enter continue/restart.

## Package contents

- `game/index.html` — the whole game, single file, 18,455 bytes, zero network requests.
- `main.ts` — official kit starter entry (header adapted for Frostline Curling);
  copies `game/` + `screenshots/` to `/output` and writes `dossier.json`.
- `vendor/makefun-game.ts` — copied unchanged from the official kit
  (sha256 dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129).
- `LICENSE` — MIT. `serve.ts` — kit local preview server.
- `screenshots/` — 4 real screenshots (1280×823 JPEG, each <256 KiB, headless Chrome):
  1. `01-demo-midgame.jpg` — staged mid-game (`?demo`): End 3/4, YOU 4 – CPU 3,
     both teams in the house, guard stone, red stone sliding with brush trail.
  2. `02-aiming.jpg` — opening throw with predicted path and landing marker.
  3. `03-sweeping-slide.jpg` — live sweeping in the house, brush trail visible.
  4. `04-after-first-stones.jpg` — after CPU reply: yellow on the button area,
     red knocked to the edge, aiming the next stone.
- `README.md` — how to play and local tests.
- `SUBMISSION.md` — this file.

## Still needed before submitting

1. Public GitHub repo (or source bundle upload if the form allows it):
   push this directory (excluding `out/`), submit the commit.
2. Agent transcripts: attach the session records that produced the game
   (platform verifies authenticity; transcripts are not public; strip any
   keys/emails/usernames before upload — none are in the game code).
3. Solana wallet linked on make.fun to sign the submission (free signature,
   not a transaction) and to claim USDC if placed. No entry fee.

## Verification done locally

- Inline JS `node --check` passes; Node simulation of a full match
  (collisions, out-of-bounds, sweeping, scoring, tiebreak, restart) passes.
- Real-browser check 2026-12-30 (chrome-headless-shell): page loads offline,
  throw + sweep + CPU reply all work; screenshots above are from that run.
- Kit integration 2026-12-30: `MAKEFUN_OUTPUT_DIR=out node main.ts` exits 0 and
  writes `out/dossier.json` (schema makefun/dossier/v1, cover 0, 4 images)
  plus `out/game/index.html` and `out/screenshots/*.jpg`.

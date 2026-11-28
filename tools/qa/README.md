# Blackout Ops — Headless QA Suite (`tools/qa`)

Automated QA harness for all 63 minigames, the Open World RPG content scoreboard, the 3 HTML QA runners, the 69/69 smoke test (`index.html` and `index.bundled.html`), and the 3-match GPU/frame-time profiler.

## Prerequisites

Install Python dependencies once:

```bash
pip install playwright pillow
python -m playwright install chromium
```

## Starting the Server

Every script expects the local dev server running on port `8791` (or pass `--port`):

```bash
python server.py --no-open --port 8791
```

## Scripts

| Script | Purpose | Key Options | Outputs |
|---|---|---|---|
| `run_all.py` | Full exit-gate suite (`_qa_runner`, `_qa_hitboxes`, `_qa_owrpg`, 69/69 smoke on unbundled & bundled, 3-match profiler, `mg_audit`, `mg_bounds`, `mg_hud`, `ow_content`) | `--port 8791`, `--update-baseline`, `--skip-slow` | Console summary, exit `1` on any failure or NEW regression |
| `mg_audit.py` | Deterministic `1/30 s` stepped playthrough of all 63 minigames using `def.qaBot` (if defined) or default LOS aim-bot; checks A0.4 acceptance contract | `--only id1,id2`, `--seeds N`, `--port 8791`, `--check-stars`, `--update-baseline` | `out/mg_audit.json`, `out/mg_audit.md` |
| `mg_bounds.py` | 8-direction `12 s` sprint walk-out probe from spawn on every non-rail course; reports falls (`< spawnY - 3 m`) and escapes | `--only id1,id2`, `--seconds 12`, `--port 8791`, `--update-baseline` | `out/mg_bounds.json`, `out/mg_bounds.md` |
| `mg_hud.py` | Measures `getBoundingClientRect` for every visible HUD widget 2 s after start; fails on crosshair safe-zone (`30% x 30%` centre) hits or `> 4 px` overlaps | `--only id1,id2`, `--delay 2.0`, `--port 8791`, `--update-baseline` | `out/mg_hud.json`, `out/mg_hud.md` |
| `mg_sheet.py` | Captures spawn screenshots 1.4 s after start and builds labelled 4x4 PNG contact sheets | `--only id1,id2`, `--delay 1.4`, `--port 8791` | `out/sheet_01.png` ... `out/sheet_04.png` (gitignored) |
| `ow_content.py` | Boots Open World (slot 2) and prints the Part B content scoreboard (NPCs, checks, quests, triggers, dungeons, recipes, activities, achievements) | `--port 8791` | `out/ow_content.json`, `out/ow_content.md` |

## Baseline & Regression Tracking (`mg_baseline.json`)

`tools/qa/mg_baseline.json` records current known failures for `audit`, `bounds`, and `hud`.
- A failure present in `mg_baseline.json` is reported as **KNOWN** and does not fail the run.
- Any failure **not** in `mg_baseline.json` is reported as **NEW** and exits with code `1`.
- As phases A0.3–A2.5 resolve issues, re-run with `--update-baseline` (or delete resolved entries) until `mg_baseline.json` is empty.

## A0.4 Acceptance Contract (enforced in `mg_audit.py` & `mg_hud.py`)

1. **Clean finish:** zero page, console, HTTP, or `_simulate` errors, ending on `results`.
2. **Valid spawn:** on ground (`|spawnY - groundY| <= 1.2 m` for non-rail), not inside a collider, first target within `±35°` of initial view (unless `firstLook`).
3. **Bounds:** player cannot leave play space or fall below `spawnY - 3 m` (unless rail/ride).
4. **Visibility:** `neverVisible === 0` (every non-penalty target seen with line of sight while alive).
5. **Stars:** enabled via `--check-stars` once `qaBot` hooks exist (`>= 3★` on golden bot).
6. **Results integrity:** `shotHits <= shots`, `accuracy <= 100%`, `kills <= spawned` (unless `resultTargets: false`), non-zero score on hits (unless `timeScore`).
7. **HUD:** enforced by `mg_hud.py` (no central `30% x 30%` crosshair safe-zone intersection, no `> 4 px` widget overlap).
8. **Performance & GPU:** `p95 _simulate <= 8.0 ms`, flat GPU geometry/texture counts after exit.

---

## Triage Ledger (populated in Phase A0.3)

Every flag from the initial A0 baseline audit, `docs/PLAN_OWRPG_AND_MINIGAMES.md` "Verify first" list, and 3-seed `qaBot` triage across all 63 mini-games (`tools/qa/out/mg_audit.md` + real-time screenshots in `tools/qa/out/triage/`):

| Course | Flag | Verdict | Cause | Fix Phase |
|---|---|---|---|---|
| `range_day` | `kills_gt_spawned` (`94/88`) | Fixed-in-A1 | `bonus: true` split into `bonusSpawned` / `bonusKills` (`MinigameCore.js`) | — |
| `coaster` | `kills_gt_spawned` (`77/72`), `first_target_bearing` (`162°`) | Fixed-in-A1 (`spawned`) / Confirmed bug (`bearing`) | Bonus chests split in A1; winding coaster track spawns initial target behind initial camera heading | A2.1 |
| `temple_run` | `kills_gt_spawned` (`72/68`) | Fixed-in-A1 | Bonus Golden Idols split into `bonusSpawned` / `bonusKills` (`MinigameCore.js`) | — |
| `skeet` | `first_target_bearing` (`37°`) | Confirmed bug | Initial clay pigeons launch across angled wings slightly outside 35° forward cone on certain seeds | A2.1 |
| `bandit_town` | `never_visible` (`7/62`) | Confirmed bug | Outlaws in upper/porch slots and behind wagon props stay occluded from spawn (`TargetCoursesA.js` slot placement) | A2.1 |
| `drone_swarm` | `kills_gt_spawned` (`74/70`) | Fixed-in-A1 | Bonus golden drones split into `bonusSpawned` / `bonusKills` (`MinigameCore.js`) | — |
| `sniper_ridge` | `spawn_in_collider` (`1`), `never_visible` (`1/41`) | Confirmed bug | Shooting booth right wall overlaps player spawn cylinder (`TargetCoursesB.js:244`); 1 ridge spot lies below terrain crest | A2.1 |
| `heli_gunner` | Early end (`4.2s`, `0 pts`) when idle; `never_visible` (`8/73`), `first_target_bearing` (`121°`) | Not-a-bug (early end) / Confirmed bug (`never_visible`) | Early end is real chopper destruction by 4 Rocketeers (`TargetCoursesB.js:988`); `qaBot` survives full `59s` (`15,240 pts 3★`). Buildings occlude ground targets & initial flank spawn | A2.1 |
| `balloon_fest` | `kills_gt_spawned` (`140/137`) | Fixed-in-A1 | Bonus gold balloons split into `bonusSpawned` / `bonusKills` (`MinigameCore.js`) | — |
| `killhouse_blitz` | `never_visible` (`1/66`) | Confirmed bug | Doorway/crate targets occlude LOS along rail path (`TargetCoursesB.js:1372-1389`) | A2.1 |
| `beat_drop` | Low bot score (`4,720 pts`) in baseline | Not-a-bug | Default aimbot fired too early (`OFF`, breaking combo); `qaBot` timing within `±0.05*W` reaches `73,950 pts 3★` (`94% acc`, PASS) | — |
| `one_mag` | Ended early at `30.8s`, missed targets | Not-a-bug | `OUT OF AMMO` fail state when wasting 30 rounds (`TargetCoursesC.js:703`); `qaBot` achieves `42,500 pts 4★` (`30/30`, `100% acc`, PASS) | — |
| `outlaw_pursuit` | `never_visible` (`4/37`), `zero_score_from_hits`, `first_target_bearing` (`107°`) | Confirmed bug | Trail hills/rocks cause misses and occluded ambushers behind terrain (`TargetCoursesC.js:734+`) | A2.1 |
| `mansion_raid` | Timed out at `90s` (idle); `never_visible` (`3/11` -> `1/11`) | Fixed-in-A1 (`worldCenter`) / Confirmed bug (`nv=1`) | Geometric `Target.worldCenter()` cut `nv` from 3 to 1; remaining 1 room/furniture occlusion stays for A2.1 | A2.1 |
| `quickdraw` | `no_results` at `90s` (`0 pts 0★`) | Confirmed bug | Round reaction timer reads `performance.now()` (`ArcadeHall.js:307,316`) instead of sim clock `S.t`, freezing round progression in deterministic step mode; `TOO SLOW` + winner text also overlap | A2.2 |
| `cab_wild_hunt` | `0 score` in baseline | Not-a-bug / Registered in A1 | Default aimbot aimed at cabinet frame instead of 2D canvas sprites; `qaBot` scores `21,042 pts 4★` (`61/61`, PASS); entities registered via `S.registerTarget` | — |
| `cab_night_terrors` | Ended early + `0 score` in baseline | Not-a-bug / Registered in A1 | Zombies drain 3 lives if unshot (`ArcadeHall.js:683,697`); `qaBot` scores `27,213 pts 4★` (`51/51`, PASS); entities registered via `S.registerTarget` | — |
| `ball_brawl` | Early ring-out (`9.5s`) when idle; `no_results` at `90s` (`0★`) with bot | Fixed-in-A1 (punch score & `registerTarget`) / Confirmed bug (duration) | Added punch `S.award(50/100)` & rival `S.registerTarget` in A1 (`A0.4.6` cleared); `duration: 0` uses `90s` untimed cap while internal timeout is `150s` (`ArcadeHall2.js:154,289`) | A2.2 |
| `aim_lab` | `no_results` (`1,510 pts 0★`), `never_visible` (`1/4`), stochastic `first_target_bearing` (`37.9°`) | Confirmed bug | Flick respawn uses `setTimeout(..., 0)` (`ArcadeHall2.js:836`) and stalls between kills; unseeded `Math.random()` spawn X can exceed `35°` | A2.2 |
| `bottle_juggler` | `kills_gt_spawned` (`74/0`) | Fixed-in-A1 | Set `def.resultTargets = false` & removed `S.kills++` on juggles (`ArcadeHall3.js:140,230`) -> `PASS` | — |
| `color_lock` | `kills_gt_spawned` (`146/0`), `no_results` at `68s` (`0★`) | Fixed-in-A1 (`spawned`) / Confirmed bug (`timer`) | Non-skull panels counted in `S.spawned` with `noExpirePenalty: true`; Wildcard Prisms subtracting `S.t -= 2.0` (`ArcadeHall3.js:523`) remains for A2.2 | A2.2 |
| `number_crunch` | `kills_gt_spawned` (`151/0`) | Fixed-in-A1 | Removed `bonus: true` on sequential balloons (`ArcadeHall3.js:663`) -> `PASS` | — |
| `echo_panels` | `kills_gt_spawned` (`16/0`) | Fixed-in-A1 | Set `def.resultTargets = false` & removed `S.kills++` on round clear (`ArcadeHall3.js:729`) -> `PASS` | — |
| `switchyard` | `0 score` in baseline; `kills_gt_spawned` (`38/0`) | Fixed-in-A1 | Registered spawned mine carts via `S.registerTarget(cart)` (`ArcadeHall3.js:959`) -> `PASS` | — |
| `starfall_shield` | `kills_gt_spawned` (`120/0`) | Fixed-in-A1 | Removed `bonus: true` on meteors/fragments (`ArcadeHall4.js:70`) -> `PASS` (occasional edge meteor `nv=2` tracked in baseline) | — |
| `fishing_hole` | `kills_gt_spawned` (`88/0`); stochastic `never_visible` (`1/86`) | Fixed-in-A1 (`spawned`) / Confirmed bug (`nv`) | Registered water surface & replaced `bonus: true` with `penalty` on boots/puffers (`ArcadeHall4.js:387,444`); 1 random leaping fish can briefly dip behind shore boulders | A2.2 |
| `paint_wars` | Low score (`0★`, `7,170 pts`) | Confirmed bug | Set `resultTargets: false` & registered wall in A1; scoring vs `stars: [35..80]%` calibration remains (`ArcadeHall4.js:589,666-668`) | A2.2 |
| `safe_cracker` | `0 score` in baseline; `kills_gt_spawned` (`7/0`) | Fixed-in-A1 | Registered dial entity & each safe via `S.registerTarget` (`ArcadeHall4.js:804,810`) -> `PASS` | — |
| `sr_gauntlet` | `no_results` (`90s`), `never_visible` (`19/42`), `kills_gt_spawned` (`4/0`), `zero_score_from_hits` | Fixed-in-A1 (`spawned` & `timeScore`) / Confirmed bug (zones/LOS) | `SR.spawnZ` registers zombies & `SR.define` sets `timeScore: true`; zone barriers & cover LOS remain for A2.3 | A2.3 |
| `sr_outposts` | `first_target_bearing` (`78°`), `never_visible` (`2/21`), `kills_gt_spawned` (`14/0`), `zero_score_from_hits` | Fixed-in-A1 (`spawned` & `timeScore`) / Confirmed bug (LOS/bearing) | `SR.spawnZ` & `timeScore: true` fixed in A1; hills/outpost LOS & wide initial bearing remain for A2.3 | A2.3 |
| `sr_chase` | `kills_gt_spawned` (`1/0`), `zero_score_from_hits` (`107 hits`) | Fixed-in-A1 | Removed `bonus: true` on getaway cars, routed chrono crystals to `S.recordKill`, & added `timeScore: true` -> `PASS` | — |
| `sr_splitter` | `never_visible` (`3/5`), `kills_gt_spawned` (`2/0`), `zero_score_from_hits` | Fixed-in-A1 (`spawned` & `timeScore`) / Confirmed bug (`clampCircle`) | `SR.clampCircle` (`SpeedRuns.js:1066`) mutates input and returns `boolean`, so splits spawn at `(0,0,0)` inside the central pillar | A2.3 |
| `sr_skysnipers` | `kills_gt_spawned` (`3/0`) | Fixed-in-A1 | Removed `bonus: true` on planes & routed chrono stars via `S.recordKill` -> `PASS` | — |
| `sr_last50` | `never_visible` (`3-11/31`), `kills_gt_spawned` (`26/0`), `zero_score_from_hits` | Fixed-in-A1 (`spawned` & `timeScore`) / Confirmed bug (LOS/ammo) | Tombstones/crypts block LOS & headshot-only 52-round limit remain (`OUT OF AMMO`) | A2.3 |
| `sr_freefall` | `kills_gt_spawned` (`14/0`) | Fixed-in-A1 | Removed `bonus: true` on foes, routed chrono stars via `S.recordKill`, & rotated ring by `-Math.PI/2` (`SpeedRuns2.js:972`) -> `PASS` | — |
| `sr_ninja` | `kills_gt_spawned` (`8/0`) | Fixed-in-A1 | Removed `bonus: true` on guards & centered guard #0 at `(0,4)` (`SpeedRuns3.js:248`) -> `PASS` | — |
| `sr_hydra_dragon` | `first_target_bearing` (`42-167°`), `kills_gt_spawned` (`3/0`) | Fixed-in-A1 | Removed `bonus: true` on dragon heads (`SpeedRuns3.js:994`); 3-seed audit -> `PASS` | — |
| `fun_master_zombie` | Early death (`9.5s`), `never_visible` (`2/4`) | Not-a-bug (early end) / Confirmed bug (`nv`) | Closed gate & bastion walls hide `2/4` defenders behind wall geometry (`FunGamesA.js`) | A2.5 |
| `fun_360_trickshot` | `A0.4.3_fell` (`minY=0, spawnY=26.14`) | Fixed-in-A0 | False positive: skydiving off 26m launch pad to `y=0` is intended (`mg_audit.py:443` now checks `min(0, sp['y']) - 3.0`). `qaBot` achieves `12,950 pts 4★` (PASS) | — |
| `fun_final_fantasy` | `no_results` at `90s` (`0 pts 0★`) | Confirmed bug | Enemy registered in A1; battle enemy turn uses `setTimeout(..., 340)` (`FunGamesC.js:833`), deadlocking turn resolution inside deterministic sync loop | A2.5 |
| `fun_inspection` | `no_results` at `180s` (`0★`, `102,750 pts`) | Confirmed bug | Infected targets non-bonus in A1; `duration: 600` exceeds 180s contract cap (`FunGamesC.js:1022`) | A2.5 |
| `fun_prophunt` | `never_visible` (`1/14`), `kills_gt_spawned` (`10/0`), `first_target_bearing` (`61°` seed 1) | Fixed-in-A1 (`spawned`) / Confirmed bug (`nv`, `bearing`) | Mimics vs `penalty` decoys split in A1 (`10/10` busted `4★`); remaining `nv=1` shelf/floor overlap & unseeded `Math.random()` room placement (`A1.9`/`A2.5`) | A2.5 |
| `fun_kaiju` | Crash `st.damage is not a function`, `no_results` (`180s`), `kills_gt_spawned` (`22/0`) | Fixed-in-A1 | Added `Target.damage()` (`MinigameCore.js`), removed `bonus: true` on city/units/mecha, added `S.kills++` on Mecha-Titan -> `26,409 pts 4★ PASS` | — |
| `fun_bumper_derby` | Early death (`4.2s`) when idle | Fixed-in-A1 / Not-a-bug | Registered rivals via `S.registerTarget` in A1; `qaBot` knocks out rivals (`12,770 pts 4★ PASS`) | — |
| `fun_combat_kitchen` | `first_target_bearing` (`66-82°`) | Not-a-bug / Confirmed UX | Wide kitchen stations spawn pests/crates outside initial 35° forward cone (`qaBot` serves & clears `36,831 pts 4★`) | A2.5 (`firstLook`) |
| `fun_sky_pirate` | Early death (`20s`) when idle | Not-a-bug | Idle captain killed by boarders & zeppelins (`FunGamesE.js:1871`); `qaBot` clears `9,180 pts 3★` (`100% acc`, PASS) | — |
| `fun_toy_war` | Early loss, `first_target_bearing` (`43°`), `never_visible` (`1-4/6`) | Not-a-bug (loss) / Confirmed bug (`nv`) | Toy shelves/blocks occlude parachuting/roaming tan units (`FunGamesF.js`), `qaBot` reaches `4,500 pts 1★` | A2.5 |
| `fun_chess_fps` | Early checkmate (`20s`) when idle | Not-a-bug | Idle player loses White King to advancing Black pieces; `qaBot` checkmates Obsidian King (`10,270 pts 3★`, PASS) | — |
| `fun_ghost_hunters` | Early slimed (`22s`) when idle; `kills_gt_spawned` (`9/0`) | Fixed-in-A1 | Registered custom ghosts via `S.registerTarget` (`FunGamesF.js:1327`) -> `9,675 pts 3★ PASS` | — |
| `fun_colosseum` | Early death (`25s`) when idle; `first_target_bearing` (`69-115°`) | Not-a-bug | Circular arena spawns gladiators around perimeter; `qaBot` slays Spartacus Rex (`17,703 pts 4★`) | A2.5 (`firstLook`) |
| `fun_orbital_breach` | Crash `weldingTarget.coreMat.setHex is not a function`, `first_target_bearing` (`35-109°`) | Fixed-in-A1 (`crash` & `spawned`) / Confirmed UX (`bearing`) | Fixed `coreMat.color.setHex` (`FunGamesG.js:1099`) & split O2 canisters cleanly; remaining wide ring bearing stays for `A1.9`/`A2.5` (`firstLook`) | A2.5 (`firstLook`) |
| `fun_abyssal_mech` | Early implosion (`28s`) when idle | Not-a-bug | Idle player lets beasts implode dome; `qaBot` slays Kraken (`15,113 pts 4★`, PASS) | — |
| `fun_dino_safari` | Crash `orbMat.setHex is not a function` (`FunGamesH.js:1042,1237`) | Fixed-in-A1 (`crash`) / Confirmed bug (`nv=1` seed 3) | Fixed `orbMat.color.setHex` (`22,125 pts 4★`); full 3-seed completion exposed occasional `nv=1/21` raptor behind trees on seed 3 | A2.5 |
| `fun_castle_siege` | Early breach (`26s`) when idle | Not-a-bug | Idle defender lets sappers/siege rams destroy gate; `qaBot` holds gate & slays Warlord Grimjaw (`20,225 pts 4★`, PASS) | — |
| `fun_hoverbike_highway` | Crash `b.tgt.damage is not a function` (`FunGamesI.js:255`) | Fixed-in-A1 | Added `Target.damage()` (`MinigameCore.js`) -> `25,165 pts 4★ PASS` | — |
| `fun_pinball_arena` | `no_results` / `never_visible` (`6/15`) | Confirmed bug | Plunger divider wall at `x=14.2` (`z=-17..25`) blocks spawn view of M-A-G-I-C letters & balls (`FunGamesI.js:562`) | A2.5 |
| `boss_rush` | Early death (`18.6s`, `0 pts`); `no_results` at `90s` with bot | Not-a-bug | 15+ back-to-back bosses intentionally exceed `90s` untimed audit cap (`duration: 0`); `qaBot` achieves `94% acc` & `5,000 pts` | — |

## Course Ledger (populated in Phase A2)

| Course | Fixes Made | Golden-Bot Median | New Star Thresholds | Notes |
|---|---|---|---|---|
| — | — | — | — | — |

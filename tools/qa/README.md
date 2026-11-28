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
| `range_day` | `kills_gt_spawned` (`94/88`) | Confirmed bug | `bonus: true` omits `S.spawned++` in `Target` constructor (`MinigameCore.js:443`) while hits increment `S.kills++` (`MinigameCore.js:556`) | A1 |
| `coaster` | `kills_gt_spawned` (`77/72`), `first_target_bearing` (`162°`) | Confirmed bug | Bonus chests omit `S.spawned++` (`MinigameCore.js:443`); winding coaster track spawns initial target behind initial camera heading | A1 / A2.1 |
| `temple_run` | `kills_gt_spawned` (`72/68`) | Confirmed bug | Bonus Golden Idols omit `S.spawned++` (`MinigameCore.js:443`, `TargetCoursesA.js:930`) | A1 |
| `skeet` | `first_target_bearing` (`37°`) | Confirmed bug | Initial clay pigeons launch across angled wings slightly outside 35° forward cone on certain seeds | A2.1 |
| `bandit_town` | `never_visible` (`7/62`) | Confirmed bug | Outlaws in upper/porch slots and behind wagon props stay occluded from spawn (`TargetCoursesA.js` slot placement) | A2.1 |
| `drone_swarm` | `kills_gt_spawned` (`74/70`) | Confirmed bug | Bonus golden drones omit `S.spawned++` (`MinigameCore.js:443`) | A1 |
| `sniper_ridge` | `spawn_in_collider` (`1`), `never_visible` (`1/41`) | Confirmed bug | Shooting booth right wall overlaps player spawn cylinder (`TargetCoursesB.js:244`); 1 ridge spot lies below terrain crest | A2.1 |
| `heli_gunner` | Early end (`4.2s`, `0 pts`) when idle; `never_visible` (`8/73`), `first_target_bearing` (`121°`) | Not-a-bug (early end) / Confirmed bug (`never_visible`) | Early end is real chopper destruction by 4 Rocketeers (`TargetCoursesB.js:988`); `qaBot` survives full `59s` (`15,240 pts 3★`). Buildings occlude `8/73` ground targets & initial flank spawn | A2.1 |
| `balloon_fest` | `kills_gt_spawned` (`140/137`) | Confirmed bug | Bonus gold balloons omit `S.spawned++` (`MinigameCore.js:443`) | A1 |
| `killhouse_blitz` | `never_visible` (`1/66`) | Confirmed bug | Doorway/crate targets occlude LOS along rail path (`TargetCoursesB.js:1372-1389`) | A2.1 |
| `beat_drop` | Low bot score (`4,720 pts`) in baseline | Not-a-bug | Default aimbot fired too early (`OFF`, breaking combo); `qaBot` timing within `±0.05*W` reaches `73,950 pts 3★` (`94% acc`, PASS) | — |
| `one_mag` | Ended early at `30.8s`, missed targets | Not-a-bug | `OUT OF AMMO` fail state when wasting 30 rounds (`TargetCoursesC.js:703`); `qaBot` achieves `42,500 pts 4★` (`30/30`, `100% acc`, PASS) | — |
| `outlaw_pursuit` | `never_visible` (`4/37`), `zero_score_from_hits`, `first_target_bearing` (`107°`) | Confirmed bug | Trail hills/rocks & `Target.worldCenter()` feet offset cause misses (`5% acc`) and occluded ambushers behind terrain (`TargetCoursesC.js:734+`) | A2.1 |
| `mansion_raid` | Timed out at `90s` (idle); `never_visible` (`3/11`) | Not-a-bug (timeout) / Confirmed bug (`ringCenter` & room LOS) | Player must walk room-to-room via doors; `qaBot` clears all rooms (`9,245 pts 3★` in `25.5s`). Remaining `nv=3/11` caused by unpopulated `ringCenter` (`Target.worldCenter()` raycasts feet behind furniture) | A1 / A2.1 |
| `quickdraw` | `no_results` at `90s` (`0 pts 0★`) | Confirmed bug | Round reaction timer reads `performance.now()` (`ArcadeHall.js:307,316`) instead of sim clock `S.t`, freezing round progression in deterministic step mode; `TOO SLOW` + winner text also overlap | A2.2 |
| `cab_wild_hunt` | `0 score` in baseline | Not-a-bug | Default aimbot aimed at cabinet frame instead of 2D canvas sprites; `qaBot` scores `21,042 pts 4★` (`61/61`, PASS) | — |
| `cab_night_terrors` | Ended early + `0 score` in baseline | Not-a-bug | Zombies drain 3 lives if unshot (`ArcadeHall.js:683,697`); `qaBot` scores `27,213 pts 4★` (`51/51`, PASS) | — |
| `ball_brawl` | Early ring-out (`9.5s`) when idle; `no_results` at `90s` (`0★`) with bot | Not-a-bug (ring-out) / Confirmed bug (duration cap) | Idle player gets punched off platform; active `qaBot` survives `90s` (`750 pts`). However `duration: 0` uses `90s` untimed cap while internal timeout is `150s` (`ArcadeHall2.js:154,289`) | A2.2 |
| `aim_lab` | `no_results` (`1,510 pts 0★`) + `never_visible` (`1/4`) | Confirmed bug | Flick respawn uses `setTimeout(..., 0)` (`ArcadeHall2.js:836`) and stalls between kills in sync loop | A2.2 |
| `bottle_juggler` | `kills_gt_spawned` (`74/0`) | Confirmed bug | Custom `bottles` increment `S.kills++` without `S.spawned++` (`ArcadeHall3.js:230`); `qaBot` scores `32,350 pts 4★` | A1 |
| `color_lock` | `kills_gt_spawned` (`146/0`), `no_results` at `68s` (`0★`) | Confirmed bug | Shooting Wildcard Prisms subtracts `S.t -= 2.0` (`ArcadeHall3.js:523`), delaying timer past 68s cap (`90,360 pts`, stuck `running`); bonus slots omit `S.spawned` | A1 / A2.2 |
| `number_crunch` | `kills_gt_spawned` (`151/0`) | Confirmed bug | Bonus balloons omit `S.spawned++` (`ArcadeHall3.js:638,658`); `qaBot` scores `53,352 pts 4★` (`94% acc`) | A1 |
| `echo_panels` | `kills_gt_spawned` (`16/0`) | Confirmed bug | Pads never increment `S.spawned` (`ArcadeHall3.js:776`); `qaBot` scores `138,800 pts 4★` (`100% acc`) | A1 |
| `switchyard` | `0 score` in baseline; `kills_gt_spawned` (`38/0`) | Not-a-bug (`0 score`) / Confirmed bug (`spawned`) | Idle shooting flipped switches onto TNT (`3` bank strikes); `qaBot` scores `21,460 pts 4★` (`100% acc`). Custom carts omit `S.spawned++` (`ArcadeHall3.js:944`) | A1 |
| `starfall_shield` | `kills_gt_spawned` (`120/0`) | Confirmed bug | Bonus meteors omit `S.spawned++` (`ArcadeHall4.js:70,104`); `qaBot` scores `42,135 pts 4★` | A1 |
| `fishing_hole` | `kills_gt_spawned` (`88/0`) | Confirmed bug | Fish targets increment `S.kills++` without `S.spawned++` (`ArcadeHall4.js:532`); `qaBot` scores `46,025 pts 4★` | A1 |
| `paint_wars` | Low score (`0★`, `7,170 pts`) | Confirmed bug | High score comes mostly from stunning drones (`150` pts each) while `stars: [35..80]%` checks coverage `pct` (`ArcadeHall4.js:589,666-668`); hard to reach 35%+ coverage while stunning drones | A2.2 |
| `safe_cracker` | `0 score` in baseline; `kills_gt_spawned` (`7/0`) | Not-a-bug (`0 score`) / Confirmed bug (`spawned`) | Blind shots trigger 3 alarms and jam safes (`ArcadeHall4.js:772,796`); timing-aware `qaBot` cracks safes cleanly (`20,013 pts 4★`, `100% acc`). Safes omit `S.spawned` | A1 |
| `sr_gauntlet` | `no_results` (`90s`), `never_visible` (`19/42`), `kills_gt_spawned` (`4/0`), `zero_score_from_hits` | Confirmed bug | Zone barriers & concrete cover stall progression and hide `19/42` enemies; `SpeedRuns` `SR.spawnZ` never increments `S.spawned`; fail/incomplete runs award `0` score (`timeScore` flag missing) | A1 / A2.3 |
| `sr_outposts` | `first_target_bearing` (`78°`), `never_visible` (`2/21`), `kills_gt_spawned` (`14/0`), `zero_score_from_hits` | Confirmed bug | Hills/outpost props hide waves & ambient enemies spawn wide; `SR.spawnZ` omits `S.spawned`; outpost failure leaves score `0` (`timeScore` missing) | A1 / A2.3 |
| `sr_chase` | `kills_gt_spawned` (`1/0`), `zero_score_from_hits` (`107 hits`) | Confirmed bug | Failing/timed-out chase gives `0` score (`timeScore` missing); `SR.hitZ`/custom vehicles omit `S.spawned++` | A1 / A2.3 |
| `sr_splitter` | `never_visible` (`3/5`), `kills_gt_spawned` (`2/0`), `zero_score_from_hits` | Confirmed bug | `SR.clampCircle` (`SpeedRuns.js:1066`) mutates input and returns `boolean`, so `pos.x/pos.z` become `undefined` and all splits spawn at `(0,0,0)` inside the solid central pillar | A1 / A2.3 |
| `sr_skysnipers` | `kills_gt_spawned` (`3/0`) | Confirmed bug | Plane cockpit kills increment `S.kills++` (`SpeedRuns2.js:783`) without `S.spawned++`; `qaBot` clears in `5.7s` (`350 pts 4★`) | A1 |
| `sr_last50` | `never_visible` (`3-11/31`), `kills_gt_spawned` (`26/0`), `zero_score_from_hits` | Confirmed bug | Tombstones/crypts block LOS (`3-11` enemies behind graves); headshot-only mode runs out of 50+2 rounds on body shots (`OUT OF AMMO`, `0` score); omits `S.spawned` | A1 / A2.3 |
| `sr_freefall` | `kills_gt_spawned` (`14/0`) | Confirmed bug | Wingsuit foes increment `S.kills++` (`SpeedRuns2.js:1040`) without `S.spawned++`; `qaBot` clears in `14.1s` (`1,190 pts 4★`) | A1 |
| `sr_ninja` | `kills_gt_spawned` (`8/0`) | Confirmed bug | Shuriken/assassination kills omit `S.spawned++` (`SpeedRuns3.js:454`); `qaBot` clears `4★` (`5,437 pts`) | A1 |
| `sr_hydra_dragon` | `first_target_bearing` (`42-167°`), `kills_gt_spawned` (`3/0`) | Confirmed bug | `root` spawned near `(0,0,0)` / wide dragon head sweep fails bearing check; `headsDown` omits `S.spawned++`; `qaBot` clears in `8.6s` (`640 pts 4★`) | A1 / A2.3 |
| `fun_master_zombie` | Early death (`9.5s`), `never_visible` (`2/4`) | Not-a-bug (early end) / Confirmed bug (`nv`) | Unkilled turret/humans kill player; closed gate & bastion walls hide `2/4` defenders behind wall geometry (`FunGamesA.js`) | A2.5 |
| `fun_360_trickshot` | `A0.4.3_fell` (`minY=0, spawnY=26.14`) | Fixed-in-A0 | False positive: skydiving off 26m launch pad to `y=0` is intended (`mg_audit.py:443` now checks `min(0, sp['y']) - 3.0`). `qaBot` achieves `12,950 pts 4★` (PASS) | — |
| `fun_final_fantasy` | `no_results` at `90s` (`0 pts 0★`) | Confirmed bug | Battle enemy turn uses `setTimeout(..., 340)` (`FunGamesC.js:833`), deadlocking turn resolution inside deterministic sync loop | A2.5 |
| `fun_inspection` | `no_results` at `180s` (`0★`, `102,750 pts`) | Confirmed bug | `duration: 600` (10 min) exceeds 180s contract cap (`FunGamesC.js:1022`) and lacks early-completion win condition; thermometer toast overlaps HUD | A2.5 |
| `fun_prophunt` | `never_visible` (`3/48`), `kills_gt_spawned` (`10/0`) | Confirmed bug | `qaBot` busts all `10/10` mimics in `7.0s` (`16,994 pts 4★`); `bonus: true` omits `S.spawned` and 2–3 props spawn inside shelves/floor `ringCenter=(0,0,0)` | A1 / A2.5 |
| `fun_kaiju` | Crash `st.damage is not a function`, `no_results` (`180s`), `kills_gt_spawned` (`22/0`) | Confirmed bug | `st.damage` called on plain station object (`FunGamesD.js:1198` -> `Target.damage` missing); missing duration cap / `spawned` count (`16,870 pts`) | A1 |
| `fun_bumper_derby` | Early death (`4.2s`) when idle | Not-a-bug | Open rim gap #4 behind spawn eliminates idle car; `qaBot` knocks out rivals (`5,380 pts 2★`, survives `48s` -> PASS) | — |
| `fun_combat_kitchen` | `first_target_bearing` (`66-82°`) | Not-a-bug / Confirmed UX | Wide kitchen stations spawn pests/crates outside initial 35° forward cone (`qaBot` serves & clears `12,630 pts 4★`) | — (mark `firstLook` in A2.5) |
| `fun_sky_pirate` | Early death (`20s`) when idle | Not-a-bug | Idle captain killed by boarders & zeppelins (`FunGamesE.js:1871`); `qaBot` clears `9,650 pts 3★` (`100% acc`, PASS) | — |
| `fun_toy_war` | Early loss, `first_target_bearing` (`43°`), `never_visible` (`1-4/6`) | Not-a-bug (loss) / Confirmed bug (`nv`) | Idle HQ gets overrun; toy shelves/blocks occlude parachuting/roaming tan units (`FunGamesF.js`), `qaBot` reaches `4,500 pts 1★` | A2.5 |
| `fun_chess_fps` | Early checkmate (`20s`) when idle | Not-a-bug | Idle player loses White King to advancing Black pieces; `qaBot` checkmates Obsidian King (`9,790 pts 3★`, PASS) | — |
| `fun_ghost_hunters` | Early slimed (`22s`) when idle; `kills_gt_spawned` (`9/0`) | Not-a-bug (death) / Confirmed bug (`spawned`) | Idle player killed by ectoplasm bolts; `qaBot` captures `9` ghosts & Boss Voltaire (`10,760 pts 3★`, `100% acc`). Custom ghosts omit `S.spawned++` (`FunGamesF.js:1335`) | A1 |
| `fun_colosseum` | Early death (`25s`) when idle; `first_target_bearing` (`69-115°`) | Not-a-bug | Circular arena spawns gladiators around perimeter; `qaBot` slays Spartacus Rex (`18,300 pts 4★`) | — (mark `firstLook` in A2.5) |
| `fun_orbital_breach` | Crash `weldingTarget.coreMat.setHex is not a function`, `first_target_bearing` (`35-109°`) | Confirmed bug | **NEW CRASH** in `FunGamesG.js:1082` (`weldingTarget.coreMat.setHex` missing `.color`); `qaBot` still reaches `47,634 pts 4★` (`34/34`) | A1 |
| `fun_abyssal_mech` | Early implosion (`28s`) when idle | Not-a-bug | Idle player lets beasts implode dome; `qaBot` slays Kraken (`16,825 pts 4★`, PASS) | — |
| `fun_dino_safari` | Crash `orbMat.setHex is not a function` (`FunGamesH.js:1042,1219`) | Confirmed bug | High-voltage 10kV capacitor calls `orbMat.setHex(...)` on `MeshBasicMaterial` instead of `.color.setHex(...)` (`FunGamesH.js:1042`); `qaBot` reaches `22,570 pts 4★` | A1 |
| `fun_castle_siege` | Early breach (`26s`) when idle | Not-a-bug | Idle defender lets sappers/siege rams destroy gate; `qaBot` holds gate & slays Warlord Grimjaw (`10,923 pts 3★`, PASS) | — |
| `fun_hoverbike_highway` | Crash `b.tgt.damage is not a function` (`FunGamesI.js:255`) | Confirmed bug | **NEW CRASH** on EMP surge `[F]`: calls `b.tgt.damage(...)` instead of taking damage / `hitTarget` on `Target` (`FunGamesI.js:255`); `qaBot` reaches `21,130 pts 4★` | A1 |
| `fun_pinball_arena` | `no_results` / `never_visible` (`6/15`) | Confirmed bug | Plunger divider wall at `x=14.2` (`z=-17..25`) blocks spawn view of M-A-G-I-C letters & balls (`FunGamesI.js:562`); clearing plunger yields `45,350-50,525 pts 4★` | A2.5 |
| `boss_rush` | Early death (`18.6s`, `0 pts`); `no_results` at `90s` (`4,000 pts 1★`) with bot | Not-a-bug | 15+ back-to-back bosses intentionally exceed `90s` untimed audit cap (`duration: 0`); `qaBot` achieves `94% acc` & `4,000 pts 1★` (4 bosses down inside 90s) | — |

## Course Ledger (populated in Phase A2)

| Course | Fixes Made | Golden-Bot Median | New Star Thresholds | Notes |
|---|---|---|---|---|
| — | — | — | — | — |

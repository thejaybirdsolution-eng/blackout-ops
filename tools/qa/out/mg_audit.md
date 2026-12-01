# Minigame Audit (`mg_audit.py`)

- **Courses run:** 63
- **Seeds per course:** 1
- **Passing:** 43/63
- **NEW failures vs baseline:** 0
- **KNOWN failures (in baseline):** 20
- **FIXED since baseline:** 11

| # | Course | Cat | Probe (score · stars · kills/spawned · acc) | Never-Vis | Final | p95 (ms) | Contract Flags |
|---|---|---|---|---|---|---|---|
| 1 | `range_day` | target | 12560 pts · 2★ · 82/88 · acc 59% | 0 | results (61.83s) | 0.60 | PASS |
| 2 | `coaster` | target | 9876 pts · 2★ · 71/72 · acc 23% | 0 | results (61.83s) | 0.30 | A0.4.2_first_target_bearing(162.45deg>35) |
| 3 | `temple_run` | target | 9528 pts · 2★ · 67/68 · acc 37% | 0 | results (61.83s) | 0.50 | PASS |
| 4 | `skeet` | target | 6250 pts · 2★ · 23/50 · acc 38% | 0 | results (61.83s) | 0.20 | PASS |
| 5 | `bandit_town` | target | 4580 pts · 1★ · 42/59 · acc 63% | 6 | results (61.83s) | 0.40 | A0.4.4_never_visible(6/62) |
| 6 | `drone_swarm` | target | 12860 pts · 2★ · 70/70 · acc 56% | 0 | results (61.83s) | 0.50 | PASS |
| 7 | `sniper_ridge` | target | 15314 pts · 4★ · 37/41 · acc 46% | 1 | results (61.83s) | 0.20 | A0.4.2_spawn_in_collider(1); A0.4.4_never_visible(1/41) |
| 8 | `heli_gunner` | target | 15550 pts · 3★ · 36/61 · acc 13% | 3 | results (59.03s) | 0.50 | A0.4.2_first_target_bearing(121.33deg>35); A0.4.4_never_visible(3/73) |
| 9 | `balloon_fest` | target | 20900 pts · 3★ · 137/137 · acc 58% | 0 | results (61.83s) | 0.30 | PASS |
| 10 | `killhouse_blitz` | target | 9380 pts · 3★ · 59/64 · acc 41% | 1 | results (61.83s) | 0.40 | A0.4.4_never_visible(1/66) |
| 11 | `beat_drop` | target | 80400 pts · 3★ · 114/118 · acc 97% | 0 | results (62.83s) | 0.40 | PASS |
| 12 | `one_mag` | target | 36250 pts · 3★ · 29/29 · acc 97% | 0 | results (29.7s) | 0.20 | PASS |
| 13 | `outlaw_pursuit` | target | 0 pts · 0★ · 3/31 · acc 3% | 0 | results (61.83s) | 0.60 | A0.4.2_first_target_bearing(105.04deg>35); A0.4.6_zero_score_from_hits(3hits) |
| 14 | `mansion_raid` | target | 7544 pts · 2★ · 12/12 · acc 21% | 1 | results (29.33s) | 0.40 | A0.4.4_never_visible(1/12) |
| 15 | `sweetheart_shore` | target | 37389 pts · 4★ · 48/48 · acc 54% | 0 | results (61.83s) | 0.60 | PASS |
| 16 | `whack_a_mole` | target | 17600 pts · 4★ · 81/92 · acc 81% | 0 | results (61.83s) | 1.00 | PASS |
| 17 | `quickdraw` | arcade | 0 pts · 0★ · 0/1 · acc 0% | 0 | running (90s) | 0.30 | A0.4.1_no_results(state=running,t=90s) |
| 18 | `cab_wild_hunt` | arcade | 20564 pts · 4★ · 61/61 · acc 56% | 0 | results (61.83s) | 0.60 | PASS |
| 19 | `cab_night_terrors` | arcade | 31730 pts · 4★ · 51/51 · acc 59% | 0 | results (61.83s) | 0.60 | PASS |
| 20 | `ball_brawl` | arcade | 900 pts · 0★ · 0/9 · acc — | 0 | results (22.1s) | 0.70 | PASS |
| 21 | `aim_lab` | arcade | 1510 pts · 0★ · 2/2 · acc 10% | 1 | results (61.83s) | 0.30 | A0.4.4_never_visible(1/3) |
| 22 | `contracts` | arcade | 35460 pts · 4★ · 7/131 · acc 78% | 0 | results (23.77s) | 0.50 | PASS |
| 23 | `bottle_juggler` | arcade | 18310 pts · 3★ · 0/0 · acc 27% | 0 | results (33.57s) | 0.30 | PASS |
| 24 | `color_lock` | arcade | 85530 pts · 0★ · 141/149 · acc 85% | 0 | running (68s) | 0.30 | A0.4.1_no_results(state=running,t=68s) |
| 25 | `number_crunch` | arcade | 39063 pts · 4★ · 122/132 · acc 95% | 0 | results (51.93s) | 0.40 | PASS |
| 26 | `echo_panels` | arcade | 138800 pts · 4★ · 0/0 · acc 100% | 0 | results (121.83s) | 0.20 | PASS |
| 27 | `switchyard` | arcade | 19440 pts · 4★ · 38/43 · acc 100% | 0 | results (61.83s) | 0.30 | PASS |
| 28 | `starfall_shield` | arcade | 38395 pts · 4★ · 112/140 · acc 22% | 0 | results (55.07s) | 0.50 | PASS |
| 29 | `fishing_hole` | arcade | 35204 pts · 4★ · 84/86 · acc 62% | 0 | results (61.83s) | 0.40 | PASS |
| 30 | `paint_wars` | arcade | 7170 pts · 0★ · 0/0 · acc 100% | 0 | results (61.83s) | 0.20 | PASS |
| 31 | `safe_cracker` | arcade | 22124 pts · 4★ · 7/8 · acc 100% | 0 | results (76.83s) | 0.20 | PASS |
| 32 | `sr_gauntlet` | speed | 0 pts · 0★ · 3/28 · acc 79% | 19 | results (14.8s) | 1.60 | A0.4.4_never_visible(19/42) |
| 33 | `sr_outposts` | speed | 0 pts · 0★ · 12/17 · acc 32% | 1 | results (58.33s) | 0.50 | A0.4.2_first_target_bearing(77.86deg>35); A0.4.4_never_visible(1/21) |
| 34 | `sr_chase` | speed | 0 pts · 0★ · 0/3 · acc 11% | 0 | results (71.87s) | 0.30 | PASS |
| 35 | `sr_splitter` | speed | 0 pts · 0★ · 0/1 · acc 33% | 3 | results (20.6s) | 0.50 | A0.4.4_never_visible(3/5) |
| 36 | `sr_skysnipers` | speed | 350 pts · 4★ · 3/3 · acc 75% | 0 | results (5.7s) | 0.70 | PASS |
| 37 | `sr_last50` | speed | 0 pts · 0★ · 26/28 · acc 84% | 7 | results (37.53s) | 0.50 | A0.4.2_first_target_bearing(174.51deg>35); A0.4.4_never_visible(7/32) |
| 38 | `sr_freefall` | speed | 1263 pts · 4★ · 14/14 · acc 15% | 0 | results (14.83s) | 0.60 | PASS |
| 39 | `sr_ninja` | speed | 5437 pts · 4★ · 8/18 · acc — | 0 | results (56.57s) | 0.40 | PASS |
| 40 | `sr_hydra_dragon` | speed | 640 pts · 4★ · 3/4 · acc 84% | 0 | results (8.6s) | 1.20 | PASS |
| 41 | `fun_angry_birds` | fun | 15995 pts · 4★ · 13/13 · acc 80% | 0 | results (9.17s) | 0.50 | PASS |
| 42 | `fun_master_zombie` | fun | 5713 pts · 1★ · 0/5 · acc — | 0 | results (10.23s) | 1.70 | PASS |
| 43 | `fun_snowboarding` | fun | 15004 pts · 4★ · 12/22 · acc — | 0 | results (66.03s) | 0.60 | PASS |
| 44 | `fun_360_trickshot` | fun | 12650 pts · 4★ · 5/5 · acc 63% | 0 | results (10.5s) | 1.20 | PASS |
| 45 | `fun_mario_fps` | fun | 0 pts · 0★ · 0/0 · acc — | 0 | results (45.2s) | 0.30 | PASS |
| 46 | `fun_final_fantasy` | fun | 0 pts · 0★ · 0/0 · acc — | 0 | running (90s) | 0.20 | A0.4.1_no_results(state=running,t=90s) |
| 47 | `fun_inspection` | fun | 102750 pts · 0★ · 0/0 · acc — | 0 | running (180s) | 0.30 | A0.4.1_no_results(state=running,t=180s) |
| 48 | `fun_prophunt` | fun | 17125 pts · 4★ · 10/10 · acc 84% | 1 | results (7.8s) | 2.80 | A0.4.4_never_visible(1/14) |
| 49 | `fun_kaiju` | fun | 25724 pts · 4★ · 24/32 · acc — | 0 | results (11.17s) | 2.40 | PASS |
| 50 | `fun_bumper_derby` | fun | 6880 pts · 3★ · 2/9 · acc — | 0 | results (63.5s) | 0.70 | PASS |
| 51 | `fun_combat_kitchen` | fun | 19865 pts · 4★ · 43/44 · acc 66% | 0 | results (151.83s) | 0.70 | A0.4.2_first_target_bearing(77.58deg>35) |
| 52 | `fun_sky_pirate` | fun | 5465 pts · 2★ · 8/8 · acc 100% | 0 | results (34.53s) | 0.80 | PASS |
| 53 | `fun_toy_war` | fun | 4500 pts · 1★ · 1/18 · acc 86% | 2 | results (44.4s) | 1.20 | A0.4.2_first_target_bearing(43.1deg>35); A0.4.4_never_visible(2/6) |
| 54 | `fun_chess_fps` | fun | 10225 pts · 3★ · 9/12 · acc 78% | 0 | results (17.33s) | 0.80 | PASS |
| 55 | `fun_ghost_hunters` | fun | 5955 pts · 2★ · 8/11 · acc 100% | 0 | results (28.2s) | 0.80 | PASS |
| 56 | `fun_colosseum` | fun | 19610 pts · 4★ · 17/20 · acc 61% | 0 | results (43.67s) | 1.00 | A0.4.2_first_target_bearing(77.08deg>35) |
| 57 | `fun_orbital_breach` | fun | 10390 pts · 3★ · 4/11 · acc 95% | 0 | results (23.7s) | 1.00 | PASS |
| 58 | `fun_abyssal_mech` | fun | 16215 pts · 4★ · 15/21 · acc 28% | 0 | results (49.53s) | 0.90 | PASS |
| 59 | `fun_dino_safari` | fun | 20645 pts · 4★ · 17/18 · acc 39% | 0 | results (40.83s) | 1.50 | PASS |
| 60 | `fun_castle_siege` | fun | 18728 pts · 4★ · 26/34 · acc 15% | 0 | results (63.87s) | 1.10 | PASS |
| 61 | `fun_hoverbike_highway` | fun | 20340 pts · 4★ · 16/18 · acc 35% | 0 | results (40.83s) | 0.80 | PASS |
| 62 | `fun_pinball_arena` | fun | 56725 pts · 4★ · 17/24 · acc 84% | 0 | results (15.33s) | 1.50 | PASS |
| 63 | `boss_rush` | boss | 2000 pts · 0★ · 0/0 · acc 93% | 0 | results (49.03s) | 1.00 | PASS |

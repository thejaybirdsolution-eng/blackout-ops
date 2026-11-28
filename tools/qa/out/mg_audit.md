# Minigame Audit (`mg_audit.py`)

- **Courses run:** 63
- **Seeds per course:** 1
- **Passing:** 40/63
- **NEW failures vs baseline:** 0
- **KNOWN failures (in baseline):** 23
- **FIXED since baseline:** 9

| # | Course | Cat | Probe (score · stars · kills/spawned · acc) | Never-Vis | Final | p95 (ms) | Contract Flags |
|---|---|---|---|---|---|---|---|
| 1 | `range_day` | target | 12878 pts · 2★ · 85/88 · acc 69% | 0 | results (61.83s) | 0.60 | PASS |
| 2 | `coaster` | target | 10860 pts · 2★ · 71/72 · acc 21% | 0 | results (61.83s) | 0.40 | A0.4.2_first_target_bearing(162.45deg>35) |
| 3 | `temple_run` | target | 9996 pts · 2★ · 67/68 · acc 34% | 0 | results (61.83s) | 0.50 | PASS |
| 4 | `skeet` | target | 4900 pts · 2★ · 19/50 · acc 29% | 0 | results (61.83s) | 0.40 | PASS |
| 5 | `bandit_town` | target | 4190 pts · 1★ · 39/59 · acc 56% | 6 | results (61.83s) | 0.60 | A0.4.4_never_visible(6/62) |
| 6 | `drone_swarm` | target | 12860 pts · 2★ · 70/70 · acc 55% | 0 | results (61.83s) | 0.50 | PASS |
| 7 | `sniper_ridge` | target | 16182 pts · 4★ · 39/41 · acc 47% | 1 | results (61.83s) | 0.20 | A0.4.2_spawn_in_collider(1); A0.4.4_never_visible(1/41) |
| 8 | `heli_gunner` | target | 15400 pts · 3★ · 36/60 · acc 12% | 3 | results (57.77s) | 0.60 | A0.4.2_first_target_bearing(121.34deg>35); A0.4.4_never_visible(3/72) |
| 9 | `balloon_fest` | target | 17550 pts · 3★ · 133/137 · acc 53% | 0 | results (61.83s) | 0.30 | PASS |
| 10 | `killhouse_blitz` | target | 9635 pts · 3★ · 57/64 · acc 36% | 2 | results (61.83s) | 0.40 | A0.4.4_never_visible(2/66) |
| 11 | `beat_drop` | target | 95100 pts · 4★ · 116/118 · acc 98% | 0 | results (62.83s) | 0.50 | PASS |
| 12 | `one_mag` | target | 36250 pts · 3★ · 29/29 · acc 97% | 0 | results (29.7s) | 0.30 | PASS |
| 13 | `outlaw_pursuit` | target | 160 pts · 0★ · 2/31 · acc 6% | 0 | results (61.83s) | 1.20 | A0.4.2_first_target_bearing(105.18deg>35) |
| 14 | `mansion_raid` | target | 8480 pts · 3★ · 10/10 · acc 36% | 1 | results (21.3s) | 0.40 | A0.4.4_never_visible(1/10) |
| 15 | `sweetheart_shore` | target | 37164 pts · 4★ · 48/48 · acc 54% | 0 | results (61.83s) | 1.20 | PASS |
| 16 | `whack_a_mole` | target | 16550 pts · 4★ · 82/92 · acc 76% | 0 | results (61.83s) | 0.90 | PASS |
| 17 | `quickdraw` | arcade | 0 pts · 0★ · 0/1 · acc 0% | 0 | running (90s) | 0.30 | A0.4.1_no_results(state=running,t=90s) |
| 18 | `cab_wild_hunt` | arcade | 20738 pts · 4★ · 61/61 · acc 56% | 0 | results (61.83s) | 1.40 | PASS |
| 19 | `cab_night_terrors` | arcade | 26487 pts · 4★ · 51/51 · acc 59% | 0 | results (61.83s) | 1.20 | PASS |
| 20 | `ball_brawl` | arcade | 2500 pts · 0★ · 2/9 · acc — | 0 | running (90s) | 1.20 | A0.4.1_no_results(state=running,t=90s) |
| 21 | `aim_lab` | arcade | 1510 pts · 0★ · 2/2 · acc 18% | 0 | results (61.83s) | 0.30 | A0.4.2_first_target_bearing(76.68deg>35) |
| 22 | `contracts` | arcade | 35460 pts · 4★ · 7/131 · acc 78% | 0 | results (23.77s) | 0.90 | PASS |
| 23 | `bottle_juggler` | arcade | 25965 pts · 4★ · 0/0 · acc 30% | 0 | results (30.27s) | 1.00 | PASS |
| 24 | `color_lock` | arcade | 86470 pts · 0★ · 140/154 · acc 87% | 0 | running (68s) | 0.70 | A0.4.1_no_results(state=running,t=68s) |
| 25 | `number_crunch` | arcade | 53592 pts · 4★ · 152/156 · acc 95% | 0 | results (61.83s) | 0.60 | PASS |
| 26 | `echo_panels` | arcade | 138800 pts · 4★ · 0/0 · acc 100% | 0 | results (121.83s) | 0.20 | PASS |
| 27 | `switchyard` | arcade | 17230 pts · 4★ · 37/43 · acc 100% | 0 | results (61.83s) | 0.20 | PASS |
| 28 | `starfall_shield` | arcade | 26395 pts · 4★ · 80/104 · acc 17% | 0 | results (52.7s) | 0.50 | PASS |
| 29 | `fishing_hole` | arcade | 45877 pts · 4★ · 90/91 · acc 62% | 0 | results (61.83s) | 0.40 | PASS |
| 30 | `paint_wars` | arcade | 7170 pts · 0★ · 0/0 · acc 100% | 0 | results (61.83s) | 0.20 | PASS |
| 31 | `safe_cracker` | arcade | 21321 pts · 4★ · 7/8 · acc 100% | 0 | results (76.83s) | 0.20 | PASS |
| 32 | `sr_gauntlet` | speed | 0 pts · 0★ · 4/28 · acc 98% | 20 | running (90s) | 1.00 | A0.4.1_no_results(state=running,t=90s); A0.4.4_never_visible(20/42) |
| 33 | `sr_outposts` | speed | 0 pts · 0★ · 12/17 · acc 28% | 0 | results (60.73s) | 1.00 | A0.4.2_first_target_bearing(77.87deg>35) |
| 34 | `sr_chase` | speed | 0 pts · 0★ · 0/3 · acc 12% | 0 | results (71.87s) | 0.60 | PASS |
| 35 | `sr_splitter` | speed | 0 pts · 0★ · 0/1 · acc 25% | 3 | results (20.6s) | 1.10 | A0.4.4_never_visible(3/5) |
| 36 | `sr_skysnipers` | speed | 350 pts · 4★ · 3/3 · acc 75% | 0 | results (5.7s) | 1.50 | PASS |
| 37 | `sr_last50` | speed | 0 pts · 0★ · 29/33 · acc 90% | 6 | results (40.47s) | 1.00 | A0.4.4_never_visible(6/37) |
| 38 | `sr_freefall` | speed | 1337 pts · 4★ · 14/14 · acc 14% | 0 | results (15.57s) | 1.60 | PASS |
| 39 | `sr_ninja` | speed | 5437 pts · 4★ · 8/18 · acc — | 0 | results (56.57s) | 0.80 | PASS |
| 40 | `sr_hydra_dragon` | speed | 587 pts · 4★ · 4/4 · acc 84% | 0 | results (8.07s) | 2.00 | PASS |
| 41 | `fun_angry_birds` | fun | 15995 pts · 4★ · 13/13 · acc 80% | 0 | results (9.17s) | 1.30 | PASS |
| 42 | `fun_master_zombie` | fun | 5051 pts · 1★ · 0/5 · acc — | 0 | results (9.53s) | 2.80 | PASS |
| 43 | `fun_snowboarding` | fun | 15004 pts · 4★ · 12/22 · acc — | 0 | results (66.03s) | 0.90 | PASS |
| 44 | `fun_360_trickshot` | fun | 12950 pts · 4★ · 5/5 · acc 50% | 0 | results (13.47s) | 2.10 | PASS |
| 45 | `fun_mario_fps` | fun | 0 pts · 0★ · 0/0 · acc — | 0 | results (45.2s) | 0.30 | PASS |
| 46 | `fun_final_fantasy` | fun | 0 pts · 0★ · 0/0 · acc — | 0 | running (90s) | 0.30 | A0.4.1_no_results(state=running,t=90s) |
| 47 | `fun_inspection` | fun | 102750 pts · 0★ · 0/0 · acc — | 0 | running (180s) | 0.40 | A0.4.1_no_results(state=running,t=180s) |
| 48 | `fun_prophunt` | fun | 10375 pts · 3★ · 8/10 · acc 78% | 1 | results (166.83s) | 1.00 | A0.4.2_first_target_bearing(68.5deg>35); A0.4.4_never_visible(1/14) |
| 49 | `fun_kaiju` | fun | 27800 pts · 4★ · 26/32 · acc — | 0 | results (14.77s) | 1.60 | PASS |
| 50 | `fun_bumper_derby` | fun | 12170 pts · 4★ · 5/9 · acc — | 0 | results (55.97s) | 0.70 | PASS |
| 51 | `fun_combat_kitchen` | fun | 13880 pts · 4★ · 43/44 · acc 69% | 0 | results (151.83s) | 0.60 | A0.4.2_first_target_bearing(62.08deg>35) |
| 52 | `fun_sky_pirate` | fun | 8485 pts · 3★ · 9/9 · acc 100% | 0 | results (37.33s) | 0.60 | PASS |
| 53 | `fun_toy_war` | fun | 4500 pts · 1★ · 1/18 · acc 97% | 2 | results (44s) | 0.70 | A0.4.2_first_target_bearing(43.1deg>35); A0.4.4_never_visible(2/6) |
| 54 | `fun_chess_fps` | fun | 10095 pts · 3★ · 9/12 · acc 78% | 0 | results (17.33s) | 0.90 | PASS |
| 55 | `fun_ghost_hunters` | fun | 6180 pts · 2★ · 8/11 · acc 100% | 0 | results (31.03s) | 0.50 | PASS |
| 56 | `fun_colosseum` | fun | 17998 pts · 4★ · 15/18 · acc 65% | 0 | results (39.93s) | 1.20 | PASS |
| 57 | `fun_orbital_breach` | fun | 10390 pts · 3★ · 4/11 · acc 95% | 0 | results (23.7s) | 1.50 | A0.4.2_first_target_bearing(40.06deg>35) |
| 58 | `fun_abyssal_mech` | fun | 18291 pts · 4★ · 17/21 · acc 25% | 0 | results (49.53s) | 0.50 | PASS |
| 59 | `fun_dino_safari` | fun | 20765 pts · 4★ · 16/18 · acc 38% | 0 | results (41.33s) | 0.70 | PASS |
| 60 | `fun_castle_siege` | fun | 10213 pts · 3★ · 24/35 · acc 18% | 0 | results (64.73s) | 0.50 | PASS |
| 61 | `fun_hoverbike_highway` | fun | 25045 pts · 4★ · 16/18 · acc 33% | 0 | results (41.37s) | 1.50 | PASS |
| 62 | `fun_pinball_arena` | fun | 48500 pts · 4★ · 0/10 · acc — | 6 | results (113.6s) | 0.40 | A0.4.4_never_visible(6/15) |
| 63 | `boss_rush` | boss | 5000 pts · 0★ · 0/0 · acc 92% | 0 | running (90s) | 0.80 | A0.4.1_no_results(state=running,t=90s) |

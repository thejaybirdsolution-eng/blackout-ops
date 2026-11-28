# Minigame Audit (`mg_audit.py`)

- **Courses run:** 63
- **Seeds per course:** 1
- **Passing:** 19/63
- **NEW failures vs baseline:** 0
- **KNOWN failures (in baseline):** 44
- **FIXED since baseline:** 7

| # | Course | Cat | Probe (score · stars · kills/spawned · acc) | Never-Vis | Final | p95 (ms) | Contract Flags |
|---|---|---|---|---|---|---|---|
| 1 | `range_day` | target | 13038 pts · 3★ · 93/88 · acc 66% | 0 | results (61.83s) | 0.80 | A0.4.6_kills_gt_spawned(93/88) |
| 2 | `coaster` | target | 10248 pts · 2★ · 77/72 · acc 24% | 0 | results (61.83s) | 0.40 | A0.4.2_first_target_bearing(162.45deg>35); A0.4.6_kills_gt_spawned(77/72) |
| 3 | `temple_run` | target | 9816 pts · 2★ · 74/68 · acc 32% | 0 | results (61.83s) | 0.60 | A0.4.6_kills_gt_spawned(74/68) |
| 4 | `skeet` | target | 4100 pts · 2★ · 22/50 · acc 28% | 0 | results (61.83s) | 0.40 | PASS |
| 5 | `bandit_town` | target | 4460 pts · 1★ · 43/59 · acc 65% | 6 | results (61.83s) | 0.70 | A0.4.4_never_visible(6/62) |
| 6 | `drone_swarm` | target | 12950 pts · 2★ · 74/70 · acc 57% | 0 | results (61.83s) | 0.50 | A0.4.6_kills_gt_spawned(74/70) |
| 7 | `sniper_ridge` | target | 14990 pts · 4★ · 37/41 · acc 44% | 1 | results (61.83s) | 0.30 | A0.4.2_spawn_in_collider(1); A0.4.4_never_visible(1/41) |
| 8 | `heli_gunner` | target | 16570 pts · 3★ · 53/64 · acc 14% | 6 | results (61.83s) | 0.60 | A0.4.2_first_target_bearing(121.49deg>35); A0.4.4_never_visible(6/76) |
| 9 | `balloon_fest` | target | 18400 pts · 3★ · 138/137 · acc 55% | 0 | results (61.83s) | 0.40 | A0.4.6_kills_gt_spawned(138/137) |
| 10 | `killhouse_blitz` | target | 9490 pts · 3★ · 59/64 · acc 35% | 2 | results (61.83s) | 0.40 | A0.4.4_never_visible(2/66) |
| 11 | `beat_drop` | target | 77550 pts · 3★ · 111/118 · acc 94% | 0 | results (62.83s) | 0.50 | PASS |
| 12 | `one_mag` | target | 36250 pts · 3★ · 29/29 · acc 97% | 0 | results (29.7s) | 0.50 | PASS |
| 13 | `outlaw_pursuit` | target | 160 pts · 0★ · 14/31 · acc 14% | 3 | results (61.83s) | 0.80 | A0.4.2_first_target_bearing(107.51deg>35); A0.4.4_never_visible(3/37) |
| 14 | `mansion_raid` | target | 7556 pts · 2★ · 10/10 · acc 30% | 3 | results (25s) | 0.40 | A0.4.4_never_visible(3/10) |
| 15 | `sweetheart_shore` | target | 75 pts · 0★ · 1/48 · acc 0% | 0 | results (61.83s) | 1.40 | PASS |
| 16 | `whack_a_mole` | target | 16800 pts · 4★ · 88/92 · acc 76% | 0 | results (61.83s) | 0.80 | PASS |
| 17 | `quickdraw` | arcade | 0 pts · 0★ · 0/1 · acc 0% | 0 | running (90s) | 0.30 | A0.4.1_no_results(state=running,t=90s) |
| 18 | `cab_wild_hunt` | arcade | 19489 pts · 4★ · 61/61 · acc 58% | 0 | results (61.83s) | 0.70 | PASS |
| 19 | `cab_night_terrors` | arcade | 30748 pts · 4★ · 51/51 · acc 58% | 0 | results (61.83s) | 0.60 | PASS |
| 20 | `ball_brawl` | arcade | 900 pts · 0★ · 0/0 · acc — | 0 | results (16.8s) | 0.80 | PASS |
| 21 | `aim_lab` | arcade | 1510 pts · 0★ · 2/3 · acc 11% | 0 | results (61.83s) | 0.30 | A0.4.2_first_target_bearing(98.53deg>35) |
| 22 | `contracts` | arcade | 35460 pts · 4★ · 7/131 · acc 78% | 0 | results (23.77s) | 0.80 | PASS |
| 23 | `bottle_juggler` | arcade | 20280 pts · 3★ · 63/0 · acc 29% | 0 | results (31.17s) | 0.40 | A0.4.6_kills_gt_spawned(63/0) |
| 24 | `color_lock` | arcade | 78830 pts · 0★ · 123/0 · acc 85% | 0 | running (68s) | 0.40 | A0.4.1_no_results(state=running,t=68s); A0.4.6_kills_gt_spawned(123/0) |
| 25 | `number_crunch` | arcade | 48634 pts · 4★ · 144/0 · acc 94% | 0 | results (59.83s) | 0.40 | A0.4.6_kills_gt_spawned(144/0) |
| 26 | `echo_panels` | arcade | 138800 pts · 4★ · 16/0 · acc 100% | 0 | results (121.83s) | 0.20 | A0.4.6_kills_gt_spawned(16/0) |
| 27 | `switchyard` | arcade | 16680 pts · 4★ · 37/0 · acc 100% | 0 | results (61.83s) | 0.30 | A0.4.6_kills_gt_spawned(37/0) |
| 28 | `starfall_shield` | arcade | 40000 pts · 4★ · 116/0 · acc 23% | 0 | results (55.17s) | 0.40 | A0.4.6_kills_gt_spawned(116/0) |
| 29 | `fishing_hole` | arcade | 48680 pts · 4★ · 82/0 · acc 63% | 0 | results (61.83s) | 0.40 | A0.4.6_kills_gt_spawned(82/0) |
| 30 | `paint_wars` | arcade | 7170 pts · 0★ · 0/0 · acc 100% | 0 | results (61.83s) | 0.30 | PASS |
| 31 | `safe_cracker` | arcade | 22261 pts · 4★ · 7/0 · acc 100% | 0 | results (76.83s) | 0.20 | A0.4.6_kills_gt_spawned(7/0) |
| 32 | `sr_gauntlet` | speed | 0 pts · 0★ · 5/0 · acc 58% | 20 | running (90s) | 0.80 | A0.4.1_no_results(state=running,t=90s); A0.4.4_never_visible(20/42); A0.4.6_kills_gt_spawned(5/0); A0.4.6_zero_score_from_hits(23hits) |
| 33 | `sr_outposts` | speed | 0 pts · 0★ · 12/0 · acc 33% | 0 | results (52.13s) | 0.70 | A0.4.2_first_target_bearing(77.85deg>35); A0.4.6_kills_gt_spawned(12/0); A0.4.6_zero_score_from_hits(63hits) |
| 34 | `sr_chase` | speed | 0 pts · 0★ · 2/0 · acc 14% | 0 | results (71.87s) | 0.30 | A0.4.6_kills_gt_spawned(2/0); A0.4.6_zero_score_from_hits(98hits) |
| 35 | `sr_splitter` | speed | 0 pts · 0★ · 2/0 · acc 50% | 3 | results (20.6s) | 0.50 | A0.4.4_never_visible(3/5); A0.4.6_kills_gt_spawned(2/0); A0.4.6_zero_score_from_hits(2hits) |
| 36 | `sr_skysnipers` | speed | 350 pts · 4★ · 3/0 · acc 75% | 0 | results (5.7s) | 0.70 | A0.4.6_kills_gt_spawned(3/0) |
| 37 | `sr_last50` | speed | 0 pts · 0★ · 30/0 · acc 92% | 11 | results (41.13s) | 0.50 | A0.4.2_first_target_bearing(45.68deg>35); A0.4.4_never_visible(11/39); A0.4.6_kills_gt_spawned(30/0); A0.4.6_zero_score_from_hits(46hits) |
| 38 | `sr_freefall` | speed | 1383 pts · 4★ · 14/0 · acc 13% | 0 | results (16.03s) | 0.50 | A0.4.6_kills_gt_spawned(14/0) |
| 39 | `sr_ninja` | speed | 5437 pts · 4★ · 8/0 · acc — | 0 | results (56.57s) | 0.40 | A0.4.6_kills_gt_spawned(8/0) |
| 40 | `sr_hydra_dragon` | speed | 587 pts · 4★ · 3/0 · acc 87% | 0 | results (8.07s) | 1.20 | A0.4.2_first_target_bearing(100.63deg>35); A0.4.6_kills_gt_spawned(3/0) |
| 41 | `fun_angry_birds` | fun | 15995 pts · 4★ · 13/13 · acc 80% | 0 | results (9.17s) | 0.40 | PASS |
| 42 | `fun_master_zombie` | fun | 5690 pts · 1★ · 0/5 · acc — | 2 | results (10.23s) | 1.50 | A0.4.4_never_visible(2/4) |
| 43 | `fun_snowboarding` | fun | 15004 pts · 4★ · 12/22 · acc — | 0 | results (66.03s) | 0.60 | PASS |
| 44 | `fun_360_trickshot` | fun | 12950 pts · 4★ · 5/5 · acc 50% | 0 | results (13.47s) | 1.60 | PASS |
| 45 | `fun_mario_fps` | fun | 0 pts · 0★ · 0/0 · acc — | 0 | results (45.2s) | 0.30 | PASS |
| 46 | `fun_final_fantasy` | fun | 0 pts · 0★ · 0/0 · acc — | 0 | running (90s) | 0.20 | A0.4.1_no_results(state=running,t=90s) |
| 47 | `fun_inspection` | fun | 102750 pts · 0★ · 0/0 · acc — | 0 | running (180s) | 0.30 | A0.4.1_no_results(state=running,t=180s) |
| 48 | `fun_prophunt` | fun | 16493 pts · 4★ · 10/0 · acc 88% | 2 | results (7.07s) | 2.30 | A0.4.4_never_visible(2/48); A0.4.6_kills_gt_spawned(10/0) |
| 49 | `fun_kaiju` | fun | 14035 pts · 0★ · 20/0 · acc — | 0 | running (180s) | 0.50 | A0.4.1_errors(1): _simulate: st.damage is not a function; A0.4.1_no_results(state=running,t=180s); A0.4.6_kills_gt_spawned(20/0) |
| 50 | `fun_bumper_derby` | fun | 9750 pts · 4★ · 2/0 · acc — | 0 | results (101.97s) | 0.40 | A0.4.6_kills_gt_spawned(2/0) |
| 51 | `fun_combat_kitchen` | fun | 21256 pts · 4★ · 44/44 · acc 71% | 0 | results (151.83s) | 0.40 | A0.4.2_first_target_bearing(59.19deg>35) |
| 52 | `fun_sky_pirate` | fun | 9480 pts · 3★ · 8/8 · acc 96% | 0 | results (35.43s) | 0.50 | PASS |
| 53 | `fun_toy_war` | fun | 4500 pts · 1★ · 1/18 · acc 95% | 1 | results (44.1s) | 0.50 | A0.4.2_first_target_bearing(43.01deg>35); A0.4.4_never_visible(1/6) |
| 54 | `fun_chess_fps` | fun | 9690 pts · 3★ · 8/12 · acc 73% | 0 | results (17.87s) | 0.60 | PASS |
| 55 | `fun_ghost_hunters` | fun | 10060 pts · 3★ · 9/0 · acc 100% | 0 | results (32.83s) | 0.70 | A0.4.6_kills_gt_spawned(9/0) |
| 56 | `fun_colosseum` | fun | 19546 pts · 4★ · 16/17 · acc 59% | 0 | results (38.73s) | 0.80 | A0.4.2_first_target_bearing(52.75deg>35) |
| 57 | `fun_orbital_breach` | fun | 46240 pts · 4★ · 33/34 · acc 66% | 0 | results (83.23s) | 0.30 | A0.4.1_errors(1): _simulate: weldingTarget.coreMat.setHex is not a function; A0.4.2_first_target_bearing(40.98deg>35) |
| 58 | `fun_abyssal_mech` | fun | 14890 pts · 4★ · 15/21 · acc 21% | 0 | results (49.53s) | 0.30 | PASS |
| 59 | `fun_dino_safari` | fun | 21060 pts · 4★ · 15/17 · acc 55% | 0 | results (40.23s) | 0.70 | A0.4.1_errors(1): fire: orbMat.setHex is not a function |
| 60 | `fun_castle_siege` | fun | 8759 pts · 2★ · 23/35 · acc 14% | 0 | results (65.33s) | 0.40 | PASS |
| 61 | `fun_hoverbike_highway` | fun | 21140 pts · 4★ · 16/18 · acc 35% | 0 | results (40.83s) | 1.10 | A0.4.1_errors(1): b.tgt.damage is not a function |
| 62 | `fun_pinball_arena` | fun | 45275 pts · 4★ · 0/10 · acc — | 6 | results (113.6s) | 0.40 | A0.4.4_never_visible(6/15) |
| 63 | `boss_rush` | boss | 1000 pts · 0★ · 0/0 · acc 94% | 0 | results (30.17s) | 1.00 | PASS |

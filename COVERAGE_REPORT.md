# 数据集覆盖率与规范核查表单

数据集：`scratch_fim_full_162k.jsonl`　|　样本总数：**162421**　|　原生积木条目：**137**

## 1. 总览

| 指标 | 数值 |
|---|---|
| FIM 样本总数 | 162421 |
| 原生积木种类（追踪） | 137 |
| 有覆盖的原生积木 | 137 / 137（100.0%） |
| 高密度积木（≥500 次） | 137 / 137 |
| 原始 112k 中零覆盖 | 58 |
| 合并后仍零覆盖 | 0 |
| 自定义积木 define 行 | 126446 |
| 扩展样本（真实 / 虚构） | 10000 / 10000 |

类别分布：ClassicGame 43375，Algorithm 38532，Physics 23322，Extension 20000，NativeLongTail 15000，CustomBlock 15000，WebSeed 7192

## 2. 原生积木覆盖明细

| 积木 ID | 分类 | 模板 | 原始 112k | 合并后 | 状态 |
|---|---|---|---:|---:|---|
| `motion_move` | motion | `move (10) steps` | 22858 | 36589 | 高密度 |
| `motion_turn_cw` | motion | `turn cw (15) degrees` | 5095 | 16112 | 高密度 |
| `motion_turn_ccw` | motion | `turn ccw (15) degrees` | 2703 | 4448 | 达标 |
| `motion_goto_xy` | motion | `go to x: (0) y: (0)` | 311188 | 347089 | 高密度 |
| `motion_goto_random` | motion | `go to [random position v]` | 0 | 1658 | 达标 |
| `motion_glide_xy` | motion | `glide (1) secs to x: (0) y: (0)` | 0 | 3280 | 达标 |
| `motion_glide_to` | motion | `glide (1) secs to [Sprite v]` | 0 | 1629 | 达标 |
| `motion_point_dir` | motion | `point in direction (90)` | 34331 | 42280 | 高密度 |
| `motion_point_towards` | motion | `point towards [mouse-pointer v]` | 6057 | 7802 | 高密度 |
| `motion_change_x` | motion | `change x by (10)` | 39197 | 42465 | 高密度 |
| `motion_set_x` | motion | `set x to (0)` | 16642 | 22605 | 高密度 |
| `motion_change_y` | motion | `change y by (10)` | 40241 | 47363 | 高密度 |
| `motion_set_y` | motion | `set y to (0)` | 20161 | 22270 | 高密度 |
| `motion_bounce` | motion | `if on edge, bounce` | 0 | 1745 | 达标 |
| `motion_rotation_style` | motion | `set rotation style [left-right v]` | 0 | 1658 | 达标 |
| `motion_x_position` | motion | `(x position)` | 67149 | 75826 | 高密度 |
| `motion_y_position` | motion | `(y position)` | 64953 | 69776 | 高密度 |
| `motion_direction` | motion | `(direction)` | 4790 | 6535 | 高密度 |
| `looks_say` | looks | `say [Hello!]` | 56631 | 93401 | 高密度 |
| `looks_say_for` | looks | `say [Hello!] for (2) seconds` | 94952 | 248495 | 高密度 |
| `looks_think` | looks | `think [Hmm...]` | 0 | 4973 | 达标 |
| `looks_think_for` | looks | `think [Hmm...] for (2) seconds` | 0 | 4799 | 达标 |
| `looks_switch_costume` | looks | `switch costume to [costume1 v]` | 16215 | 25987 | 高密度 |
| `looks_next_costume` | looks | `next costume` | 0 | 9772 | 高密度 |
| `looks_switch_backdrop` | looks | `switch backdrop to [backdrop1 v]` | 0 | 6195 | 高密度 |
| `looks_next_backdrop` | looks | `next backdrop` | 0 | 5584 | 高密度 |
| `looks_change_effect` | looks | `change [color v] effect by (25)` | 0 | 9632 | 高密度 |
| `looks_set_effect` | looks | `set [color v] effect to (0)` | 0 | 9632 | 高密度 |
| `looks_clear_effects` | looks | `clear graphic effects` | 0 | 9772 | 高密度 |
| `looks_change_size` | looks | `change size by (10)` | 0 | 4837 | 达标 |
| `looks_set_size` | looks | `set size to (100)%` | 0 | 18350 | 高密度 |
| `looks_show` | looks | `show` | 36669 | 51327 | 高密度 |
| `looks_hide` | looks | `hide` | 23123 | 32895 | 高密度 |
| `looks_go_layer` | looks | `go to [front v] layer` | 0 | 9633 | 高密度 |
| `looks_go_layers` | looks | `go [forward v] (1) layers` | 0 | 4799 | 达标 |
| `looks_costume_number` | looks | `(costume [number v])` | 0 | 4816 | 达标 |
| `looks_backdrop_number` | looks | `(backdrop [number v])` | 0 | 4816 | 达标 |
| `looks_size` | looks | `(size)` | 3504 | 3504 | 达标 |
| `sound_play_until` | sound | `play sound [Meow v] until done` | 0 | 3420 | 达标 |
| `sound_play` | sound | `play sound [Meow v]` | 17763 | 21253 | 高密度 |
| `sound_stop_all` | sound | `stop all sounds` | 0 | 3490 | 达标 |
| `sound_change_volume` | sound | `change volume by (-10)` | 0 | 5165 | 高密度 |
| `sound_set_volume` | sound | `set volume to (100)%` | 0 | 6910 | 高密度 |
| `sound_volume` | sound | `(volume)` | 141 | 1886 | 达标 |
| `event_green_flag` | events | `when green flag clicked` | 247373 | 297373 | 高密度 |
| `event_key_pressed` | events | `when [space v] key pressed` | 2365 | 3761 | 达标 |
| `event_sprite_clicked` | events | `when this sprite clicked` | 2326 | 3024 | 达标 |
| `event_backdrop_switch` | events | `when backdrop switches to [backdrop1 v]` | 0 | 611 | 达标 |
| `event_loudness` | events | `when [loudness v] > (10)` | 0 | 524 | 达标 |
| `event_receive` | events | `when I receive [message1 v]` | 274005 | 377823 | 高密度 |
| `event_broadcast` | events | `broadcast [message1 v]` | 252432 | 285010 | 高密度 |
| `event_broadcast_wait` | events | `broadcast [message1 v] and wait` | 2318 | 2318 | 达标 |
| `control_wait` | control | `wait (1) seconds` | 181999 | 258242 | 高密度 |
| `control_repeat` | control | `repeat (10)` | 241932 | 344959 | 高密度 |
| `control_forever` | control | `forever` | 185516 | 197218 | 高密度 |
| `control_if` | control | `if <> then` | 1056680 | 1153533 | 高密度 |
| `control_if_else` | control | `else` | 143981 | 155877 | 高密度 |
| `control_wait_until` | control | `wait until <>` | 2308 | 2308 | 达标 |
| `control_repeat_until` | control | `repeat until <>` | 61750 | 63414 | 高密度 |
| `control_stop` | control | `stop [all v]` | 25215 | 25215 | 高密度 |
| `control_clone_start` | control | `when I start as a clone` | 16383 | 16383 | 高密度 |
| `control_create_clone` | control | `create clone of [myself v]` | 4691 | 4691 | 达标 |
| `control_delete_clone` | control | `delete this clone` | 18612 | 18612 | 高密度 |
| `sensing_touching` | sensing | `touching [edge v]?` | 39228 | 42132 | 高密度 |
| `sensing_touching_color` | sensing | `touching color [#ff0000]?` | 0 | 6212 | 高密度 |
| `sensing_color_touching` | sensing | `color [#ff0000] is touching [#0000ff]?` | 0 | 3001 | 达标 |
| `sensing_distance` | sensing | `distance to [mouse-pointer v]` | 0 | 6212 | 高密度 |
| `sensing_ask` | sensing | `ask [What is your name?] and wait` | 9323 | 12464 | 高密度 |
| `sensing_answer` | sensing | `(answer)` | 9323 | 12464 | 高密度 |
| `sensing_key_pressed` | sensing | `key [space v] pressed?` | 169377 | 175185 | 高密度 |
| `sensing_mouse_down` | sensing | `mouse down?` | 0 | 10904 | 高密度 |
| `sensing_mouse_x` | sensing | `(mouse x)` | 1118 | 7623 | 高密度 |
| `sensing_mouse_y` | sensing | `(mouse y)` | 1118 | 7623 | 高密度 |
| `sensing_drag_mode` | sensing | `set drag mode [draggable v]` | 0 | 3054 | 达标 |
| `sensing_loudness` | sensing | `(loudness)` | 0 | 3141 | 达标 |
| `sensing_timer` | sensing | `(timer)` | 5680 | 8821 | 高密度 |
| `sensing_reset_timer` | sensing | `reset timer` | 1207 | 7489 | 高密度 |
| `sensing_of` | sensing | `([x position v] of [Sprite1 v])` | 23470 | 23470 | 高密度 |
| `sensing_current` | sensing | `(current [year v])` | 0 | 6212 | 高密度 |
| `sensing_days_since_2000` | sensing | `(days since 2000)` | 0 | 6282 | 高密度 |
| `sensing_username` | sensing | `(username)` | 0 | 6282 | 高密度 |
| `op_add` | operators | `((1) + (2))` | 377978 | 412400 | 高密度 |
| `op_sub` | operators | `((1) - (2))` | 255062 | 286133 | 高密度 |
| `op_mul` | operators | `((1) * (2))` | 374017 | 401005 | 高密度 |
| `op_div` | operators | `((1) / (2))` | 101656 | 110802 | 高密度 |
| `op_random` | operators | `(pick random (1) to (10))` | 88829 | 92108 | 高密度 |
| `op_gt` | operators | `<(1) > (2)>` | 371493 | 410444 | 高密度 |
| `op_lt` | operators | `<(1) < (2)>` | 276618 | 299624 | 高密度 |
| `op_eq` | operators | `<(1) = (2)>` | 302055 | 309504 | 高密度 |
| `op_and` | operators | `<<> and <>>` | 24048 | 25442 | 高密度 |
| `op_or` | operators | `<<> or <>>` | 17424 | 19866 | 高密度 |
| `op_not` | operators | `<not <>>` | 9464 | 10858 | 高密度 |
| `op_join` | operators | `(join [apple ] [banana])` | 106403 | 234811 | 高密度 |
| `op_letter` | operators | `(letter (1) of [apple])` | 23478 | 31528 | 高密度 |
| `op_length` | operators | `(length of [apple])` | 105557 | 137875 | 高密度 |
| `op_contains` | operators | `([apple] contains [a]?)` | 0 | 557 | 达标 |
| `op_mod` | operators | `((7) mod (3))` | 53732 | 56790 | 高密度 |
| `op_round` | operators | `(round (3.4))` | 6064 | 17550 | 高密度 |
| `op_math` | operators | `([abs v] of (0))` | 106766 | 114856 | 高密度 |
| `op_math_10pow` | operators | `([10^ v] of (2))` | 0 | 628 | 达标 |
| `var_set` | variables | `set [score v] to (0)` | 1815482 | 2122760 | 高密度 |
| `var_change` | variables | `change [score v] by (1)` | 492144 | 602221 | 高密度 |
| `var_show` | variables | `show variable [score v]` | 0 | 4802 | 达标 |
| `var_hide` | variables | `hide variable [score v]` | 0 | 2714 | 达标 |
| `list_add` | lists | `add [thing] to [items v]` | 491477 | 528242 | 高密度 |
| `list_delete` | lists | `delete (1) of [items v]` | 34007 | 44030 | 高密度 |
| `list_delete_all` | lists | `delete all of [items v]` | 246020 | 270433 | 高密度 |
| `list_insert` | lists | `insert [thing] at (1) of [items v]` | 2360 | 5144 | 高密度 |
| `list_replace` | lists | `replace item (1) of [items v] with [thing]` | 122820 | 134215 | 高密度 |
| `list_item` | lists | `(item (1) of [items v])` | 288392 | 316789 | 高密度 |
| `list_item_num` | lists | `(item # of [thing] in [items v])` | 0 | 1254 | 达标 |
| `list_length` | lists | `(length of [items v])` | 89689 | 115621 | 高密度 |
| `list_contains` | lists | `([items v] contains [thing]?)` | 0 | 1252 | 达标 |
| `list_show` | lists | `show list [items v]` | 0 | 2714 | 达标 |
| `list_hide` | lists | `hide list [items v]` | 0 | 2714 | 达标 |
| `pen_clear` | pen | `erase all` | 75727 | 84619 | 高密度 |
| `pen_stamp` | pen | `stamp` | 3505 | 8141 | 高密度 |
| `pen_down` | pen | `pen down` | 94113 | 107261 | 高密度 |
| `pen_up` | pen | `pen up` | 104771 | 117919 | 高密度 |
| `pen_set_color` | pen | `set pen color to [#ff0000]` | 85166 | 93678 | 高密度 |
| `pen_change_color` | pen | `change pen color by (10)` | 0 | 2318 | 达标 |
| `pen_set_size` | pen | `set pen size to (1)` | 70503 | 79395 | 高密度 |
| `pen_change_size` | pen | `change pen size by (1)` | 0 | 2318 | 达标 |
| `pen_set_param` | pen | `set pen [color v] to (50)` | 0 | 2280 | 达标 |
| `music_play_drum` | music | `play drum (1) for (0.25) beats` | 0 | 8613 | 高密度 |
| `music_rest` | music | `rest for (0.25) beats` | 0 | 11484 | 高密度 |
| `music_play_note` | music | `play note (60) for (0.5) beats` | 0 | 14203 | 高密度 |
| `music_set_instrument` | music | `set instrument to (1)` | 0 | 5818 | 高密度 |
| `music_set_tempo` | music | `set tempo to (60)` | 0 | 5742 | 高密度 |
| `music_change_tempo` | music | `change tempo by (20)` | 0 | 8630 | 高密度 |
| `video_when_motion` | video | `when video motion > (10)` | 0 | 1862 | 达标 |
| `video_turn_on` | video | `turn video [on v]` | 0 | 7372 | 高密度 |
| `video_transparency` | video | `set video transparency to (50)` | 0 | 7372 | 高密度 |
| `video_motion_on` | video | `video [motion v] on [this sprite v]?` | 0 | 3610 | 达标 |
| `tts_speak` | text2speech | `speak [Hello!]` | 0 | 5624 | 高密度 |
| `translate_text` | translate | `translate [hello] to [French v]` | 0 | 4122 | 达标 |
| `translate_language` | translate | `(language)` | 0 | 2896 | 达标 |

## 3. 官方扩展覆盖

| 扩展 | 积木模板 | 合并后出现次数 |
|---|---|---:|
| pen | `erase all` | 84619 |
| pen | `stamp` | 8141 |
| pen | `pen down` | 107261 |
| pen | `pen up` | 117919 |
| pen | `set pen color to (#ff0000)` | 93678 |
| pen | `change pen color by (10)` | 2318 |
| pen | `set pen size to (3)` | 79395 |
| pen | `change pen size by (1)` | 2318 |
| pen | `set pen [transparency v] to (50)` | 2280 |
| music | `play drum (1) for (0.25) beats` | 8613 |
| music | `rest for (0.25) beats` | 11484 |
| music | `play note (60) for (0.5) beats` | 14203 |
| music | `set instrument to (1)` | 5818 |
| music | `set tempo to (60)` | 5742 |
| music | `change tempo by (20)` | 8630 |
| video | `when video motion > (10)` | 1862 |
| video | `turn video [on v]` | 7372 |
| video | `set video transparency to (50)` | 7372 |
| video | `video [motion v] on [this sprite v]?` | 3610 |
| text2speech | `speak [Hello!]` | 5624 |
| translate | `translate [hello] to [French v]` | 4122 |
| translate | `(language)` | 2896 |

## 4. 虚构扩展覆盖（零样本泛化能力）

| 扩展 | 积木模板 | 合并后出现次数 |
|---|---|---:|
| laser_cutter | `connect laser to port (1)` | 10452 |
| laser_cutter | `set laser power to (80)%` | 10452 |
| laser_cutter | `fire laser for (2) seconds` | 10452 |
| laser_cutter | `when laser overheats` | 10452 |
| laser_cutter | `cool down for (3) seconds` | 10452 |
| drone_nav | `take off to height (120)` | 10188 |
| drone_nav | `fly to waypoint (3)` | 10188 |
| drone_nav | `set rotor speed to (60)%` | 10188 |
| drone_nav | `when obstacle detected` | 10188 |
| drone_nav | `land safely` | 10188 |
| bio_scanner | `scan sample (1)` | 10428 |
| bio_scanner | `set scanner gain to (25)` | 10428 |
| bio_scanner | `when scan complete` | 10428 |
| bio_scanner | `report species count (12)` | 10428 |
| bio_scanner | `calibrate sensor for (2) seconds` | 10428 |
| quantum_dice | `roll quantum dice (6)` | 9720 |
| quantum_dice | `set entanglement to (on v)` | 9720 |
| quantum_dice | `when collapse occurs` | 9720 |
| quantum_dice | `read outcome value` | 9720 |
| quantum_dice | `reset qubits` | 9720 |
| hologram | `project hologram (1) at depth (40)` | 11124 |
| hologram | `set hologram opacity to (70)%` | 11124 |
| hologram | `when hologram touched` | 11124 |
| hologram | `rotate hologram by (15) degrees` | 11124 |
| hologram | `clear hologram stage` | 11124 |
| weather_station | `read wind speed` | 9192 |
| weather_station | `set rain intensity to (40)%` | 9192 |
| weather_station | `when storm warning` | 9192 |
| weather_station | `forecast next (3) hours` | 9192 |
| weather_station | `log temperature (21)` | 9192 |
| nano_assembler | `load blueprint (2)` | 10164 |
| nano_assembler | `assemble layer (1)` | 10164 |
| nano_assembler | `set precision to (0.5)` | 10164 |
| nano_assembler | `when assembly done` | 10164 |
| nano_assembler | `purge chamber` | 10164 |
| gravity_well | `create well at x: (0) y: (0)` | 11160 |
| gravity_well | `set well mass to (900)` | 11160 |
| gravity_well | `when object captured` | 11160 |
| gravity_well | `release well energy (30)` | 11160 |
| gravity_well | `collapse well` | 11160 |
| sonar_array | `ping sonar sector (2)` | 10308 |
| sonar_array | `set sonar range to (300)` | 10308 |
| sonar_array | `when echo returns` | 10308 |
| sonar_array | `plot contact at distance (120)` | 10308 |
| sonar_array | `sweep array by (45) degrees` | 10308 |
| chrono_shift | `rewind timeline by (5) seconds` | 9240 |
| chrono_shift | `set time dilation to (0.5)` | 9240 |
| chrono_shift | `when paradox detected` | 9240 |
| chrono_shift | `freeze timeline` | 9240 |
| chrono_shift | `resume timeline` | 9240 |
| plasma_welder | `ignite plasma torch` | 8544 |
| plasma_welder | `set plasma heat to (1200)` | 8544 |
| plasma_welder | `weld seam (3)` | 8544 |
| plasma_welder | `when weld complete` | 8544 |
| plasma_welder | `vent plasma` | 8544 |
| swarm_bee | `deploy swarm of (12)` | 9480 |
| swarm_bee | `set swarm cohesion to (60)%` | 9480 |
| swarm_bee | `when swarm scattered` | 9480 |
| swarm_bee | `recall swarm` | 9480 |
| swarm_bee | `mark hive at x: (0) y: (0)` | 9480 |

## 5. 自定义积木（My Blocks）

- `define` 声明行总数：**126446**
- 专门样本（CustomBlock 桶）：**15000**
- 覆盖内容：带数字/文本参数、布尔参数的签名声明；跨行调用；参数数量与括号类型匹配；递归与嵌套调用。

## 6. 盲区核销

原始数据中零覆盖、本次已补齐的积木：

- 共 **58** 个：`motion_goto_random`、`motion_glide_xy`、`motion_glide_to`、`motion_bounce`、`motion_rotation_style`、`looks_think`、`looks_think_for`、`looks_next_costume`、`looks_switch_backdrop`、`looks_next_backdrop`、`looks_change_effect`、`looks_set_effect`、`looks_clear_effects`、`looks_change_size`、`looks_set_size`、`looks_go_layer`、`looks_go_layers`、`looks_costume_number`、`looks_backdrop_number`、`sound_play_until`、`sound_stop_all`、`sound_change_volume`、`sound_set_volume`、`event_backdrop_switch`、`event_loudness`、`sensing_touching_color`、`sensing_color_touching`、`sensing_distance`、`sensing_mouse_down`、`sensing_drag_mode`、`sensing_loudness`、`sensing_current`、`sensing_days_since_2000`、`sensing_username`、`op_contains`、`op_math_10pow`、`var_show`、`var_hide`、`list_item_num`、`list_contains`、`list_show`、`list_hide`、`pen_change_color`、`pen_change_size`、`pen_set_param`、`music_play_drum`、`music_rest`、`music_play_note`、`music_set_instrument`、`music_set_tempo`、`music_change_tempo`、`video_when_motion`、`video_turn_on`、`video_transparency`、`video_motion_on`、`tts_speak`、`translate_text`、`translate_language`

合并后无零覆盖积木。

## 7. 校验说明

- 每条新增样本执行 prefix + middle + suffix 回填，回填结果重新通过结构校验（缩进 / end 闭合 / 括号配对 / 变量声明 / ≥30 积木行）。
- 全局 SHA1 去重，新增 50,000 条无重复。
- 扩展样本 100% 在 prefix 顶部携带 `// [ENV_EXTENSIONS]` 声明块。
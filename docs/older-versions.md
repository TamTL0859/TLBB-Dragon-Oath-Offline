# Older versions

[Back to the start page](../README.md)

The install steps are always the same: see [Install](install.md).


# V1.0.7

## New
- **Divine weapon quests:** from level 40, your class's envoy in Da-Li gives "Divine Weapon: <class>": defeat 1000 monsters of level 40 or above (elites, bosses and Pet Island / Pet Hill beasts do not count) for the level-42 divine weapon your class can wear (Shaolin / Pyromancer / Beggar: Molten Gold Sunset Sabre; Taoist / Lotus Order / Voodoo: Autumn Water Traceless Sword; Royalty / Assassin / Minstrel: choice of Myriad Valleys Pine Wind Fan or Green Sea Silver Wave Ring). Once per character
- **Fashion in Luo Yang:** the Palace Hair Stylist sells the outfits of every class, the character portraits (1 copper) and the Face-Changing Pill; new hair styles, faces and hair dye
- **Fashion is shown** on the character select screen and to other players after a relog
- **Reset your stat points** at your class's envoy in Da-Li
- **Your chosen normal attack is kept** across log off / log in (saved at the next scene change)
- **Team** (was "Group"): invite, accept, leave, kick, leader change and shared exp checked
- **Trial quests** (Trial of Patience and the rest of the Dun Huang trial chain) can be finished; Treasure Cave floor 1 is open for them
- **Bubu Shenghua** (Minstrel) lays its traps: one every 3 s for 30 s, up to 8; they go off when an enemy comes within 2 m
- **Nuhuo Lian Slash** (Pyromancer) works: speed buff and more damage with every landed hit
- Quest window remembers which "Not Claimed" groups you opened; the second shortcut bar has one row

## Balance changes
| What | Before | Now |
|---|---|---|
| Monster fire resist | equal to the monster's fire attack (often 0) | its real fire resist |
| Skills that add physical and magic attack | full value to both | tooltip value split: half physical, half magic (only where the tooltip names both, Royalty) |
| Element points the tooltip does not name (18 class skills) | added | removed |
| Royalty direct damage (Yiyang Finger, Shaoze Sword, Shangyang Sword) | element points | the tooltip's direct damage x3 |
| Royalty extra elements | none | Yiyang Finger all four elements 20 + 2 per level; Xueyong Languan thunder 44 + 4; Wanyue Chaozong poison 33 + 5; Shangyang Sword fire 88 + 6; Shaoze Sword thunder 32 ... 182 |
| Zhongchong Sword (Royalty) | elements only | hit + elements + lowers all four resists of the target by 12 ... 54 |
| Yuqin Guzong (Royalty) | cold hit, no attack bonus | tooltip A as half physical + half magic (level 5: 3,780 + 3,780) |
| Xueyong Languan (Royalty), reference Taoist stats | 120 % of Xianren Zhilu | 81 % |
| Canon skills (all classes, 90 s) | mixed bonuses | a plain hit, no bonus |
| Jinyu Mantang (Beggar) | no effect | critical +1 ... +6 for 60 s |
| Cihang Pudu (Shaolin) | froze the protected ally | damage taken -5 % ... -30 % for 20 s |
| Catchable pets per species per map | 10 | 6 |
| Loot range | 2 m | 5 m |

## Fixes
- Quest bosses no longer appear twice (an untargetable copy next to the real one, e.g. Li Zhonggui in Pincer Attack, Qin Baqi); the same fix covers chests and group-event waves
- Quests that could never be taken because another quest had used the same flag (Trial of Patience / Trial of Wisdom)
- Quests into the Treasure Cave now lead to the right place
- The old physical-only Zhongchong Sword is gone from the Royalty skill list
- The second shortcut bar stays hidden after a re-login when you hid it

## Texts
- Pet window: attack-type badges PHY / MAG / BAL, catalog button LIST, every layout label
- Chat buttons ALLY / IME; "Team" everywhere it means a team
- Scene-change caption "Changing scene"
- Divine artifact extra lines ("Equip: ...") in English
- Portraits have names; old skill names inside descriptions match the skill window

## Known issues
- No auto attack yet after a damage skill ends
- Fenghuo Liancheng and Tiandi Mingmie work only on players
- Some buffs have no icon; Yiri Sangming Powder does not spread when the target dies; the 120 s Canon control skills need a cultivation system that does not exist
- Hair brightness above 126 is lowered by the game
- The game window re-centres after logging out (windowed mode)
- Some texts are not in English yet (world map labels, a few titles)

# V1.0.6

## New
- **Skill books in two steps:** a line book teaches only the line; each skill of the line comes from its own book. The teacher shops (Da-Li class envoys) sell every book of the class for 1 copper, and a book can be bought / used only from its level ("You need level N to buy this book.")
- **Divine artifact effects work:** each worn artifact gives its effect (procs on hit such as Blind or Sealed Acupoints, stat buffs, life drain)
- **Weapons:** a class may wear the weapon types its weapon-mastery passive boosts (e.g. Beggar: sabres and axes, Pyromancer: spears and staffs, Royalty / Assassin: fans)
- **Healing gourds and MP vases** can be used ("Your MP is already full." at full MP)
- **Mount buff:** a horse icon in the buff bar while riding; clicking it off makes you dismount
- **Pets catch up:** while your pet is more than 5 levels below you, it gets 2x the exp you get from a kill, up to your level - 5

## Balance changes
| What | Before | Now |
|---|---|---|
| Exp from every monster | old value | x2 (e.g. Poacher 2,555 -> 5,110) |
| Exp from Yan Tomb floors 1-9 and the Qin Emperor dungeon floors 1-4 | old value | x3 |
| Double-exp pill / weekend event | on top of the old value | on top of the new value (Poacher 10,220 with the pill) |
| Pet exp while more than 5 levels below you | its own share | 2x your kill exp |
| Hit / Dodge | capped at 1,000 | no cap |
| Weapon / armor mastery passives | lowered the stat they should raise | stat x (100 + N) % |
| Yan Tomb pet monsters (Fire-Maned Rats, Mystic-Winged Beasts) | tomb drops (pearls, gems, charms) | pet hill drops |
| Huitian Art (Lotus Order) | a 4 s damage shield | heal over time: 40 ... 340 HP every 2 s for 12 s (tooltip) |
| Zhanqing Secret (Lotus Order) | damage +10 / +20 % for 10 s | Xizi Pengxin cooldown -10 % ... -85 % for 60 s (tooltip) |
| Yiri Sangming Powder (Voodoo) | poison 534 at every level, flat 4,000 hit | poison 534 ... 6,204 by level + Blind 3 s (tooltip) |
| Qixing Jushou (Taoist) levels 13-16 | numb only, no hit | magic hit + numb 3 s |
| Wuzhong Shengyou (Pyromancer) levels 13-16 | no effect | removes the target's defense as at level 12 |
| Longzhan Yuye (Beggar) levels 13-16 | no effect | dodge + 2,600 ... 2,750 for 15 s |
| Mount sell price (20 mounts) | 38 gold | the tooltip price |

## Fixes
- Skills of the 7th line (e.g. Bangda Goushou) are listed in the skill window again (the list was cut at 128 entries)
- Bangda Goushou spends your combo segments
- Your character name shows above you again after the name got lost from the save
- You no longer get a new Bronze Sabre again and again (the starting weapon came with every mail check of the first session)
- Quests never give the "Unused" items
- Jinzhen Dujie removed from Lotus Order (a custom skill that should not be there)

## Texts
- Huitian Art says how much HP it heals (green line); levels 13-16 said "every 0 seconds"
- Equipment says "Base hit" instead of "Base accuracy"
- The Hidden Weapon: Plum Blossom Dart quest names its target and where to find it
- Character creation: the outfits are "Outfit 1 / 2 / 3"
- Skill windows show the class names

## Known issues
- Still without effect or not as the tooltip: Nuhuo Lian Slash, Jinyu Mantang, Huanglong Numing, Cihang Pudu, the Canon skills (they need the cultivation system), Yiri Sangming Powder's spread when the target dies
- A few buffs have no icon
- Divine artifact descriptions are not fully in English yet
- Some quests cannot be finished (e.g. Trial of Patience): next version

# V1.0.5

## New
- **Quest rewards:** quests can now give wristbands and amulets; quests no longer give weapons; one map no longer gives the same equipment slot twice while it still has other slots to give
- **Monster drops:** shoulders, wristbands and amulets now drop too (same boxes and chances, spread over 11 slots)
- **Skills that did nothing now work** (their effect type was missing on the server):
  - Beggar **Konghe Stance**: combo point cap 6 -> 9 (so Feilong Zaitian's 3rd segment can be reached), and on a critical hit a chance to gain combo points
  - Beggar **Longzhan Yuye**: dodge + 2,000 at level 1, +50 per level (as its tooltip says) for 15 s
  - Tianshan **Yangguan Sandie**: crit + the tooltip's points for 13 s
  - damage dealt + % (Wuzhong Shengyou, Zhanqing Secret, Xuehua Liuchu), damage taken - % (Huxin Secret, Jingang Buhuai Body), reflect (Lijing Rulai), mana shield (Liuxing Ganyue), target takes more damage (Zhidian Jiangshan, Xishan Xinglu, Zhaojun Chusai), faster casting (Juejian Stance), no interruption while casting (Tanxiao Ziruo)

## Balance changes
| What | Before | Now |
|---|---|---|
| Class skills with direct damage on their hit (19 skills, e.g. Kanglong Youhui, Huoyan Lianhuan Slash, Taiyuan Shisan Sword) | old value | x3 (base and growth) |
| Feilong Zaitian (all 3 segments) | old value | x4 |
| Skills already over 1,000 direct damage at level 1 (455, 463, 481, 4705) | old value | unchanged |
| Beggar combo point cap with Konghe Stance | 6 | 9 |
| Jianlong Zaitian poison | no damage (missing tick) | 27 ... 345 HP per second for 12 s (x3) |
| Jianlong Zaitian state | tooltip: 120 s | 30 minutes (tooltip and server) |
| Rage per hit dealt with a skill whose cooldown is over 15 s | damage / 40 | +14 |
| Rage per hit dealt | damage / 40 (Mingjiao: / 20) | +7 |
| Rage per hit taken | damage / 40 (Shaolin: / 20) | +5 |
| Rage over time | none | +2 every 2.5 s |
| Class rage extras (Beggar combo points, Emei heals, Xiaoyao traps) | +10 per point / heal / 20 / +10 per trap | none |

## Fixes
- Equipment tooltip flicker (bag and quest rewards): the compare tooltip and its frame no longer lie under the cursor, and moving the cursor on the same item no longer rebuilds the tooltips
- Hengsao Qiankun no longer damages yourself: its aura hits up to 6 enemies within 5 m, and you cannot attack during it (as the tooltip says)
- Bangda Goushou, Tiandi Tongshou, Hanmei Nufang, Fenghuo Liancheng and Tiandi Mingmie can be used (they failed with "invalid skill")
- Monsters feared by Qianlong Wuyong fight again when the fear ends
- Poison and other damage over time deal damage (e.g. Jianlong Zaitian); the numbers show at normal size and while you keep hitting
- The 9 empty 7th-line skills (e.g. Bocao Xunshe) are no longer listed in the skill book

## Texts
- Skill tooltips show the new direct damage values

## Known issues
- Still without effect: Jinyu Mantang and the trap / soul / combo-slash / drain skills (Yangguan Sandie traps, Zhouyao Qixing, Nuhuo Lian Slash, Kunyue Beiming)
- Items like the Jade Liquid Treasure Vase cannot be used yet (next version)

# V1.0.4

## New
- **Shared bank:** every character of an account uses the same bank
- **Arrival protection:** after a teleport, map exit or post station trip, nothing can hurt or target you until you move or use a skill (shown as "Teleport Protection" in the buff bar)
- **Pets:** all pet skills work now; new "Reset points" button in the pet window; the pet list allows 10 pets
- **Quest rewards:** the "choose 1" kill-quest pieces are STR / INT / AGI pieces, and the tooltip says which stat a piece gets
- **Gem shop:** level-1 gems and the Extreme Rate Pearl for gold; a new shop with the Advanced Gem Socket Talisman (2 gold) and the Gem Carving Talismans 6-9
- **Hidden weapon:** Celestial Master Zhao (Da-Li) gives a level-30 hidden weapon once per character
- Engraving, enhancing and pet savvy windows show the cost and your gold
- You stay on your mount through teleports

## Balance changes
| What | Before | Now |
|---|---|---|
| Pet damage | monster trait row (about 4-5 % of the hit) | 10 % of the player formula |
| Monster chase range | 1.5x return distance (aggressive), 1x others | 1.8x for every monster |
| Shop sale price | base / 3, less when damaged or unidentified | base / 3 (less only after failed repairs); the tooltip shows exactly what you get |
| Yan Tomb and Dungeon of Emperor Qin: monster HP | x4 | x3 |
| Yan Tomb and Dungeon of Emperor Qin: boss / elite HP | x3 (elites x4) | x2 |
| Normal monsters 30-49: curio | 25 % | 18 % |
| Normal monsters: purple equipment (below 30 / 30-49 / 50+) | 0.1 % / 0.2 % / 0.5 % | 1 % / 1.5 % / 2.5 % |
| Normal monsters 50+: green equipment | 1 % | none |
| Elites 50+: green / purple | 1 % / 3 % | none / 4 % |
| Bosses 50+: purple | 4 % + 3 % | 5 % + 3 % |
| Wild pet after killing a pet-type monster | 50 % | 60 % |
| Yan Tomb floor 5 Fire-Maned Rat / Mystic-Winged Beast | no wild pet | wild pet like other pet monsters |
| Pet island / pet hill monsters: curio | 25 % | none |
| Pet island bosses: skill books (below 40 / from 40) | 25 % / 20 % + 20 % | 40 % / 45 % + 45 %, plus 35 % + 35 % from 60 |
| Yan Tomb pearl, first roll (floors 1-2 / 3-5 / 6-9) | 5 / 7.5 / 10 % | 14 / 18 / 22 % |
| Yan Tomb floors 6-9 pearl, second roll | 2 % | 3 % |
| Yan Tomb floors 3-9: combining charm | 0.05 % | 0.1 % |
| Yan Tomb bosses: pearl, first / second roll | 70 % / 10 % | 90 % / 15 %, plus an extra 50 % roll |
| Yan Tomb bosses: combining charm (floors 1-5 / 6-9) | 10 % / 15 % | 15 % / 20 % |
| Yan Tomb bosses: floor gem / second roll / carving talisman | 50 % / 0.5 % / 0.5 % | 65 % / 25 % / 3 % |
| Qin tomb pearl, first roll (floor 1 / 2-3 / 4) | 4 / 6 / 8 % | 9 / 14 / 18 % |
| Qin tomb bosses: pearl / floor gem / second roll | 70 % / 50 % / 1 % | 90 % / 60 % / 20 %, plus an extra 50 % roll |
| Gold Treasure Chest | 3 rolls; extra roll green 1 %, blue 2 %, purple 0.2 % | 5 rolls; extra roll blue 3 %, purple 4 % + 2 %; second extra roll blue 3 %, purple 4 % |
| Kill quests from level 30: equipment reward | green | blue |
| Taoist Tiaolian Stance proc | also healed 100 % HP | MP only, as the description says |

## Fixes
- The bank window no longer breaks the game (NPCs stop answering, crash); the bag closes with the bank
- Respawned monsters can be targeted ("invalid target")
- Quest rewards far above the quest level (e.g. a level-98 necklace at level 35)
- The Luo Yang (West) post station master can teleport
- The rare wild pet no longer spawns on top of the normal one
- Cursor icons no longer show a black/garbled background
- Long tooltips no longer flicker in windowed mode
- The Energy value no longer drops and resets
- Buff icons (double exp, pet owner) disappear when they end
- Selling an item without durability could break your money total

## Texts
- "Not enough True Qi" is now "Not enough Mana"
- Hidden weapon texts, more world map labels, Dragon Sword pets renamed Stegosaurus
- Stat labels are STR / INT / STA / WIL / AGI

## Known issues
- Mount sell price in the tooltip differs from what the shop pays
- Some texts are not in English yet (titles, pet titles, some ability and campaign texts)
- The game window moves back to the centre on logout (windowed mode)

# V1.0.3

## New

- Combat rebalance: skill element attack now counts 10x, and skills' direct damage works. Skills that add a lot of physical/magic attack (e.g. Xianren Zhilu, Xuezhen Bafang) are cut by 40%; their tooltips show the new values
- Auto Path shows monsters as "name (lvl x)"
- Meditating heals 10% per tick (was 5%)
- Elite monsters have 4x HP
- Gem descriptions, skill book descriptions, chat headers and more texts in English; "Mystic" is now "Thunder"

## Fixed

- Monsters that respawned could not be targeted ("invalid target") while still hitting you
- Names stuck on screen in windowed mode
- Map exits no longer show a yellow monster icon
- Equipment tooltips no longer flicker or hide behind the bag
- A dead pet's HP no longer stays in the top left
- Chain quests the server doesn't offer are hidden from the "Not claimed" list
- The level-3 Strength gem is now named Yellow Sapphire (was "Topaz")

## Changed

- Drop rates: fewer curios below level 30, fewer socket materials; quest equipment no longer drops
- Setup suggests the folder it was started from

# V1.0.2

## New

- Compare tooltip: hovering equipment shows your worn item on the left
- 2 second channel to summon a mount; 5 second channel for Return to Da-Li
- 1 second of protection after reviving
- Installer always uses a `TLBB-Offline` folder; closing the launcher during a start no longer cancels it

## Fixed

- A click to walk now wins over attacking, including auto-repeat attacks
- Pets stop following and run straight to your target
- Pets show the correct carry level (for example Mantis 35)
- Monsters that ran home and came back can be damaged again
- Dragging skills between bars, extra bars keeping their skills, shop sell prices, quests leaving the "Not claimed" list, and more

## Changed

- Pet skill books: the boss level threshold is now 40 (was 50)

## Known issue

- Names can get stuck on screen in windowed mode

# V1.0.1

Fix: Setup and the launcher now find Docker Desktop when it is installed for one user only.

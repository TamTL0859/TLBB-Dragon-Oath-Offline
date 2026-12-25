# Everything new in V1.1.0

[Back to the start page](../README.md)

## Install / update
Download all three parts, unzip them into one folder, then run Setup.exe.

**Updating from v1.0.7:** close the game and the launcher first (also its small icon next to the clock). Setup suggests the folder your game is in and says "Your game will be updated in: ...". If it says "installed in" instead, choose the folder that **contains** your `TLBB-Offline` folder. Your graphics and sound settings go back to the defaults. Characters are kept, and a running server is switched to the new version. This update also replaces `Game.exe` and two of its DLLs.

## New

### Maps
- **41 new maps for levels 18 to 110**, with their monsters, drops, exits and Auto Path entries (gold chests on the field maps and wild caves), and 68 more quests that can be played. "Commandant" = no way in on foot; talk to that officer

| Level | New maps (way in) |
|---|---|
| 18-30 | Treasure Cave floors 2-5 (from floor 1, Dun Huang), Quan Wu Mountain Cave (West Lake), Hot Spring Cave (Werewolf Plain), West Lake Cave (West Lake, Southwest Commandant) |
| 30-41 | Cliff Carving Cave (South Yan), South Yan Cave (South Yan, North Expedition Commandant), Grave of Swords (Dragon Fountain) |
| 40-56 | Wildman Gully (Werewolf Hill), Werewolf Hill Cave (Werewolf Hill, East Expedition Commandant), Fodder Yard (North Yan), North Yan Cave (North Yan, Northwest Commandant), Mt. Fire Rock (West Lake), Yellow Dragon Cave (Mt. Fire Rock) |
| 55-71 | Sinkhole Tree Cave (Stone Forest), Crystal Cave (Grasslands), Plum Hill (Mt. Fire Rock), Cavern Miao (Plum Hill) |
| 70-85 | Silver Snowfields (West Liao), Immortal King's Tomb (West Liao), Peach Blossom Spring (Jade Valley), South Sea (Mt. Fire Rock), Pirate Cave (South Sea) |
| 84-100 | Salt Lake (Stone Forest), White Sand Salt Pit (Salt Lake), Crocodile Island (South Sea), Ancient City (Kroraina), Mt. Flaming (Ancient City), Flame Valley (Mt. Flaming), Ancient City Maze (Ancient City) |
| 100-110 | Snow Wolf Lake (Yellow Dragon Mansion), Tarim and Ferghana Horse (Kroraina), Taklamakan and Mt. Kunlun (Tarim), Kunlun Land (Mt. Kunlun), Ferghana Hill and Sanctity Grasslands (Ferghana Horse), Holy Fire Palace (Sanctity Grasslands) |

### Dungeons for teams
Every team gets its own copy, so several teams can play the same dungeon at once (up to 4; class raids 2 per class). The monsters match the level of the strongest member. The leader enters with the team standing near. You have 30 minutes; after a win everybody is sent back. The guide inside lets you leave early.

| Dungeon | Where | Who | What to do |
|---|---|---|---|
| Water Prison | Reed Port, Huyan Qing (68, 77) | team of 3+, level 20+ | defeat 60 escaped prisoners |
| Song-Liao Border | Su Zhou, Qian Hongyu (62, 162) | team of 3+, level 20+, 5 a day | soldiers, their Commander, let no bandit flee, the Vice Commander, then Yu Du: everyone gets a Yu Du Token |
| Bamboo Forest | Su Zhou, Hua Jianyu (251, 109) | team of 3+, level 30+, 5 a day, uses up the token | 80 Wild Bears and the Red Bear King: everyone gets a letter |
| Wild Bandit Camp | Su Zhou, Qian Hongyu | team of 3+, level 40+, 5 a day, uses up the letter | the Mountain Fort King: exp for everyone (level 40: 87,307; level 90: 253,457) |
| Class raids (nine classes) | Jianghu Heretic on your class map | team of 3+, level 20+, led by a member of that class, 5 a day | 30 Lackeys, then the Local Tyrant |

- **Zhenlong Chess** (Luo Yang, Wang Xixin 269, 88) is rebuilt: alone or as a team of 2 or more (before: 3 or more), level 10+, once a day. A black or white piece appears every 10 seconds, one more at a time for every 20 you defeat; a piece left standing for 30 seconds comes to life and attacks. After 200 pieces the boss appears in the middle. You are sent out 2 minutes after its death, or earlier by Qi Sheng at the top left

### Playing together
- **Own accounts:** make an account with your own name and password in the launcher ("Account"). It is kept across updates. The accounts `test` to `test5` still work. An account belongs to one server: on a friend's server you make another one there while joining
- **Safer server:** nobody can enter with a character without logging in to its account, and an account plays one character at a time (the first one is saved and sent home)
- **The server checks more itself:** how far a character can have moved, map changes (only where an exit, NPC or item really sends you) and answers to NPCs (only what the NPC offered). A changed game cannot simply jump across a map or pick a map any more; walking through walls is not checked yet
- **"Suspicious" list for the host:** actions the server refused appear in the Host window with the player, and Remove / Ban next to them. They are hints, not proof: nobody is removed automatically
- **Too many packets:** a guest's game that sends more than 200 packets a second is slowed down, and disconnected after 10 seconds. Normal play stays far below that
- **Protection for guests:** the launcher checks everything the host's server sends before your game gets it. If something does not fit, you are disconnected and told why. If that happens on a normal server, please report the packet number
- **The server runs with fewer rights:** it can write only its saves and logs, and has limits for memory and processes
- **Server menu in the game:** Esc, "Server": open, lock and close your server for friends, copy the invite code, remove or ban players, change the password. It works when you started the game with the launcher. The launcher hides while you play (small icon next to the clock, "Show launcher")
- **Character screen:** shows the map each character is on ("Dungeon" inside a dungeon)
- **Server screen:** shows whether you play offline, host a server or are connected to a friend's ("Server type")
- **Host and Join (trial version)** in the launcher, in place of the Settings and Top Up buttons: let up to 8 friends play on your server. **Tested with a second computer on one network, not yet over the internet. Please report problems.** Host has a server password (a new one every time you open the server), an invite code, a lock and a player list with remove / ban. Join takes the invite code, the server password and an account; log in with the same account again in the game. Servers you joined are listed by username and day. Your own server is stopped while you play on a friend's. Both PCs need the same version. Your server is open for your own PC only until you tick "Let other PCs connect", and it closes for guests when you close your game or the game server stops working (within about half a minute)
  - Friends on the internet need either a port forward on your router (port 27384 only) or a private network program; the Host window explains it (Settings, "How friends reach you"). Windows may ask whether TLBB.exe may accept connections: allow it for your kind of network. **Never forward ports 7384 or 3731**: they are not protected
  - Guests make their own account while joining; you can switch this off. `test` to `test5` cannot be used by guests while they have their first password
  - 3 wrong server passwords lock that address until you close the server
  - Invite only people you trust
- **Team quests:** a kill counts for every team member near the monster who has the same quest, and each of them can get the quest item
- **Team loot:** every member near the monster gets their own bag
- **Team follow** takes all followers through an exit together with the leader
- **Team follow:** a follower who is stuck behind an obstacle for 5 seconds, or far behind for 10, is put back next to the leader
- **Divine weapon quests every 10 levels:** at your class's envoy in Da-Li, now from level 40, 50, 60, 70, 80 and 90, for the divine weapon of level 42, 52, 62, 72, 82 and 92. Defeat 500 monsters for level 40, 750 for level 50 and 1,000 for the others, of the quest's level or above. Each quest once per character, in any order
- **Guilds:** the Great Merchant in Luo Yang (231, 156) shows the guild list and creates a guild (level 40, 20 gold)
- **Guild ranks, titles and letters are in English** (before: random letters)
- **Disband button** for the guild leader on the guild info window, with a 60-second wait before OK
- **Guild info window** shows the right numbers (members, funds, founding date), and "Details" in the guild list shows the chosen guild
- **Guilds are kept** when the server restarts (before, every guild was gone). If the leader's character is deleted, the member with the highest rank leads
- **More than two games** can run at the same time

### Your character
- **Basic skills of the other classes:** the nine class envoys in Da-Li teach the basic skill of their class to everybody, for free
- **Jump:** the leap skill (Qinggong) is now a real leap; before, it was a teleport. You cannot walk until you land
- **Attacks go on after a skill:** when a skill on an enemy ends, your character continues with normal attacks
- **Your default attack is kept** as soon as you use it (before: at the next map change)
- **You stay mounted** when you change maps
- **The game stays open** when you click another program (before: it minimized)
- **Sound settings:** new box "Mute when the game is not in focus"
- **Login screen:** shows the version at the top left ("TLBB TTL V1.1.0")
- **Register and Change Password buttons** (login screen and server choice; Change Password replaces Top Up): open the launcher's Account window, which closes by itself when you log in. The field is called "Username", as in the game: small letters and digits. The game must be started with the launcher
- **"Character Selection" in the Esc menu**, above "Choose Server": takes you straight back to your characters in a few seconds, behind a loading picture, without the server or login screen
- **"Add a socket" window:** shows your gold above the cost

### Launcher and Setup
- **Closing the launcher while the game is starting cancels the start** (before, the game opened anyway)
- **The game folder can be moved:** the launcher notices it and repairs the shortcuts and the firewall rules (Windows asks for permission once). Before, it looked for the game in the old folder
- **Setup suggests the folder of your installed game** when you update

## Balance changes
Damage numbers: one hit at skill level 5 on the level-50 Poacher, with the standard level-50 Taoist; 100 % = Xianren Zhilu (12,062). "Fixed" = damage that does not depend on your attack. Values are calculated unless "measured" is written. Ranges run from skill level 1 to 12; a level-100 character reaches skill level 11.

### Exp, loot, prices
| What | Before | Now |
|---|---|---|
| Team exp per member (2 / 3 / 4 / 5 / 6 members) | 55 / 40 / 32.5 / 28 / 25 % of the monster's exp | 65 / 50 / 42.5 / 38 / 35 % |
| Team loot (every monster) | one roll per kill, one bag for a random member nearby | every member nearby rolls on their own and gets their own bag (alone: unchanged) |
| Outfits at the Luo Yang Palace Hair Stylist | 1 copper | 50 silver; Night Descends is no longer sold |
| Expanding a player shop | the price was shown, but never taken | 30 gold 90 silver (more when there are many player shops); half goes into the shop's own money |
| Creating a guild | 50 gold | 20 gold (level 40 as before) |
| Setting a gem | 40 silver x (gems already in the item + 1) | the price the window shows: (50 silver + 10 silver for each gem level above 1) x (gems already in the item + 1) |
| Gem Extraction Talisman | could not be had | 5 gold in the talisman shop of the gem master in Luo Yang |
| Taking a gem out | did not work | the gem comes out one level lower; level 1 gems cannot be taken out |
| Gold limit by level | at every login, gold above a limit was taken away without a message (100 gold at level 10, 400 at 20, 2,700 at 50, 10,000 from level 100) | no limit |
| Rewards of some existing kill quests | - | other equipment to choose from |
| Divine weapon quest, level 40 | defeat 1,000 monsters | defeat 500 monsters |

### Damage
| Skill | Before | Now |
|---|---|---|
| 120 s Canon skills (all classes) | mixed buffs, no control | a plain hit, 5,135 (42.6 %), and a stun: no moving or skills for 3 s at level 1 up to 5 s at level 11. Cixin Beimin (Shaolin): the hit only |
| Yiri Sangming Powder (Voodoo) | hit + 3 s Blind, no spread | also marks the target for 20 s. If it dies, up to 6 enemies within 10 m take 8,407 (69.7 %) and 4 s Blind; if it lives, they get the Blind |
| Liangyi Sword (Taoist), every second | 5,537 (45.9 %) | 5,939 (49.2 %) |
| Qixing Jushou (Taoist), level 5 | 7,747 (64.2 %) | 7,636 (63.3 %) |
| Bubu Shenghua (Minstrel), each trap, fixed | 1,149 (9.5 %) | 645 (5.3 %) |
| Bazhen Diagram (Minstrel), fixed | 269 (2.2 %) | 516 (4.3 %) |
| Luoshen Painting (Minstrel): burn of your traps, fixed, per second | none | 32 (0.3 %) |
| Xiaoli Cangdao (Voodoo), fixed, per second | none | 96 (0.8 %), and it heals you |
| Yihua Jiemu (Assassin), explosion per hit | none | 132 (1.1 %) to each enemy (measured) |

### Other skill effects
| Skill | Before | Now (as the tooltip) |
|---|---|---|
| Cihang Pudu (Shaolin) | the target takes 5 ... 30 % less damage for 20 s | the same, and you take half of the rest for an ally within 15 m; at the end up to 6 enemies within 10 m cannot move for 6 s |
| Qiguan Changhong (Shaolin) | critical defense +1 | critical hit +1 ... 6 |
| Nufa Chongguan (Pyromancer) | no loss of physical defense | physical defense -95 ... -1,142 |
| Qinglong Chushui (Beggar) | heals 1-3 % of max HP | 440 ... 4,070 HP |
| Lanquewei (Taoist) | stun 0.5 s longer than the tooltip | 4.5 ... 10 s |
| Tiaolian Stance (Taoist) | 2 % mana | the mana of the tooltip |
| Xianfeng Daogu (Taoist) | nothing could hurt you for 2-4 s | magical defense +4,360 ... 90,360 for 10 s |
| Foguang Puzhao (Lotus Order) | heals 1-3 % of max HP | the HP of the tooltip (level 5-6: 440, measured) |
| Yannian Yishou (Lotus Order) | gone at the first hit | absorbs 40 ... 84 % of the damage, up to 300 ... 3,600 HP |
| Huxin Secret (Lotus Order) | damage taken -10 % | mana +48 ... 1,368 |
| Mu Escape (Voodoo) | no extra HP | max HP +395 ... 3,500 |
| Zhilu Weima (Voodoo) | drains for 8 s of the 10 s | 10 s |
| Jingmai Nixing (Voodoo) | max HP -10 % | turns HP into mana |
| Baihong Guanri (Royalty) | did nothing | removes Break from you |
| Pojian Stance (Royalty) | never broke the target | can Break the target |
| Yihua Jiemu (Assassin) | lasts 21 s | 10 ... 21 s |
| Xuehua Liuchu (Assassin) | damage +25 % for 20 s | critical hit up for 60 s |
| Meihua Sannong (Assassin) | cannot move for 4 s | speed -40 % for 10 s |
| Hanmei Nufang (Assassin) | second strike 20 % | 30 % |
| Jiangxing Chuxue (Minstrel) | ended at once, shortened the cast time | 120 s, shortens the cooldown of Zhuxian Formation |
| Chunhua Qiuyue (Lotus Order) | hit up to 6 enemies, never healed teammates | heals a teammate (2,420 HP at skill level 5) or hits one enemy |

## Fixes
- All players lost the connection after a team member went to another map
- A team could not enter Thieves' Camp or Zhenlong Chess ("nobody near")
- The exits of Treasure Cave floor 1 work (they said "not open yet")
- Eight exits put you inside a wall, e.g. Mt. Sanctity to Shaolin and Stone Forest to South Rainforest
- The stronger traps of Taohua Formation, Bazhen Diagram, Zhuxian Formation and Dinghai Shen Needle (Minstrel) are laid when you are in the right state, e.g. with Luoshen Painting
- Hair brightness above 126 is kept
- **A broken or faked packet can no longer stop the server:** many weak places closed, tested with thousands of random packets
- Leaving a team you are not in no longer stops the server
- "Exit game" and "Choose Server" can be cancelled until the countdown ends
- Account names of 16 letters can log in
- Bank: an item from the second page on can be dragged onto a used bag place
- 58 divine weapons and riding show the right buff icon
- Renaming a player shop without enough gold no longer gives you about 4 billion gold
- Closed ways for a changed game to cheat: unlimited gold out of a player shop, free stat points and pet points, life skills at a price of its own choice, creating a guild without level 40 and the price, moving items in somebody else's shop, changing the name of somebody else's stall, writing into the chat of another guild or another class
- Gems and equipment cannot be changed while a trade or your stall is open
- **Logging in no longer costs gold:** with much gold in the shared bank, a low-level character lost everything in the bag and some of the gold in the bank
- **Taking a gem out works** (it always said "Invalid equipment"); it uses up one Gem Extraction Talisman, and the gem loses one level
- **Guilds:** whoever is kicked out, or whose guild is disbanded, can apply again at once; the member list is right at once after accepting, refusing, kicking and promoting, and shows level, class and join time
- Team followers no longer keep the damage protection of a map change
- "Alone" at a dungeon or at Zhenlong Chess is refused while you are in a team
- Monsters, pets and team followers find their way round walls on the large maps (e.g. Da-Li, Luo Yang, Su Zhou, Tai Hu); before, they often stood still
- The mouse cursor no longer stays invisible after you switched windows while turning the camera, e.g. with two games open
- A refused change of a guild rank is really refused, and nobody can change the rank of somebody above them
- Guild chat reaches only your own guild, class chat only your own class
- Messages of the server that showed random letters are in English, e.g. for stalls, player shops and quests
- A double click on a dungeon entry no longer opens a second dungeon
- Guild window and some friend requests: the server's answers had a form the game reads wrongly, which could cost you the connection
- The pearl exchange no longer takes your pearls when your bag is full
- A monster's way with very many corners no longer stops the server
- Two pieces of gear without a name (amulets of level 80 and 90) no longer drop
- Logging in again right after leaving always works, and a hanging connection no longer keeps you out of your character
- A crash or a full disk while saving is much less likely to damage a character
- The exit from Shaolin to Mt. Sanctity can be reached; arrivals on Mt. Everwhite, at Salt Lake and in the Dungeon of Emperor Qin are no longer inside or against a wall

## Texts
- **Every map picture with names on it is in English:** cities, instances, arenas, wedding halls, guild cities
- Titles, pet titles, the activity window, life skills and quest-item hints
- **The 12 loading pictures** and the painted signs of the server and character screens
- **Loading tips:** no longer ask you to enter your details on a website, and 134 wrong or empty ones are rewritten for this server
- **Help questions, monster speech, chat emotes, boss and quest notes, and system notices**
- **Recipe descriptions** in the crafting windows; 66 pieces of gear that only said "Unused" have a description
- **Social Forum** button (SOC) and window
- Warning boxes of the game and the graphics settings window
- Skill books, add-on items and tooltips use the skill names of the skill window; "Lotus Order" everywhere
- **Skill tooltips corrected** where the text was wrong: mana, cooldown or cast time of 13 skills (e.g. Liuxing Ganyue, Chongxu Yangqi and Qisi Huisheng: "Cast time", not "Cooldown"; Lietu Laolong), the duration of Nianhua Finger, and Xishan Xinglu / Zhidian Jiangshan (the target takes more damage)
- Auto Path shows the monster levels on the new maps; "Wildman" everywhere (Wildman Gully, Straw-Cloak Wildman)

## Known issues
- Host / Join is a trial version, not yet tested over the internet
- Host / Join: a second login on the same account throws the first one out, so write your own accounts under Host, Settings ("Your own accounts"); guests cannot log in to these
- Class raids give exp and drops only, no class points
- Fenghuo Liancheng and Tiandi Mingmie work only on players (as their tooltips say)
- Some monsters on Mt. Kunlun and in Kunlun Land stand on cliffs you cannot reach
- Some buffs have no icon
- The game window re-centres after logging out (windowed mode)
- Not in English yet: the account safety help and some painted pictures (e.g. cards, gifts, event art)

# Chess Board Mod

**Bring chess into the Cataclysm. Find a set, challenge survivors, build a rating, climb a wasteland-wide league, and solve 170 checkmate puzzles.**

A touch-menu chess activity for **Cataclysm: Dark Days Ahead 0.I-1**. The mod adds collectible chess sets, legal chess gameplay, persistent NPC matches, a career profile, a locally simulated matchmaking league, multi-move puzzles, match reviews, and optional NPC thinking pauses.

![Version](https://img.shields.io/badge/version-0.9.9.132-blue) ![Target](https://img.shields.io/badge/CDDA-0.I--1-orange) ![Implementation](https://img.shields.io/badge/implementation-JSON%20only-success) ![Puzzles](https://img.shields.io/badge/puzzles-170-purple)

> **Important multiplayer note:** “PLAY MATCHMAKING” and “SEE WHO'S ONLINE” are local simulations inside your save. They do **not** connect to the Internet, a server, or other human players.

![Six custom chess-set item sprites](chess_board/chess_sets.png)

## At a glance

| Detail | Information |
|---|---|
| Mod name | Chess Board Mod |
| Current version | `0.9.9.132` |
| Mod ID | `cdda_tabletop_chess` |
| Author listed in `modinfo.json` | Sayla Jay |
| Target game version | Cataclysm: Dark Days Ahead `0.I-1` |
| Dependency | `dda` |
| Implementation | JSON / Effect-on-Condition logic; no C++ changes |
| Chess puzzles | 170 offline levels: mate in 1, 2, 3, and 4 |
| League | One player profile plus 299 seeded NPC rival slots |
| Controls | Touch-friendly menus and selectors; board squares themselves are not tappable |

## What you can do

- **Play chess in the wasteland:** activate a chess set for solo practice or challenge eligible survivors face-to-face.
- **Play real chess rules:** legal move checks, king safety, castling, en passant, promotion, captures, check, checkmate, and several draw endings.
- **Face opponents with different strengths:** NPC Intelligence determines a rating band, and the AI uses 29 Elo-based decision profiles.
- **Build a chess career:** earn rating points in rated NPC matches, track your record, set a player name, and review your progress.
- **Join the World Chess League:** register opponents, watch the standings change, and use device matchmaking against locally simulated rivals.
- **Train with 170 puzzles:** solve checkmate sequences ranging from one move to four moves.
- **Keep your games:** board state, match state, move history, puzzle progress, and career data are stored with the character.
- **Choose the pace:** turn the optional NPC thinking pause ON or OFF.

## Installation

1. **Back up your world and save first.** Close Cataclysm: DDA completely before replacing an older copy of the mod.
   For v0.9.9.132 updates, remove the old `chess_board` folder completely before copying in the new one. Do not merge folders or keep the old `chess_board_eocs.json` file.
2. Download and extract this repository or release archive.
3. Copy the **`chess_board/`** folder into the game's `data/mods/` directory. The result should look like:

   ```text
   Cataclysm-DDA/
   └── data/
       └── mods/
           └── chess_board/
               ├── modinfo.json
               ├── eocs/
               ├── json/
               └── ...
   ```

4. Open the game's mod list and enable **Chess Board Mod**. Its internal mod ID is `cdda_tabletop_chess`.
5. Restart the game and activate a chess-set item to open the chess interface.

The mod targets **0.I-1**. Compatibility with other releases or forks is not confirmed by the files in this package. For an existing world, make a backup before replacing the mod and test the update on a copied save first.

## How to play

### 1. Solo practice

Activate any of the six chess-set items when you are not starting an approved NPC match. This opens the board and its controls in solo-practice mode.

- You control both White and Black manually.
- White always makes the first move, as in standard chess.
- **Choose Color** changes the viewing angle. Choosing Black rotates the board 180 degrees; it does not make Black move first or change the underlying position.
- Select **Move a piece**, choose a piece from the legal-piece list, then choose one of its legal destinations.
- The board is a text/popup display. You do not tap individual board squares directly in this JSON-only version.
- **Undo last turn** is available in solo practice. Undo is not available during rated NPC matches.
- **Review Move History** displays the moves recorded for the current game.
- **Exit and save** closes the chess screen while preserving the saved position and history.

The game stores the board using stable internal square coordinates. Rotating the display does not rewrite move coordinates or the saved position.

### 2. Face-to-face NPC matches

1. Talk directly to an eligible neutral or friendly survivor. Radio conversations are not supported.
2. Choose the chess invitation, then select **Let's start** or **Maybe next time**.
3. The player's side is assigned randomly: **50% White / 50% Black**. The match launches after the conversation closes.
4. White still moves first. The NPC controls the opposite side through the mod's chess AI.

You do **not** need to carry one of this mod's chess sets to accept an NPC invitation. The invitation is a face-to-face dialogue activity; activating a physical set by itself still opens solo practice.

**NPC invitation limits**

- Neutral NPCs allow one accepted match per in-game day.
- Friendly survivors, friends, leaders, and friendly guards can accept unlimited matches.
- A declined invitation does not start a match.
- An unfinished face-to-face match can be resumed by talking to the **same NPC** again.

### 3. Electronic-device chess

The device menu is integrated with these device item definitions:

- Smartphone (`smart_phone`)
- Cell phone (`cell_phone`)
- E-ink tablet PC (`eink_tablet_pc`)
- Laptop computer (`laptop`)

The device chess menu includes:

| Menu entry | What it does |
|---|---|
| `PRACTICE MODE` | Opens solo practice when no unfinished rated match is blocking it |
| `SEE WHO'S ONLINE` | Shows the current locally simulated availability of discovered league rivals |
| `PLAY MATCHMAKING` | Starts or resumes a rated match against a simulated league rival |
| `CHESS CAREER PROFILE` | Opens the career and match records |
| `NPC THINKING ANIMATION` | Toggles the optional NPC thinking pause ON/OFF |

An unfinished online-style league match is resumed from an electronic device through **PLAY MATCHMAKING**. It is not resumed from the physical chessboard. Only one unfinished rated match is stored at a time; practice and a new rated match are blocked while that match remains active.

## Chess rules and board controls

The mod's move system validates candidate moves and checks that a move does not leave the moving side's own king in check. Menus are populated from legal moves rather than offering every square as a destination.

| Rule or action | Behaviour |
|---|---|
| Standard turns | White moves first; sides alternate |
| Captures | Captured pieces are recorded and displayed |
| Castling | Supported when the king/rook rights, squares, and king-safety conditions are valid |
| En passant | Supported and checked through the move validator |
| Promotion | Supported in regular chess; puzzle promotions use the recorded queen solution where required |
| Check / checkmate | Check is recognized; checkmate is detected when the checked side has no legal move |
| Stalemate | No legal move while not in check ends the game as a draw |
| Insufficient material | Common dead-position patterns are detected; this is not an exhaustive solver for every possible material arrangement |
| Fivefold repetition | Automatic draw |
| 75-move rule | Automatic draw after 75 moves by each side without a pawn move or capture; checkmate on the final move takes precedence |

**Draw-rule documentation note:** older development notes mention threefold-repetition and 50-move claims. In the current `0.9.9.132` post-move path, the connected automatic draw checks clearly cover insufficient material, fivefold repetition, and the 75-move rule. I could not verify a live threefold/50-move claim action in this build, so those two claim features are not advertised here as working.

### Match controls

The regular board controls include:

- **Move a piece** — choose a piece and destination from the legal menus.
- **Undo last turn** — solo practice only.
- **Review Move History** — inspect the recorded moves.
- **Offer a draw** — rated NPC matches only; see the rules below.
- **Resign game** — ends a rated NPC match as a loss for the player.
- **Chess Career Profile** — view rating, record, history, review, and screenshot mode.
- **Register League Name** — register a display name for the league.
- **World Chess League Records** — inspect the league standings.
- **Choose Color** — change the board's viewing perspective.
- **Reset practice board** — restart practice.
- **Chess Puzzle** — open the puzzle categories.
- **Exit and save** — close the board without discarding the saved match state.

Some options are restricted to the appropriate mode. For example, undo is disabled during a rated NPC game, and puzzle mode replaces the normal match controls with puzzle-specific choices.

### Draw offers and resignation

**Player draw offer**

- Available only in a rated NPC match.
- One offer per game.
- Not available before move 20 or while the player's king is in check. These refusals do not consume the offer.
- Once confirmed, the offer is consumed whether the NPC accepts or declines it. Undoing moves or reloading does not restore it.
- The NPC decision is deterministic for the match and uses the mod's position evaluation, the rating difference, and game-state factors. The NPC will not accept when its evaluation says it is winning.

**NPC resignation**

- Only opponents rated 600 Elo or higher can resign.
- The check begins after 15 full moves and requires the NPC to remain sufficiently behind for two consecutive checks.
- The material deficit threshold and chance vary by rating band: 600–999 (about 15 pawns / 35%), 1000–1399 (12 / 50%), 1400–1799 (9 / 65%), and 1800+ (7 / 80%).
- A resignation ends the match, records the player's win, and cannot be undone.

## NPC AI and difficulty

NPC Intelligence maps to an Elo band. A rolled opponent rating within that band selects one of **29 decision profiles** from 100 to 2900 Elo.

| NPC Intelligence | Opponent Elo range |
|---|---:|
| 1–4 | 100–300 |
| 5 | 301–521 |
| 6 | 522–721 |
| 7–8 | 722–988 |
| 9 | 989–1135 |
| 10–12 | 1136–1888 |
| 13–15 | 1889–2328 |
| 16–20 | 2329–2900 |

The AI evaluates legal candidate moves using a collection of lightweight chess heuristics, including:

- Material gain and loss.
- Positional features and piece activity.
- King safety and the risk of leaving pieces undefended.
- Knight and pawn threats, including forks against multiple valuable targets.
- Open and semi-open rook files.
- Bishop, rook, and queen attack lines across the whole candidate position, including discovered attacks after a piece moves.
- A special legal-reply scan for a candidate move that gives check, allowing the AI to recognize and strongly prefer an immediate checkmate-in-one.
- Elo-based score noise and safety settings, so weaker profiles make more mistakes while still comparing candidate moves.

**AI limitations**

This is a one-ply heuristic move selector, not a full chess engine. It does not build a multi-move minimax or alpha-beta search tree and can miss tactics or forced mates that require looking several moves ahead. Slider pressure is geometric/pseudo-legal and does not fully resolve pins, exchanges, or whether every attacked target can actually be won. The Elo bands are difficulty labels, not ratings calibrated through a large tournament against Stockfish or another reference engine.

## NPC Thinking Animation setting

The physical chessboard's start menu and the electronic-device chess menu both contain a saved **NPC Thinking Animation ON/OFF** setting. The first use defaults to **ON**.

- **ON:** after the player's move, the opponent's name is shown with an “is thinking...” message. The existing AI turn is queued for one in-game second later, then the chess session continues automatically.
- **OFF:** the NPC reply uses the previous immediate-processing path.
- The setting affects NPC matches only. Solo practice and puzzle opponent replies are unchanged.
- The one-second delay advances the Cataclysm world. Nearby NPCs and creatures may move during that second.
- This is a short thinking pause/message, **not a moving NPC sprite or animated chess-piece graphic**.
- The old per-player-move World-time charge is not part of this version.

## Career, rating, and records

### Player rating

- A new player profile starts at **0 Elo**.
- The player rating is capped between **0 and 2900**.
- Rated results update the rating using a **Glicko-1-style** calculation with rating deviation (RD). RD represents uncertainty in the rating; it is not extra Elo points.
- A new profile starts at RD 50. Rated games generally reduce uncertainty, while inactivity allows RD to rise again.
- Rating changes depend on the opponent's rating and confidence, the player's RD, the result, and the mod's win-performance adjustments. A win streak can also contribute a small bonus.
- Solo practice and puzzle activity do not change rated-match Elo.

### Rank names

| Rating threshold | Rank |
|---:|---|
| 0 | Novice |
| 400 | Beginner |
| 800 | Casual Player |
| 1200 | Club Player |
| 1600 | Advanced Player |
| 2000 | Expert |
| 2200 | Candidate Master |
| 2400 | Master |
| 2600 | Grandmaster |

### Career overview

The Career Profile tracks the player's display name, current Elo, rank, peak Elo, league position, total rated games, wins, draws, losses, win/draw/loss rates, best-game review accuracy, current and longest win streak, and the highest-rated opponent beaten. The player display name can be changed and is limited to 15 characters.

### Match History

The in-game Match History keeps summaries of the **10 most recent completed rated NPC matches**, newest first. A summary can include the opponent's name, Intelligence and Elo, the result, Elo before and after the match, rating change, finish reason, and last recorded move. Lifetime career totals continue beyond the 10 displayed summaries. An unfinished match is shown separately until its result is finalized.

### Last Review

After a rated NPC game, open **Chess Career Profile → Last Review**. It contains the detailed move-by-move review, including:

- A numbered ply sequence with the actor's name and the move.
- The player's moves played, opponent moves played, total plies, and number of player moves graded.
- An estimated accuracy percentage.
- Move grades: **Brilliant**, **Best move**, **Good move**, **Inaccuracy**, **Mistake**, and **Blunder**.
- A short reason or tactical/positional note for each reviewed move.
- A final resignation event when a player or NPC resigns. This terminal event is displayed in the review but does not increase the chess ply count.

The review uses the mod's own evaluator, threat checks, and limited reply checks. It is a learning aid, not Stockfish analysis or official Chess.com accuracy. Forced moves count as moves played but are excluded from the accuracy denominator.

### Last Match Screenshot

**Chess Career Profile → Last Match Screenshot → Full Match** opens a full-screen compact transcript for the latest saved rated match.

- It uses compact `P:` / `AI:` coordinate notation in chronological order.
- The compact sequence is intentionally unnumbered; the detailed Last Review is the numbered view.
- It prints 15 plies per row and includes the result/finish information and last played move.
- Resignation is appended as `P>Resign` or `AI>Resign` after the moves; it is not counted as a ply.
- The full-screen layout is designed to make long games easier to capture in one phone screenshot, but actual fit and readability depend on the game's display scaling and device.

**This mode does not create a PNG, write a screenshot file, or copy the transcript to the Android clipboard.** Use the phone's normal screenshot function to capture the full-screen view.

## World Chess League and simulated matchmaking

The league is designed around **300 competitor slots**: the player plus a pool of 299 named NPC rivals. The leaderboard does not start with all 299 rivals already discovered; it grows as the player completes rated face-to-face matches and registers those opponents. Rankings are recalculated using current ratings and displayed in Elo order; the player's rank is calculated against the discovered rivals. NPCs that have the same Elo as the player are ranked ahead of the player for tie handling.

### Rival activity

- Registered rivals keep persistent Elo profiles.
- The mod runs up to **10 abstract NPC-versus-NPC match simulations per in-game day** once at least 20 rivals have been discovered. The number of simulations scales upward as the discovered roster grows from 2 to 20.
- Simulated results use the rating gap to calculate expected score and draw probability, then update both rivals' ratings using rating-style calculations.
- The league records a rival's latest opponent and result, as well as whether the rival moved up or down in the rankings.
- These are mathematical rating simulations. The rivals do **not** play out full chess boards or generate complete move transcripts for these daily league matches.

### Device matchmaking

- **SEE WHO'S ONLINE** shows the current simulated availability of discovered rivals.
- Availability refreshes on the in-game daily cycle; it is not a real network status.
- **PLAY MATCHMAKING** selects an available league rival and starts a rated chess game using the regular chess board and NPC AI.
- An unfinished league match reserves its opponent and can be resumed from an electronic device using **PLAY MATCHMAKING**.
- The match is local to the save. There are no accounts, remote opponents, online servers, or human-versus-human network games.

## Chess Puzzle Mode — 170 offline levels

Open the chess controls and choose **Chess Puzzle**. Each level loads a prepared position; solve the required checkmate sequence by selecting pieces and destinations through the normal move menus.

| Difficulty | Levels | Objective |
|---|---:|---|
| Easy | 30 | Checkmate in 1 |
| Medium | 40 | Checkmate in 2 |
| Hard | 50 | Checkmate in 3 |
| Very Hard | 50 | Checkmate in 4 |
| **Total** | **170** | **Offline checkmate puzzles** |

Puzzle features:

- Ready-made starting positions; no need to set up pieces yourself.
- Normal move legality and king-safety validation.
- For multi-move puzzles, the recorded opponent reply is played between the player's moves.
- The level is completed only after the final mating move.
- **Show hint**, **Show solution**, **Retry this level**, next-level/category navigation, and exit controls.
- Completed levels are saved per character and marked in the level selector.
- **See the board** lets you inspect the final position after solving.
- Puzzle play does not affect rated Elo or Smart Review accuracy.

The included positions and principal solution lines are adapted from publicly presented Lichess puzzle records. The source puzzle IDs are retained. The multi-move principal lines were checked for legal moves and checkmate on the final ply, and symmetry variants were revalidated. The selector follows the recorded solution line; it is not a full chess engine proving every possible defensive branch. See [`CHESS_PUZZLE_CREDITS.txt`](chess_board/CHESS_PUZZLE_CREDITS.txt) for dataset attribution and the CC0 1.0 license reference.

## Chess sets, crafting, and item values

All six chess-set items open the same chess interface when activated. The sets differ in appearance, materials, weight, volume, and barter value.

| Item | Internal item ID | Weight | Volume | Post-apocalyptic base value |
|---|---|---:|---:|---:|
| School Plastic Chess Set | `school_chess_set` | 650 g | 750 ml | $2.50 |
| Portable Chess Board | `chess_board` | 900 g | 750 ml | $5.00 |
| Wooden Chess Set | `wooden_chess_set` | 1 kg | 1 L | $10.00 |
| Tournament Chess Set | `tournament_chess_set` | 1.2 kg | 1.25 L | $35.00 |
| Military Travel Chess Set | `military_travel_chess_set` | 500 g | 500 ml | $45.00 |
| Antique Collector Chess Set | `antique_chess_set` | 1.5 kg | 1.5 L | $120.00 |

These are the items' base post-apocalyptic barter values. A trader's final offer can change with condition, barter skill, merchant/faction settings, and other trade modifiers.

### Crafting recipes

The three common sets have reversible, auto-learned Fabrication recipes. The listed thread and sinew are consumed and are not recovered when the item is disassembled.

**School Plastic Chess Set**

- Fabrication 4; 8 hours.
- Required qualities: CUT 1 and SEW 1.
- Components: 12 plastic chunks, 2 polycarbonate sheets, 3 scrap, 2 sheet cotton, 40 thread, 1 superglue, and 1 duct tape.

**Portable Chess Board**

- Fabrication 5; 10 hours.
- Required qualities: HAMMER 1, SAW_M 1, CUT 1, and SEW 1.
- Components: 4 two-by-fours, 16 nails, 3 sheet cotton, 2 leather, 60 thread, 10 sinew, 2 superglue, 1 duct tape, and 2 scrap.

**Hand-carved Wooden Chess Set**

- Fabrication 5; 10 hours.
- Required qualities: HAMMER 1, SAW_M 1, CHISEL 1, CUT 1, and SEW 1.
- Components: 6 two-by-fours, 20 nails, 3 sheet cotton, 3 leather, 80 thread, 20 sinew, 2 superglue, 2 duct tape, 1 fur, and 3 scrap.

The tournament, military travel, and antique sets do not have crafting recipes in this package.

## Finding chess sets in the world

The mod defines common and rare chess-set distribution groups. The percentages below are the relative weights inside those groups, not guaranteed counts of items in a building:

| Distribution | Contents and relative weights |
|---|---|
| Common | School 45%, Portable 35%, Wooden 20% |
| Rare | Tournament 50%, Military Travel 35%, Antique 15% |
| World-spawn group | Common group 85%, Rare group 15% |

The included optional installer adds or preserves a chance to spawn chess sets in matching building mapgen definitions. The percentages below are the configured chance for each matched building mapgen definition:

| Building category | Chance per matched building mapgen |
|---|---:|
| Houses | 2% |
| Schools | 4% |
| Libraries | 8% |
| Bookstores | 6% |
| Pawn shops | 7% |
| Military surplus stores | 4% |

**Natural loot integration is optional.** Enabling the mod alone does not patch the base game's building mapgen files. To install the spawn rolls, use the included script:

1. Open a terminal on a computer with Python 3 and access to the game's `data/` directory.
2. Preview the changes first:

   ```bash
   python install_world_spawns.py /path/to/Cataclysm-DDA/data --dry-run
   ```

3. If the preview is correct, run it without `--dry-run`:

   ```bash
   python install_world_spawns.py /path/to/Cataclysm-DDA/data
   ```

The script searches the game's `data/json/mapgen` directory (or `data/json` as a fallback), detects existing chess-set entries to avoid duplicates, and creates `.chess_backup` copies before changing files. A dry run writes nothing. The script also removes legacy `CHESS_BOARD_ACCESSORIES` mapgen rolls. It does **not** add the Survivor's Chess Album or Chess Match History Log to natural loot.

## Extra paper items

Two paper items are defined in the item JSON:

- **Survivor's Chess Album** (`chess_collection_album`) — opens the saved chess-set collection view.
- **Chess Match History Log** (`chess_match_log`) — shows the ten most recent completed rated NPC match summaries, newest first; it is not a full move-by-move record.

These items are intentionally **not included in natural loot groups** in this release. The career profile already provides the main in-game route to view match records.

## Custom item art

The package includes six original 32×32 pixel-art tile cells in `chess_board/chess_sets.png`. They are mapped to the six chess-set item IDs through `mod_tileset.json` and support these internal tileset IDs:

- Ultica — `UltimateCataclysm`
- Chibi Ultica — `Chibi_Ultica`
- UndeadPeople — `UNDEAD_PEOPLE`

The visible art is kept compact within each 32×32 tile. The mod does not overwrite the original tileset files. ASCII mode cannot display the custom images. See [`CUSTOM_ITEM_ART_GUIDE.txt`](chess_board/CUSTOM_ITEM_ART_GUIDE.txt) for the exact item IDs and troubleshooting steps.

## Saved data and match continuity

The mod stores its chess state in character variables. Depending on the mode, saved information includes the board position, side to move, castling/en-passant state, move and capture history, the active rated match, opponent identity, rating data, career statistics, puzzle completion, and league rival records.

- An unfinished face-to-face match resumes by talking to the same NPC.
- An unfinished device matchmaking game resumes from an electronic device with **PLAY MATCHMAKING**.
- Practice mode cannot replace an unfinished rated match.
- A completed rated game is added to career history after its result is finalized.
- The screenshot transcript is a formatted view of the last saved rated game, not a separate screenshot file.

Always back up saves before replacing the mod, especially when updating an existing world.

## Technical contents

```text
README.md
chess_board/
├── modinfo.json
├── mod_tileset.json
├── chess_sets.png
├── eocs/
│   ├── chess_board_eocs_000.json
│   ├── chess_board_eocs_001.json
│   ├── ...
│   └── chess_board_eocs_025.json
├── json/
│   ├── chess_board_effects.json
│   ├── chess_board_items.json
│   ├── chess_board_loot.json
│   ├── chess_board_npc_dialogue.json
│   └── chess_board_recipes.json
├── CHESS_PUZZLE_DATA.txt
├── CHESS_PUZZLE_CREDITS.txt
├── CHANGELOG.txt
├── CUSTOM_ITEM_ART_GUIDE.txt
├── world_spawn_integration/
│   ├── README.txt
│   └── install_world_spawns.py
└── patch / maintenance / AI review reports
```

The 2,858 EOC definitions contain the chess logic, menus, move validation, NPC AI, ratings, league, career views, and puzzles. In v0.9.9.132, these definitions are split across 26 numbered JSON files to reduce the size of each individual input file. Keep all numbered files together; do not delete, rename, reorder, or merge them.

## Compatibility, testing, and known limits

### Static checks performed on this archive

- ZIP integrity test passed.
- All 33 JSON files in the v0.9.9.132 package parsed successfully.
- The EOC file contains 2,858 effect-on-condition definitions, with no duplicate IDs.
- All 2,858 EOC IDs were checked for uniqueness.
- 9,743 direct EOC calls were scanned; no unresolved direct targets were found.
- 2,450 selector values were scanned; no unresolved selector strings were found.

### Tests not performed

- The archive has not been loaded by the native Cataclysm: DDA 0.I-1 JSON loader in this environment.
- No Android in-game launch, touch interaction, save migration, or gameplay test was performed for this package.
- No target-device performance benchmark was performed, including the large EOC file and the AI's per-candidate board scans.
- NPC Elo has not been benchmarked against Stockfish or another reference engine.

### Known limitations to understand before playing

1. **Not real multiplayer.** Device “online” features are save-local simulations, not Internet play.
2. **Not a full engine.** The NPC AI does not search several moves ahead with minimax or alpha-beta.
3. **League games are abstract.** Rival-versus-rival matches update ratings from expected results; they do not play full chess games on a board.
4. **Thinking pause advances world time.** The one-second delay can allow nearby world actors to move. It is not a visual sprite animation.
5. **No direct square tapping.** Use the piece and destination selectors.
6. **Screenshot mode is a view.** The phone's screenshot function captures it; the mod does not export an image or clipboard text.
7. **Puzzle solutions are curated lines.** The selector follows the stored principal solution, not an engine search through every possible defense.
8. **Draw handling is limited.** The active path clearly handles stalemate, recognized insufficient material, fivefold repetition, and the 75-move rule. Threefold and 50-move claim handling are not confirmed in this build.
9. **Insufficient-material detection is not exhaustive.** It recognizes common dead positions rather than every theoretically drawn material configuration.
10. **Large amount of game logic.** The EOC definitions remain extensive even though they are split into 26 files. The split does not guarantee faster loading; test performance on the actual device and game build.

## Credits and licensing

- Mod author field: **Sayla Jay**.
- Puzzle data attribution and license information: [`CHESS_PUZZLE_CREDITS.txt`](chess_board/CHESS_PUZZLE_CREDITS.txt). The referenced Lichess public puzzle dataset is released under **CC0 1.0 Universal**; the file documents the curated source references and transformations used here.
- Custom chess-set art is described by the included `CUSTOM_ITEM_ART_GUIDE.txt` as original generated sprites.
- **No separate license for the mod's JSON code and other original mod content is included in this archive.** Add a root `LICENSE` file before inviting reuse, redistribution, or contributions, and choose the license that reflects the author's intent. The puzzle dataset's CC0 status does not automatically license the entire mod.

## What's new in v0.9.9.132

Version 0.9.9.132 is a packaging and loading-structure update built from the v0.9.9.130 feature set. It preserves the existing chess features and divides the large EOC definitions into 26 numbered JSON files.

- All 2,858 original EOC objects are retained in their original order.
- The v0.9.9.130 NPC Thinking Animation ON/OFF setting is preserved.
- Chess rules, AI logic, rating calculations, league features, puzzles, save variables, items, recipes, dialogues, spawn installer, and graphics are preserved.
- The split reduces the largest individual JSON text input, but it does not reduce the total number of EOC definitions or guarantee faster loading.
- **Installation:** completely remove the old `chess_board` folder before installing this version. Do not merge old and new folders, and do not keep the old `chess_board_eocs.json` beside the numbered files.

The package passed static JSON and reference checks. It has **not** been tested through the native game loader or on Android in this environment. See [`PATCH_REPORT_v0.9.9.132_SAFE_SPLIT_LOADING.txt`](chess_board/PATCH_REPORT_v0.9.9.132_SAFE_SPLIT_LOADING.txt) and [`Chess_Board_Mod_Performance_Audit_v0_9_9_132.txt`](chess_board/Chess_Board_Mod_Performance_Audit_v0_9_9_132.txt) for details.

The NPC Thinking Animation introduced in v0.9.9.130 remains available: ON displays an “is thinking...” message and runs the NPC reply one in-game second later; OFF processes the reply immediately. The pause advances world time.

For the full development history, see [`CHANGELOG.txt`](chess_board/CHANGELOG.txt).

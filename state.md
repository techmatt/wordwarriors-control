# wordwarriors — state

Status, plan, open items and flags; the wavefront, not a history (trimmed session 16). Changed only through conductor requests. Design: `design.md`. How the game works: the repo's docs; Matt's game rulings: the repo's `docs/rulings.md` (131) (`docs/episode.md`, `docs/systems.md`, `docs/content.md`, `docs/qa-findings.md`, README, CLAUDE.md). Past items: their reports and git history.

Every item for Matt sits in exactly one place. **Waiting on Matt**: what queued or next work is blocked on, raised every session start. **Open questions**: decisions for upcoming work, asked once, then to **Paged** with the planner's default. **Paged**: raised only by Matt, or when a prompt already touching that code can carry it.

## Repos

- `wordwarriors`: ../wordwarriors (game code). Run target `game` (port 5240 since conductor 119, Nov 14). Voice build needs `uv` on PATH.

## Where it stands (conductor session 19 closed 2026-12-26 ~8:05am)

- **The episode:** bedroom wake-up → entry-hall warm-up (sounds only, no letter names) → the quest place's hub (a story scene ending in a gift word, on a spot drawn for that story) → two side rooms (door a alternates Charge, two words a visit, and the Stretchy Bridge; door b the Shape-Shifter in 3 episodes of 7, never two running, else the rhyme room, fetch frames or the word machine; no side-room game repeats from last episode) → battle 1 → retreat and the attic's counter sentence → battle 2 → the reformed villain's sorry → victory scene → recap. Cast (everyone but the family plays both sides since 208: good Tiamat an ally, EvilRilla a villain with his own car chase; before them the newest allies were good Kronos and good Bavmorda (200), before them good Smaug and good Jörmungandr (194; both dragons sit on both lists, never both sides in one episode); the villains' newest are Seraphina, Scar, Meryl, Jasmine and Anna (199), each with a fight of its own; no family member but Evil Julia is ever a villain (Matt, 2026-12-22 and 12-24); before them Kronos (195: a titan with time theming, counter KEY, his own `titan_showdown` fight, Evil Kronos a size-2.4 battle giant)), places, fights (Evil Smaug's story fight in about half his episodes), rooms and words are drawn per episode, with rotation memory.
- **Less idle, more active learning (Matt, 2026-12-23, standing; 207):** nothing in an episode waits for Dad (solo mode is gone); Charge says each sound twice and she casts it, recorded as modelled; two finds in the entry hall, three choices a battle part, two sentences a side room, the attic's damaged note (a little word, then the smudged last one); in battle her partner asks for a thing and she picks its written word to throw it (209, one choice a room's things, recorded as a read); the recap comes before the victory scene. The game stops for her only at a real choice (214, Matt, 2026-12-24). She is still idle most of an episode, in shorter pieces.
- **Choice mode** (174): an adult starts it with 3 / blue on the title or Dad's 2 in the bedroom; Julia picks the ally and the villain on big cards, the rest is drawn, her picks stay out of rotation memory and her play counts.
- **Words:** every live word has its own art. Added this round: FROST POND SAND FANG HELMET GOBLIN; CAPE CAVE FLAME SMOKE ICE; SWORD SHIELD BOW DRAGON CROWN CASTLE WIZARD ROBOT; the stored and `odd` pool and the bedroom toys (DRUM LAMP DUCK BLOCK) are live. UNICORN TEDDY ROCKET BALL are live (189-190). 198's 29 (creatures, story, things, five moves) are live since 199; 206's 40 early-reader words (common vowel spellings, everyday verbs) are live since 207. Four sounds need Matt's recording (`?missing` lists them): AR, ZH, short OO, OY. Little words (206; WAS, THEY, SAID and the like; `LITTLE` in `src/config.ts`): one battle choice an episode, and some sentences blank one; progress kept apart as `little`. `DIFFICULTY` is 2 (Matt, 2026-12-22). `NEW_FIRST` leads every draw with never-read words, steps well-read right ones back and keeps missed ones; `npm run variety:save` simulates from a copy of her save (compare only on seeds spaced by `--runs` or more). Stored: BUSH only; a word waiting for its own picture is derived (`content/art/waiting.ts`), never a `STORED_WHY` line. X-RAY is live as the one exception to the no-letter-name rule (Matt). Nothing on screen keeps a word out: bedroom toys (Matt, 2026-11-16) and glyphs shown that episode (Matt, 2026-11-17; done in 191; the bed's 🛏️ and Charge's rune-gesture rule are kept). An action word is never a picture she picks. `npm run variety` measures reach and repeats.
- **Code rulings (Matt, 2026-11-16, from 179-180):** cite an item in a code comment only where it records a ruling the code obeys, trimming as files are touched (no sweep); `CharacterSpec.description` stays as a documented optional author's note; `CLAUDE.md` keeps the keyboard and sentence-game laws in place.
- **Vocabulary is used broadly (Matt, 2026-12-22):** a word heard, shown or belonging to a character elsewhere in the episode is never a reason to keep it out of a line or a draw. Never put such a check in a prompt. Only the very word she is being asked to read at that moment stays unsaid.- **Julia's progress (186):** the save file `C:\Code\gdrive-sync\wordwarriors\progress\progress.json` (Drive-synced, dated backups beside it, one per play day) is the master; the main checkout's dev server mirrors every write to it and a fresh origin restores from it (`WW_DATA_DIR` moves it). `npm run progress:readout` writes her chart data to `C:\Code\gdrive-sync\wordwarriors\readout`; it feeds the page "Julia's word progress", https://claude.ai/artifact/M2pU2e78mduv8dXySWEUGp. Only `recent` (her last six) holds first tries; `right` and `wrong` count every press. Since December nearly all play is hers (Matt); November mixes in his. Readout of 2026-12-22: about four in five words right first time and steady, long words no harder than short ones, short vowels about even; weakest are the Shape-Shifter and look-alike short words (MAT CAT BAT MAP CAP). It predates difficulty 2 and 224: judge the games by the `tries` log from 224 on. The planner reads the save itself with `read(what="data", name="progress")`.
- **Voice:** Matt's recordings cover every sound the live words use, all passable (Matt, 2026-10-26); F is a whole "fuh" (no hold; blends with F kept off the bridge). `listen.html` plays a word set covering every live sound; power names are called by both sides and teammates in quiet gaps (206; `CALLS` in `src/config.ts`).
- **Session 17 (items 206-214):** 206 the 40 early-reader words, little words and spoken power names; 207 less idle, more doing; 208 good Tiamat and EvilRilla; 209 throwing by reading and the black sedan; 210-213 a retro, general cleanup, hunt 15 and a docs cleanup; 214 no empty presses. Standing from before (the planner's take, Matt may reverse): any word she read always has its effect in battle; ordinary moves keep the villain's half-shrug in battle 1. **Last session (18, items 215-222):** 215 and 218 the eight magic bedrooms, live in Matt's looks (she wakes in all nine in turn, the new ones first; recipe `docs/bedrooms.md`); 216 and 219 Evil Julia, live as a villain (Julia's mirror twin; the four picked looks are costumes she changes between, a move each; the mirror match; counter TEDDY; MIRROR JULIA once good; always beside Julia, the one exception to never both sides), with the recap back to its pre-207 play and the sentence game's turn starting by itself; 217 `docs/words.txt`, the live words by spelling and role (read it before proposing words; `npm run bank:audit` rewrites it); 220 hunt 16; 221-222 the `ALWAYS_VILLAIN` setting, added and emptied again. **Session 19 (items 223-228):** 223 good Santa, with the North Pole and `ALWAYS_ALLY`; 224 the side-room games tuned to Julia's save, and the per-game `tries` log; 225 the escape menu; 226 allies back to the normal draw; 227 a retro; 228 the box's idle CPU (all conductor's; its fixes are in conductor's notes). **Next session:** nothing planned; Matt raises it. Matt still to record short OO, OY, AR and ZH.
## Queued and running

Nothing queued. 224 landed 2026-12-25, tuned from Julia's save: fix-it says its picture's word, longer bridge words, blends in the word machine and rhyme room, missed little words back soon; since then the save's `tries` log keeps first tries by day and game (readout `tries.json`), so judge the games from it next time. Fix-it, bridge, word machine and rhyme room results from before it are not comparable. The escape menu (225; Esc or the gear, mouse only; the keyboard's red is Q) is Math Warriors' 045 and stays in sync with it: a change to one goes to both. Answers in a picked game are recorded (`side_trip`) but never move her draws, so a word mastered only there still counts as new. Good Santa (223) is an active ally, ally only, drawn like any other (`ALWAYS_ALLY` in `src/config.ts` is empty since 226); "always ally X" sets it again. Villains are drawn the normal way; on "always villain X", an item sets `ALWAYS_VILLAIN` in `src/config.ts` to that id (empty: the normal draw).

Her readout: `read(what="data", name="readout")`; `npm run progress:readout` refreshes it.

## Maintenance

Triggers: **bug hunt** after a wave of big features or a new surface; **general cleanup** after ~10 feature items or a large rework; **cleanup** when audit notes pile up; **test cleanup** when a full run has grown ~1.5×; **claude.md cleanup** when CLAUDE.md is long or stale; **disk space cleanup** after much generated media; **content cleanup** only when Matt asks; **trim state** past ~25 KB. Bug hunts start from *Categories to hunt (Matt)* at the top of `docs/qa-findings.md`, and resume from the last hunt's *Where the next hunt resumes*.

- Bug hunt: 220 (2026-12-24, Hunt 16, items 213-219; stopped on yield, nothing left to rule; resume from its *Where the next hunt resumes*). The status sweep has finished every fight.
- General cleanup: 211 (2026-12-24; its deferred calls are in `paged.md`).
- Cleanup: 076 (2026-10-21).
- Test cleanup: 202 (2026-12-22; nothing owed from 105. Next idea: Phaser's frame limit, which keeps battles from running faster than 10x in tests).
- claude.md cleanup: 213 (2026-12-24; 218 trimmed the docs again; `docs/voice-art-pipeline.md` is at its budget, so its next edit needs a trim).
- Disk space cleanup: 204 (2026-12-23; its delete calls are in `paged.md`). Hunt shots are JPEG now (~6x smaller); a hunt's shots thin once its Matt's-calls rows are ruled (`tests/qa/prune.ts`).
- Content cleanup: 127 (2026-10-23, the word audit).

## Waiting on Matt

none

## Open questions

none


## Pending fixes

Each item names the checkpoint it is due from; due items are top-level bullets that say "due" (the digest copies only those). Conductor findings never go here: only in `C:\Code\claude-conductor\planner-notes.md` *For HANDOFF Open*.


## Flags

- **Auto-approve (Matt, 2026-10-22):** every item the planner drafts goes straight to `queue\`; Matt stops what he doesn't want.
- **Memory:** never start the daemon as a Claude Code background command (it dies with that session). Alienware's OCControl/AWCC is gone and memory no longer swings (143, 2026-10-24); the Dell/Alienware Update stack is still installed and could reinstall it (admin removal steps in 143's report). Conductor pauses launches under pressure.
- **Art:** `art:gen` / `art:alts` / `art:pick` in the README; an image costs ~0.25–1% of the 5-hour Codex window, so big art items say what they used. Small art flaws a report notes in passing are fine; don't raise them (Matt).
- **Questions (Matt):** `ask_default_minutes` stays 10; defaults stand when Matt doesn't see a question, and he corrects after. Don't raise timed-out defaults as problems. A question pasted with no context: the planner answers it with its best take.
- **Pauses (Matt, 2026-10-25):** the journey map's 2.6 s, part 1's VS cards (2.3 s) and the hub-to-room ~1.4 s are fine as they are.
- **Ultracode:** on for bug hunts, cleanups and multi-part items; off for items serial on one machine-saturating resource (full test-suite timing runs).
- **Audits (Matt, 2026-10-20):** the planner adds `audit: true` on its own judgment for a big pass through much-changed code, saying so in the reply.
- **Tests (Matt):** faster over thorough where reasonable; `npm test` plus the browser tests covering the change, `test:slow` and `test:all` only when clearly needed (in the repo's CLAUDE.md).
- **Live recorder (Matt, 2026-10-20):** `C:\Code\techmatt.github.io\phonics-recorder.html` is the live hosted copy; since 172 the repo's tools copy it there whenever they rewrite it (`syncHosted`), uncommitted; Matt commits that repo. `?only=<sounds>` gives any targeted set.
- **Storage policy (Matt, 2026-10-18):** git (source, data, recordings, game-sized art) / Drive `C:\Code\gdrive-sync\wordwarriors\` (`art-originals`, `voice-gen`), junctioned and shared into worktrees via conductor.toml / nowhere (rebuildable).
- Auto-push on (`push = true`); `background` globs set; worktrees run `npm ci` at creation.

## Conductor

- Reviewed through 131 (marker in `planner-notes.md`). Live behaviour is in `planner.md` and conductor's HANDOFF *Status*. Still to watch: a bug hunt's memory line against Task Manager, and the first real **pause R**.

## Paged

- **More fight styles:** a building contest for builder Matt, a sea race. Matt revives these when Julia seems bored of the current fights.
- **KID in the Shape-Shifter** (160): it never comes up there; its only neighbour is LID (LIP-LID-KID, too short to be drawn, all fix-it). KIT or KIN would fix it but are poor words. Default: leave; KID is read in the other rooms.
- **Opening's time budget** (165): the 250 ms rune beat leaves `opening.spec`'s 26 s limit to PICK A MOVE! about 1 s of room (seed 2 at 24.9 s). Default: leave; trim the opening if it goes red.
- **Crushing Coil's head is a little blobby** (165). Default: leave until a polish pass touches battle art.
- **Voice fingerprint gaps** (159): `TAIL_SECONDS` / `trimMp3` and `MP3_KBPS` are outside line fingerprints; including them re-synthesises every line. Default: leave (changing them needs `--force`).
- **Voice manifest split per group** (148): saves 30-50 ms a boot. Default: leave (Matt agreed).
- **Meryl's two pictures don't match** (172): the rider (fox 6, ranger) and the on-foot pick and face cards (foot 3, star hem) differ in skin tone and robe. Default: leave as picked; the fix is a redraw of one, or face and pick cards cut from fox 6.
- **Meryl's letters are silent** (172): the tiles over her head aren't voiced. Default: leave; voicing the sounds is a small change in `letterRow`.
- **Cosmetic refactors** (132): split `tests/qa/qa.pw.ts`, a home for `sceneGen`, notes out of `content/art/prompts.ts`. No rush; queue only with other work there.
- **Small code calls** (179): delete `FLIP_TO_FACE` (always true); VoiceBank warns on a `MANIFEST_VERSION` mismatch; rename `src/scenes/minigames` → `src/scenes/parked` and move `sceneGen.ts` out of `src/fx/` (unblocked by 180). Queue with other work there.
- **Unify `firstSound` on the sound-based helper** (Matt, 2026-11-16, from 179): bank.ts's spelling-based one goes; SH/TH distractors change. Queue with other work in the bank or rhyme room.
- **Julia outfits beside Smaug / Jörmungandr** (194): most allies give her a matching outfit; these two (like Ellie, Scar, Meryl, Dada Matt) have none. Default: none; a dragon-rider or sea-explorer outfit is a later art round if Matt wants one.

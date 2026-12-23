## Paged

- **More fight styles:** a building contest for builder Matt, a sea race. Matt revives these when Julia seems bored of the current fights.
- **KID in the Shape-Shifter** (160): it never comes up there; its only neighbour is LID (LIP-LID-KID, too short to be drawn, all fix-it). KIT or KIN would fix it but are poor words. Default: leave; KID is read in the other rooms.
- **Crushing Coil's head is a little blobby** (165). Default: leave until a polish pass touches battle art.
- **Voice fingerprint gaps** (159): `TAIL_SECONDS` / `trimMp3` and `MP3_KBPS` are outside line fingerprints; including them re-synthesises every line. Default: leave (changing them needs `--force`).
- **Voice manifest split per group** (148): saves 30-50 ms a boot. Default: leave (Matt agreed).
- **Meryl's two pictures don't match** (172): the rider (fox 6, ranger) and the on-foot pick and face cards (foot 3, star hem) differ in skin tone and robe. Default: leave as picked; the fix is a redraw of one, or face and pick cards cut from fox 6.
- **Meryl's letters are silent** (172): the tiles over her head aren't voiced. Default: leave; voicing the sounds is a small change in `letterRow`.
- **Cosmetic refactors** (132): split `tests/qa/qa.pw.ts`, notes out of `content/art/prompts.ts`. No rush; queue only with other work there.
- **Unify `firstSound` on the sound-based helper** (Matt, 2026-11-16, from 179): bank.ts's spelling-based one goes; SH/TH distractors change. Queue with other work in the bank or rhyme room.
- **Julia outfits beside Smaug / Jörmungandr** (194): most allies give her a matching outfit; these two (like Ellie, Scar, Meryl, Dada Matt) have none. Default: none; a dragon-rider or sea-explorer outfit is a later art round if Matt wants one.
- **M93, missed words come back late** (203): a median 8-9 episodes in simulation; a bigger weight doesn't cure it and delays new words. Default: leave. Hunt's pick: a due date, back within 5 episodes, at most one such word an episode.
- **M94, one move word can take over** (203): each miss keeps it coming back, so it is the right pad 3-4x its share. Default: leave, as 198 ruled. Hunt's pick: three right reads in a row make it "read well" again; do it with M93.
- **M95, "These stones are quiet. Read them yourself!"** (203): opens every level 2 bridge, three times a visit. Default: leave. Hunt's pick: once a visit, then the usual slide line.
- **Disk, Drive deletes** (204; need Matt's word): `art-originals/alts/` (25 MB, 199's unoffered first drafts) and the archive's passed-on candidates (~115 MB, from 183, 188, 199). Default: keep. Cleanup's pick: delete both, keep the decided rounds' sheets.
- **Disk, live art's full-size originals** (204): ~1.07 GB PNG; lossless WebP would shrink them but every art tool must learn to read it. Default: keep.
- **BUSH back** (206): short OO is its own sound now, so BUSH can return once Matt records it. Default: stays stored.
- **Hosted recorder is behind** (206): the live `phonics-recorder.html` lacks the repo's new cards (executors can't write there); the repo's own copy has them. Default: record from the repo's copy; the next `syncHosted` run from main brings the hosted one level.
- **Little gaps are mostly THE IS OF WAS** (206): the attic's frames hold only those. Default: leave, the battle choice evens it out; more attic frames with the other twelve would fix it.

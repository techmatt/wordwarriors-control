## Paged

- **More fight styles:** a building contest for builder Matt, a sea race. Matt revives these when Julia seems bored of the current fights.
- **KID in the Shape-Shifter** (160): it never comes up there; its only neighbour is LID (LIP-LID-KID, too short to be drawn, all fix-it). KIT or KIN would fix it but are poor words. Default: leave; KID is read in the other rooms.
- **Opening's time budget** (165, 200, 201): `opening.spec` seed 2 is red on main: an eight-rune opening passes its 26 s limit to PICK A MOVE! by about 2 s. Default: raise the limit to 29 s.
- **Crushing Coil's head is a little blobby** (165). Default: leave until a polish pass touches battle art.
- **Voice fingerprint gaps** (159): `TAIL_SECONDS` / `trimMp3` and `MP3_KBPS` are outside line fingerprints; including them re-synthesises every line. Default: leave (changing them needs `--force`).
- **Voice manifest split per group** (148): saves 30-50 ms a boot. Default: leave (Matt agreed).
- **Meryl's two pictures don't match** (172): the rider (fox 6, ranger) and the on-foot pick and face cards (foot 3, star hem) differ in skin tone and robe. Default: leave as picked; the fix is a redraw of one, or face and pick cards cut from fox 6.
- **Meryl's letters are silent** (172): the tiles over her head aren't voiced. Default: leave; voicing the sounds is a small change in `letterRow`.
- **Cosmetic refactors** (132): split `tests/qa/qa.pw.ts`, notes out of `content/art/prompts.ts`. No rush; queue only with other work there.
- **Small code calls** (179, 201), each with its default: delete `FLIP_TO_FACE`; warn on a `MANIFEST_VERSION` mismatch; delete 186's one-time save merge (`mergeProgress`); delete the unused Pun Bot (`joke_bot`) and its picture; leave COT, TRUMPET, TIGER on `SHAPED_PICTURES`. Queue with other work there.
- **Unify `firstSound` on the sound-based helper** (Matt, 2026-11-16, from 179): bank.ts's spelling-based one goes; SH/TH distractors change. Queue with other work in the bank or rhyme room.
- **Julia outfits beside Smaug / Jörmungandr** (194): most allies give her a matching outfit; these two (like Ellie, Scar, Meryl, Dada Matt) have none. Default: none; a dragon-rider or sea-explorer outfit is a later art round if Matt wants one.
- **Words heard before the battle** (200, 201): pads, gift and warm-up still avoid the words that episode's threat, quest line and hub scene say (`saidBeforeBattle`), against the heard-words ruling. Default: drop it.
- **Silent shouts** (201): eight abilities marked `shout: true` never play it. Default: play it, taking the mark off the three that fire every 2.5 s.
- **Shape-Shifter's morph shake** (201) is too weak to see. Default: 1.5, a small visible shake.
- **Victory scenes for Evil Scar, Meryl, Anna** (201): none favours them. Default: Anna joins the snow scene, the others stay unweighted.
- **Own things in the attic sentence** (201): it can say Evil Kronos is scared of the CLOCK and Evil Ozymandias of the ROCKET. Default: add both to `own`.

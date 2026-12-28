# mac-files: the log

Newest last. The files' reasoning before 14 October 2026 is in their headers
and in the history of grimoire and StarGrimoire (README, *History*).

## The files gathered here (14 October 2026)

The nineteen `mac-*.js` files came from grimoire's main, where they were
written, and `mac-rar.js` from StarGrimoire's `js/rar.js`, renamed so that
one rule, a site's `js/mac-*.js`, finds every copy. The maintainer asked
whether the readers belonged in a repository the games share, since three
sites now copy them (grimoire, StarGrimoire, and SnoidGrimoire for
Zoombinis), and chose the account and the name. It was made under e-z-g and moved to ratlizard, beside grimoire, the same day at the maintainer's asking; GitHub redirects the old address.

Two headers changed on the way. `mac-rar.js` no longer calls itself
StarGrimoire's own. `mac-geneva.js` names its licences where they now sit,
in `licences/`, and in grimoire's `res/`.

`utilities/check.mjs` is new: what can be checked with no game's files. The
files load together in a page's order; no top-level name is declared in two
files, which as classic scripts would replace each other silently; and a
resource fork, MacBinary, a zip (stored and deflated by node's zlib) and
fourteen PowerPC instructions written by the files read back as written,
and node's DEFLATE at four levels inflates through `inflateRaw`.
`--control` gives each of the nine parts a fault (a misnamed file, a second
`crc32`, a file that does not parse, one byte flipped in each written file,
an instruction compared with a different word) and all nine were caught.
The decoders' real tests stay in the sites, which have the archives.

## `mac-hfs.js`: index keys at full width, tree files filling their blocks, no start blocks (15 October 2026)

A Cythera disk this wrote for Infinite Mac, with three catalog levels,
mounted and read on Mac OS 7.6, but the Finder could not move a file into a
folder there (error -127) and the game, which creates a file beside its
save without checking the result, read garbage on opening a save in that
folder. The same save opened from another volume, or from the volume's top
folder, loaded. `fsck_hfs` (macOS still checks plain HFS, through
`hdiutil attach -nomount` on a copy) stopped at the extents file's size,
then at a catalog index key of 27 bytes where it expects 37, then at 41
file records with non-zero reserved fields. Three changes, each matching
what Apple's HFS writes on the maintainer's own upload, which `fsck_hfs`
passes:

- an index record's key is padded to the tree's key length, with the
  length byte 37 and the child pointer at offset 38 -- the middle of the
  three forms the header says were mounted; the variable form mounts but
  takes no insertions on 7.6;
- each B-tree file takes as many more free nodes as fill its last
  allocation block, so its logical size is its whole allocation (on volumes
  of 512-byte blocks this was already so);
- `filStBlk` and `filRStBlk` stay 0; the forks are found through the
  extent records.

Rebuilt with the change, the same disk passes `fsck_hfs`, and on 7.6 the
save opens from that folder and saves there. systemless's reader, which
this writer was ported from, only reads, walks the leaf chain without
opening an index node and reads forks through the extent records, so it
has none of the three. grimoire's `hfs_check.mjs` checks all three now;
against the old writer the key length and start blocks fail and the
block fill cannot, its volumes using 512-byte blocks. Whether the
desktop-file alert in the header is the same fault is untested.

## Comments and messages reworded to the wording rules (16 October 2026)

`node tools/wording/wording-check.js` in the workspace (cythera-workbench's
`workspace/tools/wording/`) found 351 places in `js/` where code or data
was described as an agent (says, holds, takes, keeps, wants, refuses) or
with an emphatic "own". Each was reworded in place: comments, and the error
messages of `mac-ppc-asm.js`, `mac-resfork.js`, `mac-rar.js`,
`mac-stuffit.js`, `mac-stuffitx.js`, `mac-qtmusic.js` and `mac-zip.js`. No
grimoire check matches those messages. The one string a page shows,
`mac-rsrc-types.js`'s empty help page ("This page has no text."), moved
grimoire's resource snapshot, re-pinned there; nothing else it hashes
changed. `utilities/check.mjs` passes, and grimoire's `check_all` passes
with the copies. The rule reads one line at a time, so a phrase broken
across two lines ("the archive's" / "own maps") is not caught; the one
seen was fixed by hand.

## The rewording's second pass: sentences rewritten whole (16 October 2026)

The first pass swapped the flagged word for one from the rule's list, one
line at a time, and 34 sentences came out stilted or slightly off ("this
byte gives how many more", "the table has how long it is", "BO sets what
is tested"). Each was rewritten as a sentence after reading the whole
word-diff of the first pass. The one error message changed is `mac-rar.js`'s
"a filter program this page does not recognise". The wording hook and the
whole scan now say to rewrite the sentence rather than swap the word.

## No sentence ends on a dangling conjunction or adverb (20 October 2026)

Sixteen comments that ended on a word left hanging ("as before.", "at
once.", "stored or not.", "the byte after.") were written out in full, in
eleven files; grimoire and the player took the copies. No code changed.

## A PICT's pixels written back (21 October 2026)

`mac-rsrc-types.js` has `pictReplacePixels(data, rgba, W, H)`, with
`pictImageLayout` and `packBitsUnits` beside it: a picture with its one
image's pixels replaced and every other byte as it was, in the same form
(indexed in the same colour table, 16-bit packed by the word, 32-bit
packed by the plane, or the 1-bit bitmap). An unchanged pixel of an
indexed picture is given the index it had; another colour the first exact
match in the table, else the nearest. Grimoire uses it for Replace with a
PNG on a PICT's page, and its `pict_write_check.mjs` round-trips all
twenty-one PICTs of Cythera's two forks through the decoder. The decoder
also returned `end` as undefined for every direct picture
(`decodeDirectBitsRows` names it `p`), corrected in the same change;
nothing read it for a direct picture until the writer. systemless and
alchemy/port draw pictures without returning where the rows end, so neither
has a counterpart to that slip. `utilities/check.mjs` passes, and grimoire's
checks pass with the copy.

## The Finder flags in MacBinary, and the icons, cursors and patterns written back (21 October 2026)

`writeMacBinary` writes `f.finderFlags`, the high byte at 73 and the low
byte at 101, and wrote none before: an application came out without
hasBundle (0x2000), so the Finder never read its BNDL and the application
and its documents had blank icons. A grimoire visitor saw that on the
program Replacement Files gave. `mac-rsrc-types.js` has `rsrcReplaceImage`
and `rsrcImagePlanes` beside `pictReplacePixels`, for ICN#, ics#, icl4,
icl8, ics4, ics8, CURS, crsr, cicn and ppat: an unchanged pixel retains its
bits, so a picture saved and put back unchanged is the same bytes, and the
PNG's alpha is the mask where the resource has one. `paletteIndexer` is the
colour rule the PICT writer used, now shared. `decode1bitIcon` draws an
ICN#'s or ics#'s mask as transparency when asked (`masked`), so that a PNG
saved from one has the mask; the resource snapshot calls it without the
flag and does not move. Grimoire's `image_write_check.mjs` round-trips all
139 image resources of Cythera's two forks. `utilities/check.mjs` passes,
and grimoire's checks pass with the copies.

## Standard names in the readers (22 October 2026)

The last names that were not standard are changed, to match grimoire and the workbench
(`cythera-workbench/doc/GRIMOIRE-NOTES.md`, *Standard names in the code*). A Lite's `centre` key is
`center`. `dclExplode`'s and `inflateRaw`'s `expected` is `outputLength`, because it is a length and
not one side of a comparison, and so is `viseStream`'s and `viseDecodeStream`'s `needed`. In
`writeResourceFork`, `wantedTypes` is `typeOrder` and `known` is `presentTypes`. The VISE reader's
`refused` is `installerError`, StuffIt X's error property `needs` is `requiredFile`, and a MIDI
tempo's `us` is `microsPerBeat`. `utilities/check.mjs` passes, and grimoire's full suite passes with
the copies. Nothing outside these files read `needs` or `us`. Grimoire's two readers of a Lite's
center changed with it. SnoidGrimoire, StarGrimoire and the player copy these files in their next
piece of work.

## The readers' messages reworded (22 October 2026)

At the maintainer's word, the readers' error messages and the text they show
had the plain-English pass grimoire's pages had (`cythera-workbench/doc/GRIMOIRE-NOTES.md`,
under `grimoire/prose-pass-he47ij`). Most read well and stayed. What changed:
a passive became what the page cannot do ("The page cannot write an indexed
image of 16 bits"); the RAR reader's "a length past reason", "numbered out of
turn" and doubled "compressed" went; "yielded", "begins wrongly" and "were
expected" became plain; and the two em dashes in the 68K CODE text became a
colon and a comma. Seven files: `mac-installshield.js`, `mac-qtmusic.js`,
`mac-rar.js`, `mac-rsrc-types.js`, `mac-stuffit.js`, `mac-stuffitx.js`,
`mac-vise.js`. `utilities/check.mjs` passes, and grimoire's full suite passes
with the copies once its resource snapshot moved for the CODE text (the old
hash came back with the two dashes put back alone). The player copies four of
them. SnoidGrimoire and StarGrimoire copy them in their next piece of work.

## The menu color table, and the 16-color icon palette (25 October 2026)

Grimoire's new check against resource_dasm (`utilities/dasm_check.mjs` there)
found both. In `mac-rsrc-types.js`, `mctb` was in `COLOR_TABLE_TYPES`, and it
is a count and 30-byte menu color entries (Toolbox Essentials, 3-156 and
3-157), so Cythera's `mctb` 129 read as one black swatch. `decodeMctb` reads
each entry's menu, item and four colors, names what each color is for, and
stops at the -99 that ends the list. systemless reads the type the same way.
`MAC_4BIT_PAL`, clut 4 of the Mac II to G3 ROMs, had fourteen entries rounded
and two cut to the high byte, and `readColorTable` cuts every other table, so
all sixteen are high bytes now and five entries moved one step.
`utilities/check.mjs` passes, and grimoire's quick suite passes with the
copies, its resource snapshot moved for `mctb`'s line and then `icl4`'s.
SnoidGrimoire, StarGrimoire and the player copy the file in their next piece
of work.

## A QuickTime instrument's loop ends before loopEnd (28 October 2026)

`qtmaRender` in `mac-qtmusic.js` played a sample's loop from `loopStart`
through `loopEnd`, one sample longer than QuickTime 3 plays it, which wraps
at `loopEnd`. Every looped note was flat by the share that sample is of its
loop: 27 cents for the General MIDI flute's 64-sample loop, nothing to hear
for a loop of thousands. Against recordings of Cythera's eleven tunes from
the game, four had been 3 to 15 cents flat; with the loop ending before
`loopEnd`, all eleven are within a cent. grimoire's log has the measurement,
under `grimoire/qt-instruments-v56peg` the same day. The format has no other
implementation here: systemless's tune player is an oscillator synth that
reads no samples. Grimoire and the player copy the file in the same piece of
work.

## "Less" for a subtraction (1 November 2026)

Two comments used "less" for a subtraction: `mac-qtmusic.js`'s stereo law
("the gain times 2 minus it") and `mac-rsrc-types.js`'s strike offset ("that
leftmost column minus kernMax"). Both read "minus" now, by the workspace's
wording rule of the same day. Grimoire and the player copy both in the same
piece of work. StarGrimoire and SnoidGrimoire take them in their next.

## QuickTime's output level, as an option (3 November 2026)

`qtmaRender` scaled every tune so its loudest sample was 0.95, so every
tune came out about as loud as every other, whatever its notes. QuickTime
3.0.2 mixes at a fixed level instead. Its PowerPlug adds each voice's
sample, shifted right by 6, times its 16.16 volume into a 32-bit bus and
shifts the bus right by 11 into a clipped 16-bit sample. That is half of
the sum `qtmaRender` adds up, `QT_OUTPUT_GAIN`, and the comment above
`qtmaRender` has the routines and offsets. With `opts.quicktimeLevel` a tune
plays at that level, clipped at full, and keeps its loudness against the
other tunes. Without it nothing changes. SnoidGrimoire passes it.
Zoombinis' Isle tune at that level predicts a peak of -12.1 dB and an RMS
of -30.2 dB, and a capture of the Mac game measures -12.6 and -30.4.
Grimoire copies the file and does not pass the option until Cythera's
tunes are tested at that level against its recordings
(`grimoire/qt-level-l7ighf` in its handoff). The player and StarGrimoire
take the file in their next piece of work.

## A conversion operator's name (5 November 2026)

`pefDemangle` had no case for a conversion operator, so Cythera's
`__opPc__8TSegLoadFv` came out as `TSegLoad::__opPc()`. CodeWarrior spells
the target type between `__op` and the next `__` in the argument codes, and
the name now reads `TSegLoad::operator char*()`. A name whose type part is
not exactly one argument type stays mangled. It is the only conversion
operator among Cythera's 1,877 traceback names. The workbench's
`cythera_symbols.txt`, recovered separately, has it as `TSegLoad::opPc`, so
neither reading had the type. Grimoire copies the file in the same piece
of work and its `pef_check.mjs` holds the name; with the file as it was,
that case fails. StarGrimoire copies it on its front `mac-pef-copy`, which
lands after this one.

## A resource fork with no resources (15 November 2026)

`openResourceFork` read a fork with no resources as 65,536 types and
stopped with an error. The map stores the type count minus one, so such a
fork stores 0xFFFF, and the count now wraps to 0. EV Override 1.0.2's
installer has one, its 286-byte Sample Plugin, which StarGrimoire met when
it began to open Escape Velocity and EV Override. The reader is not a port,
so no other program was compared. The writer refuses an empty list, so it
never wrote such a fork. `check.mjs` builds one by hand and fails on the
old reader. Grimoire copies the file in the same piece of work, and
StarGrimoire copies it on its front `older-games`, which lands after this
one.

## A picture in bands of rows (17 November 2026)

`decodePict` read the first image opcode alone. Escape Velocity has twelve
version 1 pictures drawn by several PackBitsRect opcodes, one for each band
of rows, nine of them sprite masks, and EV Override has one. StarGrimoire
left those masks out. `findPictImageOpcode` now takes where an image ended
and goes on from there, and `decodePict` draws every image at its
destination within the picture's frame and counts them in `images`. The
decoder is not a port, so no other program was compared. Every Cythera
picture has one image, and grimoire's resource snapshot did not change.
StarGrimoire's `page_check` decodes PICT 1013 as eight bands, 432 × 432.
Grimoire copies the file in the same piece of work, and StarGrimoire copies
it on its front `elders`, which lands after this one.

## Two comments without "at once" (26 November 2026)

The comments above `buildZipBytes` in `mac-export.js` and `openResourceFork`
in `mac-resfork.js` said "at once", which the wording check flags. They now
say "immediately" and "together" (2fe21e0). No code changed. Grimoire copied
both (1.400.5) and StarGrimoire copied them in the same piece of work. That
closes StarGrimoire's last two wording findings.

## Four wording findings in the music and InstallShield readers (29 November 2026)

SnoidGrimoire's wording check found four phrases in its copies of
`mac-installshield.js` and `mac-qtmusic.js`. The implode comment says
"written independently" where it said "written afresh". The comment above
`qtmaRender` drops an "own" and says "retains" for "keeps". The error that
`midiToQtma` throws when it has no model tune now reads "the import has
no tune to take the synthesizer’s name from". No code changed but that
message. Grimoire copied both (1.401.2), and its check_all passed with them.
SnoidGrimoire copies them in the same piece of work. The player copies them
from grimoire in its next piece of work.

## A comment in the resource types reader (9 December 2026)

The wording rules flag `belong` since 8 December 2026. The header of
`mac-rsrc-types.js` now has "this goes beside the other mac-* modules".
No code changed. Grimoire has the same edit, and its check_all passed with
it. The player copied `mac-installshield.js` and `mac-qtmusic.js` from
grimoire on the same front (`GRIMOIRE-NOTES.md`, v1.416.1).

## Every file through the wording rule on code as the subject (16 December 2026)

The wording rule changed on 16 December 2026: code or data is never the
subject of an action verb ("the page reads", "the archive has", "decodeCrsr
reads"). The EV Nova session asked for mac-files to be brought under it, so
that its copies in StarGrimoire pass. `wording-check.js` found 192 phrases
in 20 of the 22 files, and each sentence was written again whole. The check
now finds none.

The rewording also changed the text of about 35 error messages and four
lines a page shows. Each error is now a label and its cause, as in
`unreadable archive (Zip64)`, `StuffIt X: unreadable stream (compressed
with Darkhorse)` and `Unwritable indexed image (16 bits)`. The four page
lines are a help page with no text ("No text on this page."), the LINF
record's note, the ppat's patType note and the 68K code listing's note.
No code changed apart from those strings. No site's code or check matches
on the old wording. `sitx_check.mjs` matches `Darkhorse` and `not the one
StuffIt uses`, and both are still in the messages. `utilities/check.mjs`
now ends on `passed: 10 of 10 checks`.

`node utilities/check.mjs` passed, and with `--control` it caught all ten
faults. Grimoire copied the 19 files it has (1.419.1). Its copies check,
version check, `sitx_check`, `cpt_check` and `pict_bits_check` passed
locally, and the rest of its suite ran on GitHub. The player copied its
eight and updated `www/delv/COPIES.txt`. Its `check_copies.sh` passes for
those eight and fails on `delv-archive.js`, which grimoire changed for
Play as on 9 December 2026 (420dd59) and the player has not copied.
StarGrimoire copies the files in the EV Nova session.

## Error messages the wording check missed (17 December 2026)

The EV Nova session ran a looser search, with no condition on the word
after the verb, and sent six sentences `wording-check.js` passes because no
object it knows follows the verb: "a filter program this page does not
recognize", "which this page does not decompress" (twice), "header + map
need 286 bytes", "that file does not begin like a TrueType font" and
"table runs past the end of the file". A search for the same shapes found
22 more in nine files: "runs past the end" in most of them, "does not begin
with" in the MIDI and Arsenic readers, "the catalog fails its CRC-32", "a
DCL match reaches", "DCL stream made", "the data gave", "font has an empty
bit image" and "that font draws with PostScript outlines". Each is now a
label and its cause, or "is past the end". The zip message keeps
`method 12 (bzip2)`, which `zip_check.mjs` matches.

`node utilities/check.mjs` passed 10 of 10, and `--control` caught all ten
faults. In grimoire (1.419.2) the copies check, version check, `sitx_check`,
`cpt_check`, `zip_check`, `pict_bits_check`, `resfork_write_check` and the
resource snapshot (still `e7a4e3583ea2`) passed. The player's four copies
and their hashes are updated, and its `page_smoke` and `zip_smoke` passed.

## An HFS reader (17 December 2026)

`js/mac-hfs-read.js` is new, at the maintainer's request through the
Zoombinis session: SnoidGrimoire is to open the Mac side of the Zoombinis
CD. `readHfsVolume` reads a classic HFS volume, bare or in an Apple partition
map, and lists every file with its path, type, creator, Finder flags, dates
and fork lengths. A fork is read only on a call of `readData()` or
`readRsrc()`, and a source can be `{ size, readAt }` or a Blob, so the
101 MB CD is never read whole. On the CD, 2 MB was read before any fork. It
is a port of cythera-workbench's `tools/hfsimage.py`. Unlike that script, it
follows the catalog's own extents into the overflow tree too, and a partition
map is read as the Linux kernel reads one. Grimoire has no copy, so no site's
checks are in the way.

machfs is the oracle (`~/e-z-g-zoombinis/program/venv`). A listing script and
a comparison are in the workspace's `work/hfs-read/`, with every file's path,
type, creator, Finder flags, fork lengths and both forks' SHA-256. There are
no differences on the Zoombinis CD (76 files) or on four Infinite Mac system
disks and one work disk (2,300 files), whose overflow trees have forks in more than
three pieces. The CD's overflow tree is empty. machfs leaves the Finder's
desktop files out of its list (Desktop DB, Desktop DF, the older Desktop),
and the reader keeps them, since they are in the catalog. With one byte of
one fork changed, the comparison reports it.

Type and creator are decoded as Mac Roman byte for byte, not through
`fourcc()`: the QuickTime extensions' creator starts with 0x8C ("ånd6"), and
the `Icon\r` files have the type 0x00000000, which `fourcc()` would show as
"?nd6" and "????". HFS Plus, an HFS Plus volume in an HFS wrapper, and MFS
are each an error with its name.

`node utilities/check.mjs` has a new part, `hfs`: a volume from
`writeHfsImage` read back bare and in a partition map, both forks of both
files the same. It passed 11 of 11, and `--control` caught all eleven
faults.

## StuffIt X: a damaged length is an error, not a loop (28 December 2026)

In `js/mac-stuffitx.js` a position is a count of bits, and the shifts in
JavaScript are of 32 bits. A length of 512 MB in a damaged file was therefore
a jump back to the start of the file. One damaged copy of an add-on of 12 KB
took 55 seconds to end in an error, with the page stopped. `sitxSkip` and
`sitxSeek` give an error now for a place past the end, and so do a fork's
number past any count the file could hold and a stream with a bad length.

XADMaster, the source of the port, has positions of 64 bits and is without this
fault. Of 9,000 damaged copies of three add-ons, the slowest is half a second
now. In grimoire, `sitx_check` has a case for it, and the other cases there
pass with the same forks as `unar`. The same test with damaged files found
nothing in the readers of BinHex, StuffIt, zip, Compact Pro, Installer VISE,
HFS and resource forks.

`js/mac-qtmusic.js` has two errors more in `midiRead`, for a file of 0 ticks
to a beat and for a number of more than four bytes. The time of a note was
infinity, or so large that the rest before it was a loop without an end in
`qtmaWrite`. The 44 MIDI files of `~/cythera-music` are imported with the
same result, and grimoire's `midi_import_check` has a case for each error.

`js/mac-rsrc-types.js` has "1 entry" for the jump table of a `CODE` 0 with one
entry. It was "1 entries".

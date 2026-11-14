# Known limitations

Places where Packscope cannot see everything, or rates something more simply than the game.

## The same language key in different namespaces

Packscope compares language entries **per file**: `assets/<namespace>/lang/<language>.json`. The game, however, puts
the entries of **all namespaces** of a language into one table. If two packs define the same key in **different
namespaces** (for example one in `minecraft/lang/en_us.json`, the other in `somemod/lang/en_us.json`), one of them
wins, but which one does **not** depend on the pack order. Packscope does not report this case. It is rare; if a text
in the game does not change although your pack is on top, look for the key in other namespaces.

## Dynamic packs are scanned approximately

Packs that mods build while the game runs have no file Packscope could read. They are listed through the game, in the
usual resource folders only, and can miss files elsewhere. The report marks them as **approximate**. See
[[Compatibility]].

## Text files with other line endings

Harmless duplicates are recognised by size and checksum. Two text files (`.json`, `.properties`, `.txt`, …) with the
same content but different line endings (Windows and Unix) are different bytes, so they count as a conflict, not as a
harmless duplicate.

## Blockstates are rated as whole files

The game merges `blockstates/*.json` **per block state**. Packscope rates them as whole files: if two packs have the same
blockstate file, the higher one wins all of it. The detail window marks these rows with *merged per block state in
game*. In practice packs almost always cover all states of a block, so the result is the same; if a pack only defines
some states, the lower pack still provides the others.

## Icon over the "..." of very long titles in Packed Packs

Packed Packs cuts long titles only at the edge of the entry, and its API offers no way to make the title narrower. With
a very long title the Packscope icon covers the "..." at the end. See [Packed Packs](Packed-Packs#very-long-titles).

## Only active packs

Inactive packs are not rated. Packscope does not tell what a pack in the left list would override if you activated
it. Activate it and look; the icons update at once.

## Resource packs only

Datapacks are not supported.

# FAQ

**Does the server need Packscope?**
No. Packscope is client only. On a dedicated server it loads and does nothing, and you can join servers without it.

**Does Packscope change my packs or the pack order?**
No. It only reads. It writes only its own files: reports and cache in `packscope/` and the markings in
`config/packscope-intended.json`. The order is applied by Minecraft when you press "Done", as always.

**Does it slow down the pack screen?**
Scanning and evaluating run in the background with a cache. The screen opens as before; for a moment the icons may
show "Checking ...".

**Why does a pack have no icon?**
It has no conflict with other resource packs (replacing files of mods or Minecraft is not a conflict), or all its
conflicts are marked as intended and `showIntendedSymbol` is off, or it is in the left list (not active). "Default" and
"Mod Resources" never get an icon. See [Status icons](Status-Icons#when-there-is-no-icon).

**Why is "Overrides other packs" not a warning?**
Like in Mod Organizer 2, in a list of packs someone has to be on top. Overriding is normal. Only red and yellow icons
point to a problem.

**A pack says "Completely covered", but I marked its conflicts as intended.**
That is on purpose. A pack that has no effect at all is always worth a look, so this warning cannot be marked away.

**What does "approximate" in the report mean?**
The pack is built by a mod while the game runs, and Packscope could only list it through the game. It may miss files
outside the usual resource folders. See [[Compatibility]].

**Why are language entries of some languages not counted?**
By default only `en_us` and your selected game language count, because the game loads only these. Turn on `allLanguages` to
see all languages. Also see [Known limitations](Known-Limitations#the-same-language-key-in-different-namespaces).

**Two packs have the same file, but there is no conflict.**
Either the files are byte-identical (harmless duplicate), or it is a file the game merges (atlases, fonts, new
language keys, `sounds.json` without `"replace": true`). See [Conflict rules](Conflict-Rules).

**I updated a pack and my marking still works. Why?**
Markings match by base name: the version numbers in the file name are ignored. See
[Intended conflicts](Intended-Conflicts#base-name).

**Does it work with Packed Packs?**
Yes, Packed Packs 2.3 or newer is supported: icons, tooltips, right-click items, folders and profiles. See
[Packed Packs](Packed-Packs).

**Does it work with datapacks?**
No. Packscope only covers resource packs; the datapack screen stays unchanged.

**Where are the reports?**
In `packscope/reports/` in the game folder: `packscope-report.md` and `packscope-report.json`. See
[Reports and commands](Reports-and-Commands).

**How do I start over?**
Delete `config/packscope-intended.json` (or use "Remove" in "All packs → Markings") and run `/packscope rescan`.

<p align="center">
  <img src="https://raw.githubusercontent.com/Drehverschluss/Packscope/main/src/main/resources/packscope.png" alt="Packscope" width="160">
</p>

# Packscope

Packscope shows **resource pack conflicts** right in the resource pack screen, like the conflict view of
**Mod Organizer 2**: which pack overrides which, which files win, and which packs have no effect at all any more.
Minecraft 1.21.1, NeoForge, client only.

![Resource pack screen with Packscope icons](https://raw.githubusercontent.com/Drehverschluss/Packscope/main/docs/images/wiki/screen-vanilla-menu.png)

## At a glance

- **An icon on every active pack** in the resource pack screen: overrides other packs, is overridden, both, or a
  warning (completely covered, against marking, replaces sounds). See [Status icons](Status-Icons).
- **A tooltip** on the icon names the packs it overrides and the packs that override it, with numbers. See
  [Pack screen](Pack-Screen).
- **A detail window** (click the icon) lists every file, language entry and sound event, grouped by pack, with a
  **texture preview** of every version side by side. See [Detail window](Detail-Window).
- **Live:** move a pack up or down and the icons update at once, before you press "Done".
- **Intended conflicts:** mark a pair once as "intended", its icon turns grey, and every new overlap stands out. If a
  marked pair ends up the wrong way round, Packscope warns. See [Intended conflicts](Intended-Conflicts).
- **Reports** as Markdown and JSON, from the detail window or with `/packscope report`. See
  [Reports and commands](Reports-and-Commands).
- **Read only:** Packscope never changes packs, the pack order or files of other mods.
- **Optional [Packed Packs](https://www.curseforge.com/minecraft/mc-mods/packed-packs) support:** the same icons, tooltips and detail
  window in the Packed Packs screen, plus right-click menu items. See [Packed Packs](Packed-Packs).

## Quick start

1. Install NeoForge 21.1.265 or newer for Minecraft 1.21.1.
2. Put the Packscope jar into the `mods` folder of your **client**. A server does not need it (if it is there, it does
   nothing).
3. Open *Options → Resource Packs* and look at the icons in the right list. See [Getting started](Getting-Started).

| Mod | Version | Needed |
|---|---|---|
| NeoForge | 21.1.265 or newer | yes |
| [Packed Packs](https://www.curseforge.com/minecraft/mc-mods/packed-packs) | 2.3 or newer (tested with 2.4.0) | no, optional |

Packscope only covers **resource packs**. Datapacks are not supported; the datapack screen stays as it is.

## Pages

| Page | Content |
|---|---|
| [Getting started](Getting-Started) | First look: icons, tooltip, detail window, live order, report |
| [Status icons](Status-Icons) | Every icon, its meaning and when it appears |
| [Pack screen](Pack-Screen) | Icon, tooltip line by line, live evaluation, "Conflicts" button |
| [Detail window](Detail-Window) | "This pack" and "All packs", sections, search, filter, texture preview |
| [Intended conflicts](Intended-Conflicts) | Marking pairs, "Against marking", `packscope-intended.json` |
| [Packed Packs](Packed-Packs) | Icons, right-click menu, folders and profiles in Packed Packs |
| [For pack makers](For-Pack-Makers) | Sorting a modpack with Packscope and shipping the markings |
| [Reports and commands](Reports-and-Commands) | `/packscope report`, `/packscope rescan`, report files |
| [[Configuration]] | All options of `packscope-client.toml` |
| [Conflict rules](Conflict-Rules) | What counts as a conflict, file type by file type |
| [[Compatibility]] | Packed Packs, KubeJS, built-in and dynamic packs |
| [Known limitations](Known-Limitations) | What Packscope cannot see or rates differently from the game |
| [[FAQ]] | Common questions |
| [[Credits]] | Idea, Packed Packs API, license |

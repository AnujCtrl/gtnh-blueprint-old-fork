# GTNH Blueprint

> Fork of [philipxjm/gtnh-blueprint](https://github.com/philipxjm/gtnh-blueprint),
> with the setup updated for Claude Design's move into Claude. Standalone
> claude.ai/design closed on 14 December 2026.

A design system for Claude Design that builds GregTech: New Horizons 2.9
buildings out of real pack blocks, and exports them as schematics you can
print in game.

You describe a building, and Claude Design's agent builds it from these
components. It draws the result in 3D with the pack's own textures, lists the
materials, and exports a `.schematic` for Schematica or WorldEdit.

![A marble cottage with an ArchitectureCraft brick roof and glazed windows, in the Structure viewer](https://philipxjm.github.io/gtnh-blueprint/img/cottage.jpg)

Screenshots and a walkthrough: **https://philipxjm.github.io/gtnh-blueprint/**

## What's in it

- **6,360 building blocks** dumped from GTNH 2.9.0-beta-3, including stone,
  wood, glass, chisel variants, stairs, slabs, logs, fences, panes, doors and
  torches. Direction metadata is handled for you.
- **Forge Multipart microblocks:** `<Strip>` (strips, posts and pillars) and
  `<Corner>` (nooks, corners and notches).
- **All 106 ArchitectureCraft shapes:** `<ArchShape>` covers roof tiles,
  ridges, valleys, slopes, cornices, columns, capitals, arches, windows with
  glass, banisters and balustrades. They're drawn the way the mod draws them,
  including roof pieces that join their neighbours.
- **Colour gradients:** `<Gradient>` fills a box or a hollow wall with blocks
  stepping in colour between waypoint blocks. Steps are matched in CIELAB
  colour space; the modes are bands, dither, noise and map, all seeded so
  they repeat exactly. `<GradientStrip>` shows the palette a gradient picks.
- **`<Structure>`:** the 3D view, with a layer slider, an optional grid, a
  material list (with sawbench recipes for shapes), and three buttons:
  **Export .schematic** (Schematica), **Export WorldEdit**
  (`//schem load` + `//paste`) and **Copy blueprint** (JSON).

## Set it up in Claude

Claude Design lives in Claude now. A design system there is a **Design
System artifact** on claude.ai, and `/design-sync` in Claude Code builds this
library and publishes it to one. `/design-login` only signed in to the old
standalone claude.ai/design, so you don't need it.

You need [Claude Code](https://claude.com/claude-code) signed in with a
claude.ai account whose plan allows artifacts and design systems, plus
Node 22 or newer and git.

```sh
git clone https://github.com/AnujCtrl/gtnh-blueprint.git
cd gtnh-blueprint/library
npm ci
npm run build
```

1. Start Claude Code in `library/` (`claude`) and run **`/design-sync`**.
   Start it in `library/`, not the repo root: the `.design-sync/` folder
   there makes `library/` the sync root. Use a terminal session on your own
   machine; a cloud or Remote Control session can't publish.
2. The first run is a full import. It checks every preview card in a
   headless browser (it asks to install Playwright for that), asks you to
   name a new Design System artifact (e.g. "GTNH Blueprint"), then says how
   much it will send and asks you to approve publishing. The first run can
   take a while.
3. The artifact starts private to you. Its page on claude.ai is read-only:
   change the design system here and run `/design-sync` again. The sync
   records the artifact in `library/.design-sync/artifact.json`; commit it so
   later syncs update the same artifact. If you fork a copy that already has
   one, delete it first: it names someone else's artifact.
4. In Claude, start a design with that design system and prompt it, e.g.:
   > A two-storey marble villa, 13x9, ArchitectureCraft brick gable roof
   > with a ridge, dark-oak window frames with glass, black glass windows on
   > the ground floor outlined in white Lapis Caelestis strips.

If `/design-sync` says no "Design System" type is available, design systems
are off for your plan or organization (on Enterprise an owner turns them on
under Organization settings > Artifacts). If it says its publishing tools are
missing, check `/mcp`.

## Getting it into the game

- **Schematica:** Export .schematic, put the file in `.minecraft/schematics/`,
  then load it with Schematica (GTNH ships it). Stock Schematica shows the
  whole build as a hologram, but its printer places normal blocks only.
  [philipxjm/Schematica](https://github.com/philipxjm/Schematica/tree/microblock-printer)
  (branch `microblock-printer`) also prints Forge Multipart microblocks and
  ArchitectureCraft shapes. For shapes it picks the right shape item, clicks
  so the shape lands turned the right way, and fixes the rest with the hammer
  and chisel. It also adds window glass, and lists both in the material list.
  It's client-side only: download the jar from its
  [releases](https://github.com/philipxjm/Schematica/releases) and replace
  Schematica in your mods folder. Microblock printing is tested
  in game; ArchitectureCraft printing is new and not yet tested in game.
- **WorldEdit:** Export WorldEdit, put the file in the server's
  `config/worldedit/schematics/`, then run `//schem load <name>_worldedit`
  and `//paste`. The build's low north-west corner goes at your feet.
- **Matter Manipulator:**
  [philipxjm/MatterManipulator](https://github.com/philipxjm/MatterManipulator/tree/schematic-import)
  (branch `schematic-import`) imports a `.schematic` as the copy source, then
  pastes it like a copied region. That includes microblocks and
  ArchitectureCraft shapes with their offset, connections and window glass.
  It runs on the server and works with stock clients: they use
  `/mmschematic`, and players with the fork also get a file picker. The jar
  is on its [releases](https://github.com/philipxjm/MatterManipulator/releases). Its ArchitectureCraft additions are not
  yet tested in game.

## Repo layout

| Path | What |
|---|---|
| `library/` | The React component library (`src/`), its build, and `.design-sync/` (config, component docs and preview cards for Claude Design) |
| `library/src/generated/` | Block catalog, texture atlas and ArchitectureCraft models generated from the pack |
| `dumper/` | BlueprintDump, a client mod: `/blueprintdump` writes every block, its metadata and textures to `blueprint-dump.zip` |
| `tools/` | Node scripts: Schematica → WorldEdit converter, splitting large schematics into slices, filling ground around a basement |
| `test/` | Round-trip tests for the schematic writer, microblocks and ArchitectureCraft (`npm test` at the root) |
| `examples/` | A small test hut written straight to a schematic |

### Another pack version

The catalog is GTNH 2.9.0-beta-3. For another version:

1. Build `dumper/` (`./gradlew build`) and drop the jar into that instance.
2. Run `/blueprintdump` in a world and unzip `blueprint-dump.zip`.
3. Run `node scripts/build-catalog.mjs <dump dir>` in `library/`.
4. For ArchitectureCraft, run `node scripts/build-architecture.mjs`, then
   `npm run build` and `/design-sync` again.

## Textures

The texture atlas and block data in `library/src/generated/` come from the
mods in GT New Horizons and belong to their authors under each mod's own
licence. They're included so the design system renders blocks as they look
in game. This project isn't affiliated with the GTNH team or any mod author.

# Seed Packs and Imports

Every import on this page goes to narrative_engine, the story service behind Whimsy. Each file is
treated as untrusted data: it is checked as a whole before anything is written, and nothing in it
is ever run.

| What | Where | Becomes |
|---|---|---|
| Seed pack (`.zip`) | Campaigns → **Import a seed pack…** | a world, its cast, personas and scenarios |
| SillyTavern World Info, a card's lorebook, or an exported world (`.json`) | Campaigns → Worlds → **Import** | a new world |
| Campaign file, `whimsy_cast` (`.json`) | Campaigns → **Import a campaign file…** | a new campaign |
| Adventure pack (`.zip`) | **Import an adventure pack…** | see [[Adventure Packs]] |
| Character card (PNG or JSON) | Create → **Import card** | see [[Cast and Cards]] |

## Seed packs: a whole world at once
A seed pack is a folder that holds a world with its characters, personas, lore and scenarios:

```
<pack>/
  world.json          the world: name, description, rules, narrator guidance, cast, lore   (required)
  narrator.md         more narrator guidance, added to the world's                        (optional)
  personas/*.json     player characters
  characters/*.json   NPCs, in the RPG brief's shape or as V2/V3 cards
  lore/*.json         one entry, a list, or {"entries": [...]}
  scenarios/*.json    where campaigns start: date, place, cast, people, starting state, opening, scene buttons
  assets/portraits/<id>.png   portraits, by id
```

Zip the folder (`world.json` at the top of the zip, or inside one folder) and choose **Import a
seed pack…** on Campaigns. Whimsy then lists what was added, what was already there and kept, and
any notes, such as a reference that points nowhere.

- **Importing again leaves what you've edited alone.** Items the pack made before are found again
  and kept as they are; only new ones are added.
- **Ids inside the pack become your project's own ids.** That covers cast lists, who knows a fact,
  and the scenario's starting state.
- **A bad file is skipped and reported.** A `world.json` that doesn't load stops the import.

### Characters in a pack
An NPC can carry its RPG fields: speech style, goals, secrets, groups, other names, a role, and
**relationships** to other characters:

```json
"relationships": [
  {"character_id": "brian_halden", "type": "father", "initial_attitude": "Proud, worried"},
  {"character_id": "wren", "type": "stranger", "initial_attitude": "Wary", "has_met": false}
]
```

A relationship written on a card means the two **already know each other** when a campaign
starts, unless it says `"has_met": false` or its type is `stranger`. A scenario's own
`relationships` notes toward the player have the last word.

### Try the example
The repo's `examples/worlds/lantern_harbor/` is a small original world: a harbour town, three NPCs,
a persona and an opening scenario. Its lore shows each visibility. Zip the folder and import it.

## SillyTavern World Info
- **In:** Campaigns → Worlds → **Import** takes a SillyTavern World Info JSON file. It also takes a
  character card's lorebook (or a whole card, using its lorebook), or a world exported from Whimsy
  or narrative_engine. The cast and the "who knows it" lists are matched to your characters by name.
- **Out:** a world's **Export** writes a World Info file. Whimsy's own fields (visibility, tags, who
  knows it, and the world's rules, narrator guidance and cast) ride inside the file's `extensions`,
  so it still loads in SillyTavern and comes back intact. Keys SillyTavern has and Whimsy doesn't
  use are kept too.

See [[Worlds and Lore]].

## Campaign files: `whimsy_cast`
A campaign's **Saves** tab has **Export the campaign**: a versioned JSON file
(`"spec": "whimsy_cast"`, version 1) with:
- the cast: circles, presence, profiles, memories
- their relationships with each other
- the facts and who knows them
- the story
- the summary

By default it is the **player's view**, so hidden facts are left out. Tick **Include hidden notes
and the narrator's records** for everything.

**Import a campaign file…** on Campaigns makes a new campaign from such a file, with the story and
memories it holds. Because the file doesn't carry whole cards or the whole world, the import also
makes:
- a persona from the file's persona name
- a card for each cast member the file says had one, unless you have a card with the same name
- a world holding the file's facts as lore

It opens the new campaign, with any warnings shown as notes.

## Your library file
**Settings → Your library** moves your characters, personas, worlds, scenarios, settings and where
each relationship starts to another Whimsy, or another account, as one `.zip`. It is a clean
start: campaigns, chats and memories stay where they are.
- **Export my library** downloads it.
- **Import a library…** adds it. Nothing you already have is changed; Whimsy names what it kept.
- Passwords and other people's libraries are never in the file.

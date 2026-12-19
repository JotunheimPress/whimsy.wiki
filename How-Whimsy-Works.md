# How Whimsy Works

A short map of Whimsy V2, for people running or changing it. Setting it up is on
[[Administration]]. What memory looks like from the player's chair is on
[[Relationships and Memory]].

## The parts

```
browser ── the page (pytincture: Python in the browser)
   │
   ▼
Whimsy server ── BFF classes + /pmedia routes (sign-in, files, pictures)
   │
   ├── jp-auth ──────────── accounts, sign-in, projects
   ├── narrative_engine ─── the library, campaigns, chats, memory, imports and exports
   │      ├── PostgreSQL
   │      ├── KoboldCPP (the text model)
   │      └── npc_maker (characters and portraits, for a moved project)
   ├── npc_maker ────────── interviews and portrait jobs, account admin and invites
   └── KoboldCPP ────────── Whimsy's own model calls
```

### The page
The page is a [pytincture](https://github.com/pytincture/pytincture) app: Python that runs in the
browser, with the wapyt widget set. Its screens are in `appcode/ui/`. It is served at `/whimsy/`;
`/` redirects there.

### The BFF layer
The page talks to the server through **BFF classes** (backend for frontend, `appcode/bff/`): one
call per thing a screen does, such as opening a campaign or sending a turn. Each BFF method:
- finds the signed-in player's session and project
- calls the service that owns the data, with the player's sign-in
- hands the page the shapes its screens read. narrative_engine's names are mapped to the page's:
  a template is a **card** (a cast member), a player character is a **persona**, and a scenario is
  a **preset**.

Turns and chat replies stream through the BFF as they are written. Files (pictures, imports,
exports, the library file) go through plain `/pmedia/…` routes instead. `/api/health` is the one
public route.

The page never holds a jp-auth token. The browser has a session id only; the tokens stay on the
server.

### The services, and what each owns

| Service | Owns |
|---|---|
| **jp-auth** | accounts, sign-in, and projects: each player gets one, named "Whimsy: <name>" |
| **narrative_engine** | everything a player makes and plays, per project: characters (templates), personas (player characters), worlds, scenarios, campaigns, chats and their pairings, adventure packs, and the imports and exports |
| **npc_maker** | characters and their portraits on a project moved there; character interviews and portrait drawing; account admin and invites |
| **KoboldCPP** | the text model behind every turn |
| **Fortuna** (optional) | quick choice reads in chats, for narrative_engine (its setting, not Whimsy's) |

Whimsy itself keeps no game data. It keeps sessions and the project it found for each account.
A player's Settings values are their project's chat settings, in narrative_engine.

## Where data lives
- **narrative_engine's PostgreSQL database**: campaigns, the catalog (characters, personas,
  worlds, scenarios) and chats, per project.
- **npc_maker**: the characters and portraits of moved projects. narrative_engine keeps a copy it
  reads from and refreshes.
- **jp-auth**: accounts and projects.
- **Whimsy's `data/`**: `data/auth/` (sessions and the remembered projects), and per player
  uploads in progress.

For backups, see [[Administration]].

## What narrative_engine does
The game runs in narrative_engine. Whimsy sends what the player did and shows the answer.

### Campaigns
- **A turn** is one narrator call, with a prompt in layers (rules, world, player, scene, lore,
  memory, turns), each with a share of the context window. What changes every turn goes last, so
  KoboldCPP can reuse the rest.
- With a **core AI**, their turn is written from their own prompt: their card, what they know, and
  only the turns they saw.
- **The guard** removes sentences that decide for the player's character.
- **After the turn**, one more call proposes what changed. Code checks each proposal against the
  cast, the facts and the turn's own words, keeps what holds, and logs the rest with a reason.
- **Knowledge**: who knows a fact comes from records of who learned it, never from the label alone.
  Lore comes in by trigger word, and a note with no trigger words is found by meaning.
- **Saves**: every commit is a revision. Rollback and branching work from them, and undone turns
  stay in the log.

See [[RPG Campaigns]].

### Chats
A chat scene is one persona with one character. narrative_engine keeps the chat, and a
**pairing** for each character and persona: the relationship, and the long-term memory across
their chats. A scenario chat has its own relationship. See [[Chat scenes|Chatting]].

### Memory
- **Campaigns:** once about two dozen turns build up past the summary, older turns fold into the
  story so far, and cast members get notes on only the turns they were there for. Finished scenes
  get short records. Each prompt can recall earlier moments that its voice could know of.
- **Chats:** a rolling summary of each chat, and long-term memory for each pairing, with recall of
  earlier moments.
- **Memory work runs in the background** and never holds up a turn: a new turn makes it step aside,
  since KoboldCPP writes one thing at a time.
- **The prompt fits the window.** narrative_engine measures each prompt and leaves out the oldest
  turns first, rather than letting the model cut it from the front. A campaign's Debug tab shows
  what each layer used and what was dropped.

narrative_engine uses Muninn, a shared memory package, for fitting prompts to the window, the
summary folds and recall by meaning.

### Imports and exports
Seed packs, World Info, campaign files, adventure packs and the library file are all read and
written by narrative_engine. Whimsy reads character card PNGs and persona files itself, and saves
the result through narrative_engine. See [[Seed Packs and Imports]] and [[Adventure Packs]].

## More detail
- Whimsy: [CLAUDE.md](https://github.com/JotunheimPress/whimsy/blob/master/CLAUDE.md) and
  [WHIMSY_SERVICES_PLAN.md](https://github.com/JotunheimPress/whimsy/blob/master/WHIMSY_SERVICES_PLAN.md)
- narrative_engine: its README and CLAUDE.md

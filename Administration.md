# Administration

For whoever installs and runs Whimsy V2. How the parts fit together is on
[[How Whimsy Works]].

## The services it needs
Whimsy V2 is a frontend. It keeps no game data of its own, and needs these services running:

| Service | What for | Whimsy's setting | Default |
|---|---|---|---|
| **jp-auth** | accounts, sign-in and each player's project | `JP_AUTH_URL` | `http://jp-auth:8080` |
| **narrative_engine** | characters, personas, worlds, scenarios, campaigns, chats, memory, imports and exports | `NARRATIVE_ENGINE_URL` | `http://narrative_engine:7860` |
| **KoboldCPP** | the text model. narrative_engine writes every turn with it; Whimsy also calls it itself, for its own Create with AI interviews and for converting a character file | `KOBOLD_URL` | `http://koboldcpp:5001` |
| **npc_maker** | account admin and invites; characters and portraits for a project moved there | `NPC_MAKER_URL` | `http://npc_maker:7865` |

The defaults are container names on the shared `ai-net` network.

- **narrative_engine** keeps its data in PostgreSQL and has its own model setting (`KOBOLD_URL`
  there). See its README.
- **npc_maker** draws portraits with ComfyUI, and has its own database. See its README.
- **Fortuna** (optional) is narrative_engine's: with its own `FORTUNA_URL` set, it reads a chat reply's
  emotion, the intimacy and the guard; without it, KoboldCPP does them. Whimsy doesn't call it.

**narrative_engine checks no sign-in of its own yet.** Whimsy checks each player's session and only
calls that player's project, but anyone who can reach narrative_engine's port directly can read
any project. Keep it on the internal network.

## Settings
Set as environment variables on the Whimsy container.

| Setting | Default | What |
|---|---|---|
| `WHIMSY_PORT` | `7861` | the listen port, and the port in the address bar: publish it on the same number |
| `WHIMSY_BIND` | `0.0.0.0` | the listen address |
| `WHIMSY_DATA_DIR` | `./data` | another data folder, for development and tests |
| `WHIMSY_NPC_MAKER` | `off` | `on` moves projects to npc_maker (below) |
| `JP_AUTH_URL` | `http://jp-auth:8080` | jp-auth |
| `NARRATIVE_ENGINE_URL` | `http://narrative_engine:7860` | narrative_engine |
| `NPC_MAKER_URL` | `http://npc_maker:7865` | npc_maker |
| `KOBOLD_URL` | `http://koboldcpp:5001` | KoboldCPP, for Whimsy's own model calls |
| `TZ` | `run-podman.sh`: the host's zone; compose: `UTC` | the time zone for timestamps |

## Running it

### On the workstation: `run-podman.sh`
```sh
./run-podman.sh                 # build the image the first time, then start
./run-podman.sh --rebuild       # rebuild after ANY code change (the code is baked into the image)
./run-podman.sh --port 8870     # publish on another port
./run-podman.sh --build-only    # build the image, start nothing
```

It builds `localhost/whimsy:latest` and runs the container `whimsy`:
- on `ai-net` when that network exists (services by name), otherwise on host networking
- on port 7861, published on all interfaces, so other devices on your home network can use it over
  plain HTTP
- with the repo's `data/` folder mounted as `/app/data`
- with `JP_AUTH_URL`, `NARRATIVE_ENGINE_URL`, `NPC_MAKER_URL` and `WHIMSY_NPC_MAKER` taken from your
  environment when set, for example `WHIMSY_NPC_MAKER=on ./run-podman.sh`

The build uses the sibling checkouts `../muninn` and `../bifrost` when they are there, and the pinned
versions in the `Containerfile` otherwise.

Open `http://127.0.0.1:7861/`; `localhost` redirects there. Logs: `podman logs -f whimsy`.

Whimsy is a local product for the people who share a home network. Security against that network
is not a goal: don't publish it to the internet.

### Other installs: compose
[INSTALL.md](https://github.com/JotunheimPress/whimsy/blob/master/INSTALL.md) covers Docker and
Podman compose on Windows, macOS and Linux, and KoboldCPP natively, in a container or through
ai-stack. Compose publishes on `127.0.0.1` only, keeps the data in the `whimsy-data` volume, and runs
its own health check.

The compose files pass `JP_AUTH_URL`, `NARRATIVE_ENGINE_URL`, `NPC_MAKER_URL` and `WHIMSY_NPC_MAKER`.
Their defaults are the services' names on `ai-net`, which `compose.ai-stack.yaml` joins; elsewhere set
the addresses in `.env`. The build takes the sibling checkouts `../muninn` and `../bifrost`.

### Health checks
- **Whimsy:** `GET /api/health` answers `{"ok": true}` and needs no sign-in. Compose's health check
  uses it. `run-podman.sh` builds in Docker format, so the image's own health check is kept.
- **The status pill** at the top right of the page names the first service that is down: "Sign-in
  offline", "Story engine offline", "Story store offline", "Model offline" or "KoboldCPP offline".
  When all are up, it shows the model. Hover over it to see each one.
- **narrative_engine** and **npc_maker** each answer `GET /api/v1/health`.

When narrative_engine is down, screens say "The story engine isn't answering. Try again in a
moment." instead of failing, and a turn that didn't finish stores nothing.

## Accounts and invites
Accounts are jp-auth's. Whimsy has no Users screen and keeps no accounts of its own for sign-in.

- **The first admin** is made in jp-auth's own container, as npc_maker's README describes:
  `podman exec -it jp-auth python -m bifrost.auth.server create-admin NAME`.
- **Invites and account admin are in npc_maker**: Settings → **Accounts**. There an admin presses
  **Invite someone**, resets passwords, and ticks **can create projects**.
- **Signing up:** on Whimsy's sign-in page, **Have an invite code?** opens a form: Invite code, Your
  name, Password (10 characters or more), Password again, then **Make my account**. The code, name
  and password go straight to jp-auth. Then the person signs in.
- **Changing a password:** Settings → Account → **Change password**. It changes it in jp-auth, so in
  every app that signs in through it, and signs out the account's other devices.

### A project for each player
Each player's library and play live in a narrative_engine project of their own. At sign-in Whimsy
uses, in order:
1. the project it remembers for that account
2. the oldest project they own named "Whimsy: <their name>"
3. a new project with that name, with intimacy turned on in its chat settings

Making a project needs **can create projects**. Without it the player is signed in with no project,
and the page says: "Your account has no Whimsy project yet. Ask an admin to let it create projects
(npc_maker → Settings → Accounts)." Whimsy tries again every 30 seconds, so ticking the box is
enough.

### Sessions
The browser holds only a session id. The jp-auth tokens stay on the server, in
`data/auth/sessions/`, and never reach the page or a log. A session file that nothing has used for
24 hours is ended, at Whimsy and at jp-auth.

## The `WHIMSY_NPC_MAKER` switch
Off by default. Off, nothing changes: characters stay narrative_engine's own, and portraits are
uploads.

Turned **on**, after each player's next sign-in Whimsy moves their project's characters to npc_maker
in the background, through narrative_engine:
- **Every id is kept**, so campaigns, chats and adventure packs work as before.
- Until the move finishes the project works as it did. A move that fails changes nothing and is tried
  again at the next sign-in. A finished move is recorded, and later sign-ins don't ask again.
- **On a moved project**, the Studio has npc_maker's Looks and its portrait panel, the **Portrait
  style** screen appears in the rail, and Create with AI makes characters with npc_maker's interview
  ([[Portraits and Portrait Style]]).
- Characters are still read and saved through narrative_engine. Changing one now needs the player's
  sign-in, which Whimsy sends with every call. Deleting a character archives it in npc_maker.
- Personas keep uploaded portraits.
- **A moved project stays on npc_maker.** Turning the switch off again doesn't move it back.

To turn it on with `run-podman.sh`: `WHIMSY_NPC_MAKER=on ./run-podman.sh`.

## Where data lives
- **narrative_engine** holds what players make and play: characters, personas, worlds, scenarios,
  campaigns, chats, relationships and memories, in its PostgreSQL database.
- **npc_maker** holds the characters and portraits of moved projects.
- **jp-auth** holds accounts and projects.
- **Whimsy's own `data/`** (the repo's `data/` folder with `run-podman.sh`, the `whimsy-data` volume
  with compose) holds:
  - `data/auth/`: the signed-in sessions (with their refresh tokens), the cookie key, and the project
    remembered for each account. Treat it as secret.
  - uploads in progress
  - files from the original app's code, which V2 doesn't show

## Backups
- **Back up each service's own store:** narrative_engine's PostgreSQL database first, since it holds
  everyone's play. Then npc_maker's and jp-auth's, by their own instructions.
- **Back up Whimsy's `data/`** too. Without it, players sign in again and their projects are found
  again by name. Their Settings values are in their narrative_engine project.
- **The library file is not a full backup.** **Settings → Your library → Export my library** saves a
  player's characters, personas, worlds, scenarios, settings and where each relationship starts, as
  one `.zip`. Campaigns, chats and memories are not in it. **Import a library…** adds such a file to
  an account and never replaces what is there. See [[Seed Packs and Imports]].

## Updating
The code is baked into the image, so rebuild after an update:

```sh
git pull
./run-podman.sh --rebuild
```

## manage.py
`manage.py` still has commands from the original app (accounts, library, seed pack and adventure
pack commands). They work on Whimsy's own local files, not on the projects players use in V2, so
this wiki doesn't cover them.

More detail: [INSTALL.md](https://github.com/JotunheimPress/whimsy/blob/master/INSTALL.md) and
[CLAUDE.md](https://github.com/JotunheimPress/whimsy/blob/master/CLAUDE.md) (internals).

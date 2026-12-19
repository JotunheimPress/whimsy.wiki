# RPG Campaigns

A campaign is a persistent story with many characters, and the main way to play Whimsy. A
**game-master narrator** describes the world and voices the people in it. You play your
[[persona|Personas]] and nothing else. For a scene, one side character can be the **core AI**: the
AI plays them from their own point of view, and they answer you as a character in a chat would.

A campaign is made from:
- a **world**, with its rules, how to narrate it, its lore and its cast ([[Worlds and Lore]])
- a **scenario** in that world, which says where and when it starts and who is there
  ([[Scenarios]]). It is optional.
- **your persona**

Each campaign keeps its own state. Two campaigns with the same persona share nothing. Campaigns
are stored and played by narrative_engine, the story service behind Whimsy
([[How Whimsy Works]]).

## Starting one
On **Campaigns**, press **New campaign**. You need a world first: with none, Whimsy sends you to
**Worlds**.

The **New campaign** dialog asks for:
- **World**
- **Scenario**: the world's scenarios, or **No scenario: start in the world**
- **You play**: one of your personas. A scenario that names a persona picks it for you.
  **New persona…** makes one here, with a name, pronouns and a line or two about who they are.
- **Name**: leave it empty for "World: Scenario"

Press **Start**. If the scenario has an opening scene, it is the first thing in the story.

Campaigns can also start from an import: an adventure pack ([[Adventure Packs]]) or a campaign
file ([[Seed Packs and Imports]]).

The list on Campaigns shows each campaign's world, place and date, and its number of turns. A
branch has a **branch** tag. To delete a campaign, press **×** on its row, then **Sure?**.

## Playing
Write what your character does or says, and press **Send** (or Enter; Shift+Enter is a new line).
The narrator answers, or the core AI if the scene has one. **Stop** cancels a turn, and a stopped
turn is not saved.

- **Each person speaks in their own bubble**, with their name. The narrator tags each line of
  speech with its speaker, and Whimsy splits the turn by those tags.
- **A new face is made on the spot.** Someone the narrator names who isn't in the cast joins it as
  a person "met in passing".
- **Guard my character** (on unless you turn it off) checks each turn and removes sentences that
  speak, act or decide for your character. Whimsy tells you when it removed something.
- **The scene stays where you are.** The place changes when your action moves it, or with Time skip
  or Change of scene. A full room is harder for strangers to join.

If the story and the scene disagree, a bar above the box says so:
- the narration moved somewhere you didn't go: **Accept**, **Another take** or **Dismiss**
- your turn should have moved the scene but didn't: **Fix the scene** (opens the Scene tab with the
  place and time filled in) or **Dismiss**

### The helper bar
Above the box:
- **Narrate**: the narrator moves the world on, without an action from you.
- **"<name> responds"**: the core AI takes a turn without you. Shown only while there is one.
- **Write for me**: your next move written into the box, in your persona's writing style, to edit
  before sending.
- **Reply length**: Default length, Short, ~120 words, ~220 words or ~400 words.
- **Suggestions**: after each turn, a few ideas for your next move. Click one to put it in the box.
  It costs one more model call a turn.
- **Guard my character**, as above.
- **Scene buttons**: Time skip, Describe the scene, Someone arrives, Raise the stakes, Change of
  scene, and any the scenario adds. A scenario's button can go to the narrator, the core AI or
  Write for me, and can put its text in the box for you to finish first.
- **Another take**, under the last turn, plays it again and replaces it. With text in the box it
  becomes **Rewrite with your note**.

Reply length and Guard my character are kept with the campaign. Suggestions is kept in this
browser only, so it doesn't follow you to another browser.

Text in the box goes with Narrate, "responds", Write for me or a scene button as a note for that
turn, not as your action. A line of its own at the end of a message, `(( like this ))`, does the
same for Send.

### The core AI
In the **Cast** tab, a side character's ⋯ menu has **Make core AI for this scene**. They need a
library card and must be in the scene.
- The AI plays them from **their own prompt**: their card, what they know, and only the turns they
  were there for.
- **Send goes to them.** The narrator still runs the world and everyone else through **Narrate**,
  and doesn't write the core AI's lines.
- **One at a time, for one scene.** A new scene, sending them away or archiving them puts them back
  among the side characters. **Back to side character** in the menu does it by hand.

### What happens after each turn
Once the turn is saved, a second model call proposes what changed: the time, the place, who came
and went, who found out what, how someone now feels. **Each proposal is checked before it is
kept.** It is refused, for example, when:
- someone learns a secret that nobody in the scene knew to tell
- it moves or decides for your character
- it says you went somewhere you didn't

You can type while this runs; the next turn waits for it. What changed shows as short notes.
Refused proposals are kept in the record, and the **Debug** tab lists them.

## The cast circles
The **Cast** tab sorts everyone by how much the story keeps about them. That is separate from
whether they're in the scene.

| Circle | Who |
|---|---|
| **Core** | you, and the scene's core AI |
| **Side characters** | the world's cast and the scenario's storyline, with library cards |
| **Associates** | the People listed on the cast's cards and the scenario, and anyone you've promoted |
| **Met in passing** | people the narrator brought in |

Each person shows whether they're **here**, **nearby** or **away**, and how they stand with you.
Someone with no library card has a no-card mark. Minor characters who stay quiet for a few turns
drift to nearby, then away; speaking brings them back.

Above the list: a search box (name, other names, profile, notes, how they stand with you), a
presence choice (Anywhere, In the scene, Nearby, Away) and circle pills (All, Core, Side,
Associates, In passing, Archived).

A person's ⋯ menu:
- **Bring into the scene**, **Nearby**, **Send away**
- **Promote to associate**, **Promote to side character…** (it needs a card: link one, or
  **Make a new card** from what the campaign knows), **Demote to associate**
- **Pin: keep after this scene**, for someone met in passing
- **Make core AI for this scene**, **Back to side character**
- **Link a library card…**
- **Rename…**
- **Merge into…**, when one person ended up in the cast twice. The other entry keeps its name and
  card, and this name becomes another name for them.
- **Campaign notes…**: notes for this campaign only. The narrator sees them.
- **How they stand with you…**: Whimsy keeps this from their memories. Write it yourself and it's
  yours; Whimsy then only suggests, with an **update?** tag.
- **Archive**, and **Restore** for an archived person

**Promotion suggestions** sit at the top of the tab, with **Promote** and **Not now**. Only you
promote. A suggestion you dismiss isn't made again.

## Who knows what
Every fact in the world's lore says who may know it ([[Worlds and Lore]]). A secret passes to
someone only through a turn where someone who knows it is there to tell them.

You see only what your character knows. Hidden facts stay out of your view, even while the narrator
uses them. The **Scene** tab's **What you know** lists the secrets you've found out.

## Scenes
The **Scene** tab sets the **Place** and **Time**, and who is in the scene. **Start a new scene**
moves the story on. People met in passing in the old scene move on, unless you pinned them. The tab
also shows **What you know** and the **Story so far**.

## Saves, going back and branching
The **Saves** tab:
- **Every turn is kept for a while** as a save point (the last 30). **Name this point** and press
  **Keep this point** to keep one for good, for example "Before the vault".
- **Go back** returns to an earlier point. What came after stays in the record, out of the story.
- **Branch** starts a new campaign from a point, to try another path. The original isn't touched.
- **Share**: to share how this story starts, make its scenario an adventure pack, in **Presets**
  ([[Adventure Packs]]).
- **Export the campaign**: the cast, how they stand, what you know and the story, as a
  `whimsy_cast` file. Tick **Include hidden notes and the narrator's records** for everything. See
  [[Seed Packs and Imports]].

## Memory
In the background, once about two dozen turns have built up past the summary, older turns are
folded into the **story so far**, and cast members get notes on **only what they saw**. Someone who
left the room doesn't remember what was said after. A new turn always goes first. See
[[How Whimsy Works]].

## The Debug tab
For seeing what the narrator saw. It includes hidden notes, so it isn't for players. It shows:
- the next prompt, layer by layer, with tokens and what was dropped
- the lore it retrieves
- the last turn's raw reply, the changes accepted and the proposals rejected
- the story summary, with earlier summaries you can **Restore**
- the system prompt

## Good to know
- **A turn takes a while.** In testing, turns took about 10 to 25 seconds; a bigger model takes
  longer.
- **A thin card gets filled in.** If a card leaves something open, the model may invent it. Give
  your cards the details that matter.
- **Example world:** the repo's `examples/worlds/lantern_harbor/` is a small original world to try.
  Zip it and use **Import a seed pack…** ([[Seed Packs and Imports]]).

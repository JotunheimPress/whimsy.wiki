# Cast and Cards

Your **cast** is your library of characters: everyone you can play a campaign with or talk to in a
chat scene. Each cast member is a **Character Card V2/V3**, the format SillyTavern and Chub use. Your
cast lives in your own project.

## The Cast screen
**Cast** is the first tile and the home page. At the top are **Your campaigns**, **Browse your
cast**, **Create one** and **Surprise me** (opens someone at random). Below them, **Pick up where you
left off** lists your latest campaigns and chat scenes.

Then comes the grid of your cast. Filter it three ways:
1. **By world:** **All worlds**, one world, or **No world**.
2. **By scenario:** with a world chosen, its scenarios appear as a second row. **All of …** shows the
   whole world.
3. **By tag:** **All tags** or one of your most used tags.

The search box in the top bar filters by name, tagline and tags.

## A cast member's profile
Click a card to open the profile. It shows the portrait, the tagline, how many chats you've had, and
**About**, **Personality**, **Scenario**, the **Greeting** (step through alternate greetings with the
arrows; **Start chat** opens with the one shown) and **Try saying**.

The buttons:
- **Continue** (your latest chat with them) and **Start chat**;
- **Scenario…**, when you have presets: a scenario chat with a persona and a preset ([[Scenarios]]);
- **Edit** opens the Studio;
- **Export** ([below](#card-import-and-export));
- **Delete**: also deletes every chat with them, and their relationships and memories. It can't be
  undone.

**With *your persona*** shows where your relationship stands. **Where you start…** sets where it
begins ([[Relationships and Memory]]).

### Worlds and scenarios
A cast member can belong to several worlds and several scenarios. The profile's **Worlds and
scenarios** section shows where they belong; **Change…** lists every world with its scenarios to
tick.

- A world's cast starts as side characters in its campaigns.
- A scenario is a storyline in its world, so ticking a scenario ticks its world too, and unticking a
  world unticks its scenarios.
- These are the same lists the world editor and the scenario editor change, so all three agree
  ([[Worlds and Lore]], [[Scenarios]]).

## The Studio
**Create** (or **Edit** on a profile) opens the **Cast studio**. The form is on the left, in sections
you can jump to from the row of pills. On the right, a phone-shaped preview shows how a chat opens:
the name, tagline, first message and starters, as you type.

### Basics
- **Choose portrait** and **Remove**. See [[Portraits and Portrait Style]].
- **Name** and **Nickname**.
- **Tagline**: one line under their name on cards and the profile (the card's creator notes).
- **Tags**, comma separated. They become filters on the Cast screen.
- **Pronouns**: how Whimsy writes *about* them in the relationship text. Blank means she/her.

### Personality
Use `{{char}}` and `{{user}}` in these fields.
- **Description**: who they are, history, manner. A word count shows description and personality
  together; under about 500 words is best. Put extra detail in the lorebook.
- **Personality** and **Scenario** (the current situation or setting).
- **Example dialogue**: a few short exchanges in their voice, in `<START>` blocks as in SillyTavern.
- **Writing reminder**: a short note read just before every reply. It is the strongest control over
  how replies are written. Under about 100 words works best.
- **Reply length**: Default, Short (~60 words), Medium (~120), Long (~220) or Very long (~400).
- **New chats start in**: Chat style or Story style. Story style can still be switched per chat.

### People
Up to twenty of the others in their life: family, friends, rivals, crew. Each has a name, who they
are to `{{char}}`, and one line about them. Their names are always in the prompt, so the narrator
brings them in instead of strangers, and the line about them comes in when they're mentioned. In
their chats, a **Someone *name* knows** scene button brings one of them in.

### Greetings
- **First message**, and **Add an alternate greeting** for more.
- **Conversation starters**: the "Try saying" chips shown until you've said something, up to six.
- **Scene buttons**: up to six of the card's own one-click moments, beside the built-in ones. Each
  has a label and what happens, then who acts on it (**Narrator**, **Character** or **Me**, which is
  Write for me), then **Send now** or **Put in the box**. Put in the box lets you finish it first:
  write `<who>` where a detail goes, and it is selected for you to type over. See
  [[Chat scenes|Chatting]].

### Relationship context
- **Power dynamic**: from "you hold power" through equal footing to "they hold power". Either way it
  slows intimacy and adds caution, never compliance.
- **Social acceptance**: 0 is taboo or stigmatised, 100 fully accepted.

### Lorebook
Entries are added to the prompt when a trigger key appears in the chat. Make each one a short,
self-contained fact that names its subject: "Mira's brother Tomas runs the harbour tavern", not "He
has a brother". Each entry has:
- **Trigger keys**, comma separated. An entry with none is **found by meaning**: it comes in when the
  chat is about its subject, in any words.
- **Always**: always in the prompt.
- **Before** or **After** the character's description.
- a relationship stage it unlocks at (**Any stage**, or a stage and up).
- the text.

### Appearance (Looks)
**Appearance** is how they look, in a line or two. On a project moved to npc_maker this section is
called **Looks** and holds the fields portraits are drawn from. See [[Portraits and Portrait Style]].

### Advanced
- **System prompt**: replaces the built-in roleplay prompt entirely. **Settings → Guide** explains it,
  with examples to copy.
- **Creator** and **Version**.

### Saving
A new cast member has **Create** and **Create & chat**; an existing one has **Save**. **Cancel**
asks before throwing away changes.

If you leave the Studio with unsaved changes, this browser keeps them. The next time you open that
cast member, **Restore** brings them back and **Discard** drops them.

**Duplicate** makes a copy of the saved cast member and opens it. **Delete** is as on the profile.

## Card import and export
### Import
On a new cast member, **Import card** takes:
- a **PNG card** (the card data is inside the image) or a **JSON card**, V2 or V3;
- **any character file**: JSON in another shape, plain text or Markdown. The model converts it into a
  card. This takes about a minute; **Stop** cancels it. Parts with a clear structure (a first message,
  greetings, example dialogue, lists of people and places) are copied as they are; the model writes
  the rest. The result opens in the Studio unsaved: check each section, then save. The original file
  is kept with the card.

### Export
**Export** on a profile downloads a PNG card: **PNG card · V2 (SillyTavern, most tools)** or **PNG
card · V3**. Whimsy's own fields (People, scene buttons, starters and the like) ride
in the card's `extensions`, so other apps keep them and ignore them.

To move your whole library to another Whimsy, use **Settings → Your library** ([[Seed Packs and Imports]]).

## Create with AI
Create with AI is an interview. The AI asks about what matters, one question at a time, with
suggested answers. You can give it your own documents to read. You review everything before it is
imported.

### Where to start one
- **Make one with AI** on a new cast member in the Studio: a character.
- **Make one with AI** on Personas: a player character ([[Personas]]).
- **New world with AI** on Worlds, and **Add a cast member with AI** in a world's editor
  ([[Worlds and Lore]]).
- **New campaign with AI** on Campaigns, and **Start a campaign with AI** in a world's editor
  ([[RPG Campaigns]]).

Each asks for a working title first (optional).

### The interview
The conversation is on the left and **the draft** on the right (a tab on a phone).
- **Start the questions**, or **Add documents** first: text, Markdown, JSON, HTML, Word or PDF. The
  AI reads them, uses what they say, and asks about the rest.
- Answer in the box, or click a suggested answer. **You decide** lets the AI choose.
- **Skip** leaves a question out.
- **Generate now** stops the questions: the AI fills whatever is still open, and you review it.
- Click a row in the draft to edit it by hand. Each row says who decided it: **yours**, **AI**,
  **sources** (from your documents) or **skipped**.

After Generate, the review says **Ready to import.**, with a summary and anything to check **Before
you import**. **Download** saves the result as a `.json` file; **Import** adds it. A character opens in the
Studio; a player character opens on Personas.

A character made from a world's editor joins that world's cast.

Your interviews are listed on the Create with AI page, with how many questions are settled; open one
to carry on.

### On a project moved to npc_maker
A new character interview started from the Studio runs on npc_maker. It works the same way, and the
character it makes is in your cast like any other. A character interview started from a world's
editor, and the player character, world and campaign interviews, stay Whimsy's own.

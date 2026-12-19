# Personas

A persona is **you**: the `{{user}}` of a chat scene, and your player character in a campaign. Keep
as many as you like. One is **in use** at a time.

## The Personas screen
Each persona shows its portrait, name, role and how many chats it has. The one in use is marked
**active**; the others have **Use**. You can also switch from the persona button at the foot of the
rail.

- **New persona** opens the editor.
- **Make one with AI** starts an interview about who they are, one question at a time
  (see Create with AI on [[Cast and Cards]]).
- **Import** takes a persona file (`.json`).

A new chat scene needs a persona in use. If none is, Whimsy says so and opens Personas.

## What a persona holds
- **Portrait:** **Choose portrait** uploads a picture; **Remove** takes it off. Personas don't get
  generated portraits.
- **Who you are:** **Name**, **Role / title**, **Pronouns** (how characters and the narrator refer
  to you; blank means by name only), **Age** (free text: "17, or born 1977" is fine), **From**,
  **Family**.
- **Looks:** **Appearance**, one line, so characters and the narrator describe you the same way
  every time.
- **Character:** **Description**, **Background**, **Personality**, **Abilities**, **Limitations**.
  These tell the story who you are. They never decide for you: what you say and do is always yours.
- **Secrets:** up to ten. Only the narrator knows them. It may hint at them with small, unexplained
  signs, but never reveals them. Characters don't know them.
- **Who writes you:** three switches, all off by default:
  - **They may write my small actions**
  - **They may write my spoken lines**
  - **They may write my thoughts and feelings**

  Off, only you write that part. On, characters may write it for you, briefly, and never a choice.
- **Guard my character in new chats:** new chat scenes with this persona start with **Guard my
  character** on. After each reply, one extra check removes sentences that write you anyway. See
  [[Chat scenes|Chatting]].
- **How I write:** for example "First person, present tense, terse and wry". **Write for me** drafts
  your replies this way. Blank: it copies your earlier messages.
- **Make this the active persona.**

## Export and delete
**Export** saves the persona as a `.json` file. If it has secrets, you choose **Include secrets**
or **Leave them out**.

**Delete** also deletes the persona's chats, and every character's relationship with them and
memories of them. It can't be undone.

## Files Whimsy can import
- a persona exported from Whimsy;
- a persona seed from a world's seed pack ([[Seed Packs and Imports]]);
- a SillyTavern persona backup (each persona in it comes in);
- any JSON object with a `name`.

An import is always a new persona. Anything in the file Whimsy doesn't use is kept with the persona
and goes back out on export.

## One persona, many stories
The same persona can play any number of chats and campaigns. Relationships and memories are kept
per character **and** persona: meet the same character as a different persona and it is a
different history. See [[Relationships and Memory]].

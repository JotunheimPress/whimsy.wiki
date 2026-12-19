# Chat scenes

A chat scene is you (a persona) and one character. It is a workflow of its own, apart from
[[campaigns|RPG Campaigns]], for when you just want to talk. The relationship grows as you talk, and the
character remembers you across chats ([[Relationships and Memory]]).

## Starting and finding chats
- On **Cast**, open a cast member and press **Start chat**, or **Continue** to go back to your latest
  chat with them. A chat opens with the greeting shown on the profile.
- **Scenario…** on the profile starts a **scenario chat** from a preset ([[Scenarios]]). A scenario chat
  has a relationship of its own: nothing in it changes your lasting relationship, and it keeps no
  memory across chats.
- The **Chat scenes** tile lists every chat; the rail shows the latest ones. **×** deletes a chat (click
  **Sure?** to confirm).

A new chat needs a persona in use ([[Personas]]).

## The chat
The header shows the character, where your relationship stands, which persona you are, how many
facts they remember, and their **mood**: a word and a bar that moves with each reply's feeling.

Replies stream in as they are written. While one streams, **Send** becomes **Stop**. A stopped turn is
not saved, and what you typed goes back in the box. Until you say something, the card's starters show
as chips above the box; click one to send it.

**Enter** sends; **Shift+Enter** starts a new line.

### Swipes and Another take
The last reply has arrows and a count, like **2/3**. Step back and forth through its alternate takes.
Going past the last one writes a new one (**Another take**).

Each message has a **⋯** menu:
- **Another take** on the last reply or the last narration. With text in the box it becomes **Rewrite
  with your note**: the new take follows what you typed.
- **Edit & resend** on your own message: edit it, then **Save**, or **Save & resend** to drop everything
  after it and continue from there.
- **Edit reply** or **Edit narration**, then **Save**.
- **Copy**.
- **Delete** (not on the opening message).

There is no Another take on a reply when a narration came after it.

The **⋮** menu in the header has **Profile**, **Edit cast member**, **Memory…**, **Relationship context…**
(not in scenario chats) and **Clear chat**. The menu button left of the box has **Another take on
*name*'s last reply** (or the rewrite, with text in the box) and **Clear chat**.

## The roleplay bar
Above the message box:
- **Narrate**: the narrator describes something happening in the scene. It runs the world and can voice
  side characters. Type in the box first to say what.
- ***Name* continues** (***Name* responds** after a narration): the character takes the next turn
  without you saying anything. Type in the box first to say how it should go.
- **Write for me**: writes your reply into the box for you to edit before sending, in your persona's
  **How I write** style. Type a few words first to steer it. Nothing is sent until you send it.

And four switches, kept per chat:
- **Side characters**: on, the narrator may bring in and voice other people: a barkeep, a guard, a
  stranger. Off keeps the scene to the two of you.
- **Story style**: the character writes passages like a novel, carrying the world and the people in it.
  Off: one short reply at a time. A card can make its new chats start in Story style ([[Cast and Cards]]).
- **Suggestions**: after each reply or narration, a few ideas for what you could do next appear under
  **What next?**. Click one to put it in the box. One extra model call per turn.
- **Guard my character**: checks each reply and removes any sentence that speaks, acts or decides for
  your character. When it removes something, Whimsy tells you. One extra model call when your character
  is mentioned. A persona can turn it on for its new chats ([[Personas]]); the persona's **Who writes
  you** switches say what the character may write for you.

### Your note steers every voice
Text in the box before **Narrate**, ***Name* continues** or **Write for me** guides that piece. It is
never saved as a message.

## Scene buttons
A row of one-click moments under the bar. The built-in ones go to the narrator:
- **Time skip**
- **Describe the scene**
- **Someone arrives** (hidden while Side characters is off)
- **Raise the stakes**
- **Change of scene**

A card with People adds **Someone *name* knows**, which brings one of them in. Cards and scenarios add
their own buttons too. Each goes to the narrator, to the character (as the note for their next turn),
or to you (Write for me). Some are sent at once; others are put in the box for you to finish, with the
part to fill in selected, and then you press the matching button. Text already in the box is added to
the button's direction. Making buttons is in [[Cast and Cards]] and [[Scenarios]].

## (( )) notes
End your message with a line of its own in double parentheses:

```
I push the door open.
((make the room empty and cold))
```

The note is taken off the message before it is saved and steers that turn out of character. A message
that is only a note makes the character carry on, as ***Name* continues** does. Whimsy shows the note it
followed after the reply.

## Milestones
When the relationship reaches a new stage or step for the first time, a ✦ toast says so, and the character's
next reply marks the moment. See [[Relationships and Memory]].

## Custom system prompts
**Settings → Guide** explains a card's System prompt and its post-history instructions (the Studio's
**Writing reminder**), with examples to copy.

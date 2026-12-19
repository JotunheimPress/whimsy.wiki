# Portraits and Portrait Style

A cast member's portrait is their only picture: it shows on their card, their profile and beside
their replies in a chat. There are no expression sprites.

You can always upload a portrait. Generated portraits, the Looks fields and the **Portrait style**
screen need a project moved to **npc_maker**, the shared character and portrait maker. An admin turns
that on; the move happens after you sign in ([[Getting Started]]). On a project that hasn't moved you
see only the upload.

## Choosing a portrait
In the Studio, under **Basics**:
- **Choose portrait** picks an image from your computer. It is stored as PNG.
- **Remove** takes the portrait off.

Neither is kept until you save the cast member. A persona's portrait works the same way, in the
persona editor ([[Personas]]). Personas don't get generated portraits.

## Generated portraits (npc_maker)
On a project on npc_maker, the Studio's appearance section is called **Looks**, "what a portrait is
drawn from". The hint under **Choose portrait** says "Generate one under Looks."

### Looks
- **Appearance**: how they look, in a line or two.
- **Age**, **Hair**, **Eyes**, **Build**, **Face**, **Clothing**, **Setting**.

Clothing and setting left empty come from the project's portrait style. The description, lore and
secrets never go into a portrait. Looks are saved with the cast member, like every other field.

A new cast member must be saved before you can generate portraits.

### Show the portrait prompt
**Show the portrait prompt** shows the text a portrait would be drawn from, made from the form as it
stands and the project's default style. If the style has a negative prompt, it is shown under it.

You can edit the prompt. The next drawing then uses your words. The edit is kept with the pictures it
makes, not with the character.

### Generate portraits
1. Choose how many **Pictures**: 1 to 4 (2 to start with).
2. Press **Generate portraits**. Unsaved changes to the cast member are saved first, because portraits
   are drawn from the saved character.

The status line beside the button follows the drawing:
- **Waiting (2 ahead)**: drawings run one after another, and yours is in the queue;
- **Running**, with what npc_maker is doing;
- when it finishes: how many are new, and "Approve one to use it."

**Cancel** stops it: off the queue if it is waiting, interrupted if it is drawing. The status then
says **Stopped.**

If you leave the Studio while a drawing runs, it carries on. Open the same cast member again in the
same browser tab and the Studio follows it again. If npc_maker restarted meanwhile, the drawing is
lost and Whimsy asks you to draw again.

### Candidates
Every picture drawn for a cast member is kept as a **candidate** until you approve it or throw it away.
They are listed under the button whenever you open that cast member, newest first. Hover over a picture
to see the model family and seed it was drawn with.

- **Approve** makes that picture the portrait: "That's the portrait now." Sometimes it takes a moment
  to show everywhere. The approved picture is marked **Approved**.
- The bin button discards a picture.

Pictures drawn by **Try it** on the Portrait style screen are kept here too.

## The Portrait style screen
The **Portrait style** tile appears only on a project on npc_maker. A portrait style sets how the
project's generated portraits look. The **default** style is what makes them match.

On the left is the list of styles: the **presets** first, then the project's own. Each says its model
family, and is marked **preset** or **default**. Click one to see it on the right.

### Presets and your own styles
- A **preset** is shared by every project. You can't change it here: an admin changes it in npc_maker.
  **Copy** it to make your own.
- Your own styles can be edited and deleted.

### The buttons
- **Edit**: change one of your own styles. **Save** keeps it; **Cancel** drops the changes.
- **Copy**: a new style made from this one, named "… (copy)", open to edit. Saving makes the new style.
- **Make default**: new portraits are drawn in this style.
- **Delete**: portraits already made keep their look.
- **Export**: this style as a `.json` file.

At the top of the screen:
- **Make a style with AI** ([below](#make-a-style-with-ai));
- **Import**: adds the styles in an exported `.json` file. Nothing is overwritten. Files over 1 MB are
  refused;
- **Export all**: the project's own styles as one `.json` file. Presets are left out, since every
  install has them.

If you try to leave the screen with an unsaved style, Whimsy asks first: "You have an unsaved portrait
style. Leave it?"

### The editor fields
- **Name** and **Medium**.
- **Look**, **Lighting**, **Detail**, **Palette**: each a comma-separated list.
- Camera: **Lens**, **Aperture**, **Framing**, **Pose**.
- **Setting** and **Clothing**, used when the character has none in their Looks.
- **Border**: the frame drawn around every portrait, for example a gilt-edged playing card or a carved
  portrait frame. Empty: no border.
  - **Name on the border**: npc_maker letters the character's name on a plate at the foot of the frame,
    always spelled right.
  - **Lettering**: Roman capitals, Old book, Blackletter, Script or Plain serif.
- **Model**: **Family** (SDXL, Z-Image or FLUX.2), **Checkpoint**, **Width**, **Height**, **Steps**,
  **Sampler**, **Scheduler**, **CFG / guidance**. Choosing a family fills in that family's usual
  settings, which you can then change.
- **Negative prompt**: SDXL only; the others ignore it.
- **If its model isn't installed**: a preset to draw with instead, or **Fail and say so**.

### Make a style with AI
Describe the look you want, and the AI writes a style.

- **Name** (optional).
- **Describe the look**, for example "Amber characters, in the style of the Trumps in the story".
- **What the story calls it** (optional): the parts of your documents that name it are read. Left
  empty, the capitalised words in your description are used.
- **Documents**: up to 3, Word, PDF, text or Markdown. **Add a document** attaches one.
- **Or paste a passage** (optional). A pasted passage counts as one of the three.

Press **Write the style**. While it works you can **Cancel**. The AI reads only what your documents say
about the look; anything it adds on its own is marked.

The style opens in the editor **unsaved**. Each field is marked **from the story** (hover to see the
passage) or **by the AI**. A list shows the passages it read from your documents. If no passage mentions
what you named, it says so, and the whole style is the AI's. If writing fails, **Write it again** tries
once more. Change anything, try it, then **Save**.

A style job is followed on this screen only. If you leave the screen, its draft is lost.

### Try it
**Try it** draws one picture of a character with the style as it is now, saved or not. It appears when
you are editing, copying or writing a style with AI.

1. Choose a character from the list. (With no characters yet, make one first.)
2. Press **Try it**. **Cancel** stops it.

The sample shows on the screen, and is kept with that character's candidates in the Studio, where you
can approve it or delete it.

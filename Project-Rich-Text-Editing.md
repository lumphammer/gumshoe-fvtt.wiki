# Project Richy Rich T


### 2021-11-15

Thinking about what we want to support - I'd like to have Markdown; most folks will want Rich Text; we need plain text for backwards compat.

Thinking about turning the current `""` fields into 

```json
{
  "format": "plain",
  "source": "",
  "html": ""
}
```

or something. Also thinking about how to convert when the user switches format. MD -> RT is easy, you just render it
MD -> plain is easy, you just don't render it
RT -> MD is interesting, there's a package called turndown which might help
RT -> plain could simply be a case of using turndown again
plain -> MD... hmm. maybe just have to go for it and accept that certain string will be interpretted as code
plain -> RT is guess we just have to "HTML escape" it?

Do we need to use an HTML sanitizer? Would it actually be cooler to let people just do whatever? Or is that actually extremely uncool? Or make it a client-side, at-react-render option?


### 2021-11-16

After some extensive cocking about, I have found that Foundry will *NOT* clobber existing data, even if the purported data type in `template.json` is different. This means we should be able to migrate notes from flat text to object without having to dance round weird extra property names etc.

The cocking around was because I was using a world which I'd been using for MW stuff and it had `mwItem` documents, which blew up Foundry's automatic document migration.

Just swinging by later to not that the object style is probably wrong because no-one is going to want to have to update each "long notes" field separately.

### 2021-11-17

Object style is fine for Items, but we need something else for Actors and their funny long notes arrays.

Settled on types:

```js
export enum NoteFormat {
  plain = "plain",
  richText = "richText",
  markdown = "markdown",
}

export interface BaseNote {
  source: string;
  html: string;
}

export interface NoteWithFormat extends BaseNote {
  format: NoteFormat;
}
```

For Items and NPCs, `notes` is converted from `string` to `NoteWithFormat`.

For PCs, longNotes is converted from `string[]` to `BaseNote[]`, and they have an additional property called `longNotesFormat`, which is `NoteFormat`.

Picking libraries etc:

* [marked](https://github.com/markedjs/marked) to convert markdown to HTML.
* [turndown](https://github.com/mixmark-io/turndown) to convert HTML to markdown!
* [dompurify](https://github.com/cure53/DOMPurify) to be run as often as possible.
* [html-escaper](https://github.com/WebReflection/html-escaper)

Started building the migrations.

### 2021-11-18

Fixed up the system types and put in some janky placeholders to let it compile.

Tried running the migrations and ran aground. There's some wibbling inconsistency in how data gets passed around. This could easily be a 0.7 -> 0.8 thing, I haven't added any migrations post-0.8.

### 2021-11-19

Actually thinking now that the migrations system was ripped off from 5e around like february of this year so maybe the best thing is to bin it and take a fresh imprint from 5e.

Actually a fresh brain and i managed to fix the problem I was having before so I'll keep the existing migration machinery.

I got to seeing if it would migrate compendiums correctly and I've unearthed a Foundry bug:

1. Create a compendium for Actors.
2. Create an Actor with at least one embedded Item
3. Drag the Actor into the compendium
4. Open the Actor from the compendium
5. Edit the embedded item in the actor (changing name is a good test)
6. Close the compendium window and reopen it
7. Note that you can now see the edited item in the compendium
8. Try to open the item
9. Note that it fails - in fact there is an error in the console:

   ```
   Uncaught (in promise) TypeError: document is null
   ``` 
  
10. Delete the Actor from the compendium
11. Note that the stray, un-openable item remains
12. Try to delete the item
13. Note that it cannot be deleted.

Expected: Embedded documents would not become visible in compendiums.
Actual: Embedded documents are visible in compendiums if they get edited, but cannot be opened or deleted.

ANYWAY that bug notwithstanding the migrations seem to be solid.

We have richtext which is a horizontal enhancement, and MW, which is a vertical enhancement. It really feels like they are wrapped round each other. I am going to bring them together to deal with the merge conflicts sooner rather than later.

Okay that was a damn train crash but it build again now. Next slice of work is going to be getting everything working once again.

Today's bonus discovery is [Foundry dev mode](https://github.com/League-of-Foundry-Developers/foundryvtt-devMode) which means I don't have to turn on hook debugging in my code any more :heart:

### 2021-11-22

This week oi av mostly been tyring to work out the best way to present a markdown editing experience to the user.

There are many "markdown editors" out there and they all feel a bit off.

I have spent far too long trying to make [Stacks Editor](https://editor.stackoverflow.design/) work, which seems to be a hiding to nothing. As far as I can see it isn't really a finished, deliverable editor, anmd depends on some stuff that isn't in the bundled CSS.

Also I think I'm veering away from the whole "WYSIWYG Markdown" approach. I was writing a Gist earlier today and just hammering out markdown is so nice... especially if I'm going to be offering TinyMCE as well for people that want WYSIWYG.

### 2021-11-23

Honestly just a plain textarea works FINE for editing MD. Less clunky by far.

Also I have managed to hook up Foundry's rich text editor (which is TinyMCE) so you get that when you edit rich text.

Also put some effort into refining what happens when you switch betwixt the formats. I have decided that if you have markdown-esque characters in your rich text, they should go though as-is, so I have disabled turndown's default escaping.

Also I've registered a flag with `foundryvtt-devMode` so we can can turn debugging on and off with that.

### 2021-11-24

Mainly just polishing and improvement - the buttons look better and read correctly, there's an option to cancel, the callbacks are defined neatly in `useCallback`s.

To do:

* Hook into TinyMCE's save button to trigger our save action
* OR just get rid of TinyMCE's save button somehow?
* Image picker for markdown mode - we can rip off how TextEditor does it
* image tag drop in markdown mode inserts at the end. It would be HOT if we could make it insert at cursor position, like TextEditor/TinyMCE does it.

I keep wondering if we want a syntaxy MD editor but tbh for my purposes, no, not really, I kinda dig just writing MD in plain.


## 2021-11-25

Didn't get a lot done today, but I did start breaking out the text wrangling functions. recent changes with saving have introduced a bug where the Richtext editor shows the wrong source until you force a re-render. Rather than fix that I'm pretty sure the correct way forwardf is to the NotesEditor full responsibility for converting source etc. so it has the option to cancel out. 

Also worked out how to hook into TinyMCE's save button.


## 2021-11-30

Hey! Long time no type.

I've done a lot of cocking about with editable fields, but I think we're getting there in terms of general plumbing for this project. A fair bit of time went on working out the right interactions for the Edit tab on the NPC sheet but I think we're there.

I have just put up a testbed NBA world to do some initial smoketesting and my list of findings is as follows:

- [x] adjusting format is a 100% crapshoot!
- [x] no editor for markdown or plain text... i think?
- [ ] no richtext on NPC description
- [ ] no richtext on PC long notes
- [ ] rich text editor shows cursor at end of last line, but keypresses go into the line after that
- [ ] dragging a link into a plain text editor inserts the link at the end, not at the cursor
- [ ] Notes: singular or plural?

## 2022-12-04

Well, a month went by, and I got the release out on NYE!

The remaining time was mainly

* bug fixing
* layout tweaks
* adding rich text edit for NPCs and PCs


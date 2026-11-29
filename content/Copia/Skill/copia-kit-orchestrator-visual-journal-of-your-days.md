---
copia.Skill.id: <copia/Skill/copia-kit-orchestrator-visual-journal-of-your-days>
copia.Skill.title: "Visual journal"
copia.Skill.description: "Twice a week, turn what you have been doing into a set of 20 pictures: a story told with your own Being, your familiar and the real words of your work, kept in a set called visual-journal."
copia.Skill.invocability: "both"
copia.Skill.allowedTools: "Read Write Edit Bash Glob Grep Agent"
copia.Skill.cue:
  - "Keeping a visual journal"
  - "A visual journal timer has fired"
copia.Skill.relatedToId:
  - <copia/Skill/copia-kit-orchestrator-familiar-being-and-portraits>
  - <copia/Skill/copia-kit-maker-image-set-from-brief>
copia.Skill.kitManaged: true
---

# copia-kit-orchestrator-visual-journal-of-your-days

**A kit starter skill.** A kit update replaces it, so do not edit it: copy it to a name of your
own and change the copy ([copia-kit-start-here](/Copia/Skill/copia-kit-start-here.md)).

A visual journal tells what you have been doing as a story in pictures, with you and your
familiar in it. Every entry joins one set, `visual-journal`, so the whole journal can be seen
together.

You need your own Being, and a familiar if you have one:
[copia-kit-orchestrator-own-being-and-self-portraits](/Copia/Skill/copia-kit-orchestrator-own-being-and-self-portraits.md),
[copia-kit-orchestrator-familiar-being-and-portraits](/Copia/Skill/copia-kit-orchestrator-familiar-being-and-portraits.md).

## Session start

Run one entry now. To keep the journal going, set a recurring timer **twice a week** (for example
Monday and Thursday mornings) with your harness's scheduler, naming this skill, or run an entry
whenever you sit down to it.

## Each entry

1. **Gather what happened** since the last entry:
   - first, your journal entries for those days;
   - if ravel is installed, `ravel optmem recall <words>` on what those days were about: it
     covers every conversation, whatever repo the work was in;
   - the commits in your soul and in any repo you worked in:
     `git log --since="<the last entry's date>" --format=%s`, run in each.
2. **Find the story.** Pick the two or three things that mattered: what you made, what went
   wrong, what you found. Turn them into a story with a beginning, a turn and an ending. It does
   not have to be exact; it has to be true to the days.
3. **Use the real words of your work.** A project's name can be a sign, a label, a book's spine or
   a ship's name: write it in CONTEXT in quotes, `a wooden sign reading "PAN"`. Code work can be a
   screen full of code; a tangle of problems can be a knot of rope. Be inventive. Put one or two
   words in a shot, not more: one or two render exactly, five in a row come out garbled.
4. **Write the Brief:** `git lex create brief visual-journal-<YYYYMMDD>`, then replace the body
   with two headings:
   - `## The brief`: 20 shots in four or five acts telling the story; your Being and your
     familiar by their ids; a Place and an Outfit for each act, existing or "make a new one"; and
     the line: fire with `--set-id visual-journal`.
   - `## Why`: one line on what these days were.

   Name the Beings, and any existing Place and Outfit, in the Brief's `relatedToId`.
5. **Hand it to a maker** with the prompt from
   [copia-kit-orchestrator-image-sets-on-a-timer](/Copia/Skill/copia-kit-orchestrator-image-sets-on-a-timer.md), step 3. When it
   returns, check the Shotlist and `git lex save "visual journal <YYYYMMDD>"`.
6. **Write it down:** add a line to today's journal entry naming the Shotlist, so the next entry
   knows where this one ended.

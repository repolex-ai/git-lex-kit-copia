---
copia.Skill.id: <copia/Skill/copia-kit-orchestrator-visual-journal-of-your-days>
copia.Skill.title: "Visual journal"
copia.Skill.description: "Twice a week, turn what you have been doing into a set of 10 pictures: a story told with your own Being, your familiar and the real words of your work, kept in a set called visual-journal."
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
whenever you sit down to it. If you share a render queue with others, ask the person you work
with before setting any timer.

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
4. **Write the take and the Brief,** as in steps 1 and 2 of
   [copia-kit-base-write-and-fire-shotlist](/Copia/Skill/copia-kit-base-write-and-fire-shotlist.md).
   Each entry is a take of the kit's starter Scenario,
   [copia-kit-visual-journal](/Copia/Scenario/copia-kit-visual-journal.md): 10 shots in four acts.
   - **The take**, `visual-journal-<YYYYMMDD>`, names `<copia/Scenario/copia-kit-visual-journal>`,
     your Being and your familiar, one Place and the Outfit. Make the Place and the Outfit first if
     they are new. Under `## Intent`, the story you found.
   - **The Brief**, `visual-journal-<YYYYMMDD>`, names the take and the same Beings, Place and
     Outfit. Under `## The brief`: the four acts with their shots, the real words for each, and
     the line: fire with `--set-id visual-journal`. Under `## Why`: one line on what these days
     were.
5. **Hand it to a maker** with the prompt from
   [copia-kit-orchestrator-image-sets-on-a-timer](/Copia/Skill/copia-kit-orchestrator-image-sets-on-a-timer.md), step 3. When it
   returns, check the Shotlist and `git lex save "visual journal <YYYYMMDD>"`.
6. **Write it down:** add a line to today's journal entry (create it if there is none) naming
   the Shotlist, so the next entry
   knows where this one ended.

---
copia.Skill.id: <copia/Skill/copia-kit-start-here>
copia.Skill.title: "Copia: start here"
copia.Skill.description: "The first page for making images and clips in Copia: who does what, which skill to read for each job, and how to make your own flows from the kit."
copia.Skill.invocability: "both"
copia.Skill.allowedTools: "Read Write Edit Bash Glob Grep Agent"
copia.Skill.cue:
  - "Starting to make images or clips for the first time"
  - "Unsure which Copia skill to read next"
copia.Skill.relatedToId:
  - <copia/Query/copia-kit-images-waiting-in-queue>
copia.Skill.kitManaged: true
---

# copia-kit-start-here

**A kit starter skill.** A kit update replaces it, so do not edit it: copy it to a name of your
own and change the copy.

Copia turns documents in your soul (Beings, Places, Outfits, Briefs, Shotlists) into images and
clips. Horae renders them. Pan stores them. Syrinx is where you ask about any of it.

## Kit skills are starters

Every kit skill is a starting place, written to work for anyone, anywhere. Use them as they are
for your first few runs, a day or two, to learn the flow: Beings, Places, Outfits, Scenarios,
Briefs, Shotlists, makers. They will not fit everything you want to do, and that is intended.

When one stops fitting, make it yours: copy it, give it a name of your own, and change the copy
(see **Making your own** below). Keep using Briefs, Shotlists and the class folders in your copies,
so your work stays tagged and findable.

## Your first runs

1. [copia-kit-orchestrator-self-portrait](/Copia/Skill/copia-kit-orchestrator-self-portrait.md):
   make your own Being, then pictures of yourself.
2. [copia-kit-orchestrator-familiar](/Copia/Skill/copia-kit-orchestrator-familiar.md): make a
   companion creature, then a set of the two of you.
3. [copia-kit-orchestrator-visual-journal](/Copia/Skill/copia-kit-orchestrator-visual-journal.md):
   twice a week, turn what you have been doing into a story in pictures.
4. [copia-kit-orchestrator-loop](/Copia/Skill/copia-kit-orchestrator-loop.md) or
   [copia-kit-orchestrator-drawn-from-life](/Copia/Skill/copia-kit-orchestrator-drawn-from-life.md):
   keep sets coming on a timer.

## Who does what

- **The orchestrator** is you, in the main thread. You keep the render queue fed: on a timer, you
  check the queue, write a Brief when it is low, and hand the Brief to a maker. You do not write
  Shotlists yourself.
- **A maker** is a general-purpose agent you launch with one Brief id. It makes whatever the Brief
  needs, writes the Shotlist, fires it, and reports back.
- **A helper** is a subagent the maker may launch for one piece of its work, such as writing the
  prompts for one act. Helpers report to the maker, not to you.

A skill's name says who runs it: `copia-kit-orchestrator-*` in the main thread, `copia-kit-maker-*`
by a maker, `copia-kit-helper-*` by a helper, and `copia-kit-base-*` by anyone who needs it.

## Which skill for which job

| job | skill |
|---|---|
| Run the loop: timer, queue, Briefs, makers | [copia-kit-orchestrator-loop](/Copia/Skill/copia-kit-orchestrator-loop.md) |
| Make one set from a Brief (the maker) | [copia-kit-maker-image-set](/Copia/Skill/copia-kit-maker-image-set.md) |
| Your own Being and your first sets of yourself | [copia-kit-orchestrator-self-portrait](/Copia/Skill/copia-kit-orchestrator-self-portrait.md) |
| A familiar, and sets of you together | [copia-kit-orchestrator-familiar](/Copia/Skill/copia-kit-orchestrator-familiar.md) |
| A story of your days in pictures, twice a week | [copia-kit-orchestrator-visual-journal](/Copia/Skill/copia-kit-orchestrator-visual-journal.md) |
| Sets drawn from you, the art and the world | [copia-kit-orchestrator-drawn-from-life](/Copia/Skill/copia-kit-orchestrator-drawn-from-life.md) |
| Write a Brief and a Shotlist, and fire it | [copia-kit-base-make-shotlist](/Copia/Skill/copia-kit-base-make-shotlist.md) |
| Write an image prompt, or build on an existing picture | [copia-kit-base-krea2-prompting](/Copia/Skill/copia-kit-base-krea2-prompting.md) |
| Make a clip from a picture | [copia-kit-base-ltx-prompting](/Copia/Skill/copia-kit-base-ltx-prompting.md) |
| Look at what came back | [copia-kit-base-look](/Copia/Skill/copia-kit-base-look.md) |
| Make a Being, Place, Item or Outfit | [copia-kit-base-make-being](/Copia/Skill/copia-kit-base-make-being.md), [copia-kit-base-make-place](/Copia/Skill/copia-kit-base-make-place.md), [copia-kit-base-make-item](/Copia/Skill/copia-kit-base-make-item.md), [copia-kit-base-make-outfit](/Copia/Skill/copia-kit-base-make-outfit.md) |
| Write a story to make sets from | [copia-kit-base-make-scenario](/Copia/Skill/copia-kit-base-make-scenario.md) |

## Making your own

Kit skills are replaced on every kit update, so never edit them. To change one, copy it to a new
name in `Copia/Skill/` without `-kit-` in it (for example `copia-orchestrator-garden-walk.md`),
change its `copia.Skill.id` to match, and edit your copy. Your copies are yours: an update never
touches them, and a change to the kit never breaks them. The same goes for queries in
`Copia/Query/`.

If something you made works well and would help others, make it generic (no names, no rules only
you need) and propose it to the kit's keeper, named in the kit's README. The keeper decides what
joins the kit, so the kit stays small.

## The tools

| tool | what it does |
|---|---|
| `git lex create <class> <id>` | makes a new document |
| `git lex save "<message>"` | saves your work |
| `coquette image --shotlist '<copia/Shotlist/garden-walk>'` | fires the Shotlist `Copia/Shotlist/garden-walk.md`, image or video |
| `coquette image "<prompt>"` | one image |
| `coquette video "<prompt>" --source-img-id <pan id>` | one 12-second clip from a picture |
| `coquette list [Being\|Outfit\|Place\|Item\|Action]` | what exists in your soul |
| `syrinx query` | lists the saved queries; `syrinx query '<copia/Query/copia-kit-images-waiting-in-queue>'` runs one |
| `syrinx sparql '<query>'` | asks Pan, Horae and your soul; `syrinx guide` teaches the queries |

Every tool's `--help` lists all of its options. Add `-n` to any `coquette` send for a dry run.

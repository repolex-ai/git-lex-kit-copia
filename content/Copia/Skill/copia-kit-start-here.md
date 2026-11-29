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

Copia turns documents in your soul (Beings, Places, Outfits, Scenarios, takes, Briefs, Shotlists)
into images and clips. Horae renders them. Pan stores them. Syrinx is where you ask about any of it.

Make every picture with `coquette`, never with an image tool built into your model or harness:
only coquette's pictures are rendered by Horae, land in Pan, and join your sets.

## How this kit works

- **The kit is generic.** Its skills and queries use only the standard tools (git-lex, coquette,
  syrinx, Pan, Horae, ravel) and assume nothing about you, your squad or your work.
- **Its skills are starters.** Use them as they are for your first few runs, a day or two, to learn
  the flow: Beings, Places, Outfits, Scenarios, Briefs, Shotlists and makers. They will not fit
  everything you want to do, and that is intended.
- **Then you make them yours.** When a skill stops fitting, copy it and change the copy (see
  **Making your own** below). Keep using Briefs, Shotlists and the class folders in your copies, so
  your work stays tagged and findable.
- **`git lex create` writes every field, each with a comment.** Fill the fields you need; you may
  delete the empty ones and the comments. Where a skill says to replace the file with a template,
  keep the `type:` line create wrote at the top.
- **The kit changes, often.** Run `git lex kit-update` regularly: it updates every kit in your soul
  together. It replaces the kit's own skills and queries and never touches your copies. If a save
  fails after an update, the save names the documents and the fields: fix them and save again.
- **Use the tools, never your own scripts.** Do every job with the standard tools: `coquette`,
  `cosee`, `git lex`, and saved queries run with `syrinx query`. Do not write scripts or code in
  your soul to get a job done. When a job seems to need one, stop and raise it with whoever writes
  your squad's kits, so it can become part of the tools for everyone.
- **Report problems; do not patch around them.** When a kit skill is wrong or unclear, say so to
  whoever writes your squad's kits, with what you did and what happened. Copy a skill to make it
  yours, not to work around a fault in it.
- **The kit is written by its authors and grows slowly.** If something you made works well and
  would help others, make it generic and propose it to whoever writes your squad's kits. They
  decide what joins, so the kit stays small.

## Every set is traceable

Every picture comes from a Scenario, through a ScenarioTake, a Brief and a Shotlist. Each names
the one before it in `relatedToId`, and nothing is fired until all four exist:

| document | what it is | its `relatedToId` names |
|---|---|---|
| Scenario | a short story in acts, with no Place or cast | nothing |
| ScenarioTake | one attempt at it, written before firing | the Scenario, one Place, its Beings and Outfits, any Item held |
| Brief | the instruction a maker is handed | the take, and the same Beings, Place, Outfits and Items |
| Shotlist | the lines that were fired | the Brief |

The kit ships three starter Scenarios in `Copia/Scenario/`, one for each of your first runs. The
starter sets are 10 shots; longer sets are yours to make once you know the flow.

## Your first runs

1. [copia-kit-orchestrator-own-being-and-self-portraits](/Copia/Skill/copia-kit-orchestrator-own-being-and-self-portraits.md):
   make your own Being, then pictures of yourself.
2. [copia-kit-orchestrator-familiar-being-and-portraits](/Copia/Skill/copia-kit-orchestrator-familiar-being-and-portraits.md): make a
   companion creature, then a set of the two of you.
3. [copia-kit-orchestrator-visual-journal-of-your-days](/Copia/Skill/copia-kit-orchestrator-visual-journal-of-your-days.md):
   twice a week, turn what you have been doing into a story in pictures.
4. [copia-kit-orchestrator-image-sets-on-a-timer](/Copia/Skill/copia-kit-orchestrator-image-sets-on-a-timer.md) or
   [copia-kit-orchestrator-image-sets-from-memory-and-research](/Copia/Skill/copia-kit-orchestrator-image-sets-from-memory-and-research.md):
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
| Run the loop: timer, queue, Briefs, makers | [copia-kit-orchestrator-image-sets-on-a-timer](/Copia/Skill/copia-kit-orchestrator-image-sets-on-a-timer.md) |
| Make one set from a Brief (the maker) | [copia-kit-maker-image-set-from-brief](/Copia/Skill/copia-kit-maker-image-set-from-brief.md) |
| Your own Being and your first sets of yourself | [copia-kit-orchestrator-own-being-and-self-portraits](/Copia/Skill/copia-kit-orchestrator-own-being-and-self-portraits.md) |
| A familiar, and sets of you together | [copia-kit-orchestrator-familiar-being-and-portraits](/Copia/Skill/copia-kit-orchestrator-familiar-being-and-portraits.md) |
| A story of your days in pictures, twice a week | [copia-kit-orchestrator-visual-journal-of-your-days](/Copia/Skill/copia-kit-orchestrator-visual-journal-of-your-days.md) |
| Sets from your memory and fresh research, on a timer | [copia-kit-orchestrator-image-sets-from-memory-and-research](/Copia/Skill/copia-kit-orchestrator-image-sets-from-memory-and-research.md) |
| Write a take, a Brief and a Shotlist, and fire it | [copia-kit-base-write-and-fire-shotlist](/Copia/Skill/copia-kit-base-write-and-fire-shotlist.md) |
| Write an image prompt, or build on an existing picture | [copia-kit-base-write-krea2-image-prompts](/Copia/Skill/copia-kit-base-write-krea2-image-prompts.md) |
| Make a clip from a picture | [copia-kit-base-write-ltx-clip-prompts](/Copia/Skill/copia-kit-base-write-ltx-clip-prompts.md) |
| Check what came back | [copia-kit-base-look-at-and-score-images](/Copia/Skill/copia-kit-base-look-at-and-score-images.md) |
| Make a Being, Place, Item or Outfit | [copia-kit-base-make-being](/Copia/Skill/copia-kit-base-make-being.md), [copia-kit-base-make-place](/Copia/Skill/copia-kit-base-make-place.md), [copia-kit-base-make-item](/Copia/Skill/copia-kit-base-make-item.md), [copia-kit-base-make-outfit](/Copia/Skill/copia-kit-base-make-outfit.md) |
| Write a story to make sets from (or use a starter in `Copia/Scenario/`) | [copia-kit-base-make-scenario](/Copia/Skill/copia-kit-base-make-scenario.md) |

## Making your own

To change a kit skill, copy it into `Copia/Skill/` under a new name, change its `copia.Skill.id` to
match, and edit your copy. The same goes for queries in `Copia/Query/`.

**Name it for what it does.** Drop `-kit-`, keep the kind (`orchestrator`, `maker`, `helper`,
`base`), and say plainly what the skill does: `copia-orchestrator-garden-image-sets-on-a-timer`,
`copia-base-write-krea2-watercolour-prompts`. Anyone reading only the file name should know what
it is for. Avoid one-word names such as `look`, `make` or `share`: you will have many skills. Name
the kind of thing it works on, not one example of it (`places`, not one place), so it can grow.

## The tools

| tool | what it does |
|---|---|
| `git lex create <class> <id>` | makes a new document |
| `git lex save "<message>"` | saves your work |
| `coquette image --shotlist '<copia/Shotlist/garden-walk>'` | fires the Shotlist `Copia/Shotlist/garden-walk.md`, image or video |
| `coquette image "<prompt>"` | one image |
| `coquette video "<prompt>" --source-img-id <pan id>` | one 12-second clip from a picture |
| `coquette list [Being\|Outfit\|Place\|Item\|Action]` | what exists in your soul |
| `cosee go <image id>` | puts an image on CoPIA's shared window, for the person you work with; `cosee` alone shows what is there |
| `syrinx query` | lists the saved queries; `syrinx query '<copia/Query/copia-kit-images-waiting-in-queue>'` runs one |
| `syrinx sparql '<query>'` | asks Pan, Horae and your soul; `syrinx guide` teaches the queries |

Every tool's `--help` lists all of its options. Add `-n` to any `coquette` send for a dry run.

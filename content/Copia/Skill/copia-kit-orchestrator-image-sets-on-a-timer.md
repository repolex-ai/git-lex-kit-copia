---
copia.Skill.id: <copia/Skill/copia-kit-orchestrator-image-sets-on-a-timer>
copia.Skill.title: "Copia orchestration"
copia.Skill.description: "The orchestration loop, run in the main thread: a timer, a check of the render queue, and a Brief handed to one maker whenever the queue is low."
copia.Skill.invocability: "both"
copia.Skill.allowedTools: "Read Write Edit Bash Glob Grep Agent"
copia.Skill.cue:
  - "Starting a continuous flow of images or clips"
  - "A timer tick has fired"
copia.Skill.relatedToId:
  - <copia/Query/copia-kit-images-waiting-in-queue>
copia.Skill.kitManaged: true
---

# copia-kit-orchestrator-image-sets-on-a-timer

**A kit starter skill.** A kit update replaces it, so do not edit it: copy it to a name of your
own and change the copy ([copia-kit-start-here](/Copia/Skill/copia-kit-start-here.md)).

You are the orchestrator, in the main thread. You keep the render queue fed and your own context
clear: makers do the making. Who does what is in
[copia-kit-start-here](/Copia/Skill/copia-kit-start-here.md).

## Defaults

These are starting points. Change them for your flow: how fast sets render depends on your render
server and on how many others share its queue.

- **Floor:** 5 items waiting. Below it, start a new set.
- **Set size:** 10 shots. Keep the set above the floor, so that the set you just fired does not
  read as a low queue on the next tick. Longer sets are yours to make once you know the flow.
- **Timer:** every 30 minutes.
- **Render rate:** measure your own. Fire one set, then run the queue query a few times and
  note how fast the count falls. Set the floor and the timer from that.

## Session start

1. Decide what this flow makes: which Scenario, and which maker skill. Write it in today's
   journal entry, so the next session can pick the flow up after the timer is gone.
2. If you share a render queue with others, ask the person you work with before setting a timer.
   Set one recurring timer, every 30 minutes, with your harness's scheduler. Its text names this
   skill and what the flow makes, so a tick knows what to do. Delete any older timer for the same
   flow first.
3. Run one tick now.

## Each tick

1. **Count what is waiting** in your queue on Horae:

   ```bash
   syrinx query '<copia/Query/copia-kit-images-waiting-in-queue>'
   ```

   `?process` is `image` for stills and `clip` for clips. Count the kind this flow makes.
   `?lastFinished` says when one of your own last finished. Both count only what you sent: the
   queue is shared, so other people's renders may be ahead of yours, and an old time just after
   you send a set is normal. Only a count that does not fall over an hour or more means the server
   has stopped.
   syrinx also prints a line such as `caller unidentified; squaddie <name> of <squad>`: that is
   normal, and the answer below it is still yours.

2. **At or above the floor, or a maker still running:** do nothing this tick. Do not save while a
   maker is running: a save takes every changed file, the maker's half-written ones too.
3. **Below the floor:** write a take and a Brief, and launch one maker.
   - Write a new ScenarioTake of the flow's Scenario, then its Brief, as in steps 1 and 2 of
     [copia-kit-base-write-and-fire-shotlist](/Copia/Skill/copia-kit-base-write-and-fire-shotlist.md).
     Under `## The brief`, write the instruction the maker is handed: the Being, Place and Outfit
     (or "make a new one"), the Scenario's acts and the number of shots. Under `## Why`, a line on
     what you are reaching for.
   - Save the take and the Brief: `git lex save "<take-id>: take and Brief"`.
   - Launch one general-purpose agent with this prompt (or your own maker skill), with the full
     path of your soul repo's root filled in:

     ```
     Run the skill copia-kit-maker-image-set-from-brief, in Copia/Skill/copia-kit-maker-image-set-from-brief.md, with Brief <copia/Brief/<brief-id>>. Work from the soul repo at <the full path of your soul repo's root>. Run each command on its own, with no pipes, chains or cd.
     ```
4. **When the maker returns:** read the Shotlist it names. Check that it has the number of lines
   the Brief asked for, that its lines use the Being, Place and Outfit the Brief named, and what
   the maker wrote under `## Notes`. Then run `git lex save "<what was fired>"`, and report in one
   line: the set id and how many lines were sent. The maker's choices and problems stay in the
   Shotlist's Notes.

## Checking what came back

Check what came back with [copia-kit-base-look-at-and-score-images](/Copia/Skill/copia-kit-base-look-at-and-score-images.md), when you choose to.
Looking is not part of the tick.

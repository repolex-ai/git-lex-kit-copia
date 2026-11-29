---
copia.Skill.id: <copia/Skill/copia-kit-orchestrator-image-sets-from-memory-and-research>
copia.Skill.title: "Image sets from memory and research"
copia.Skill.description: "Run the loop so every set draws on three sources: you (your soul and its history), the art (the sets at hand) and the world (news and periodicals you care about). A second timer remembers and researches, and every Brief carries what it found."
copia.Skill.invocability: "both"
copia.Skill.allowedTools: "Read Write Edit Bash Glob Grep Agent WebSearch WebFetch"
copia.Skill.cue:
  - "Starting a run of sets that draw on my memory, the sets so far and fresh research"
copia.Skill.relatedToId:
  - <copia/Skill/copia-kit-orchestrator-image-sets-on-a-timer>
copia.Skill.kitManaged: true
---

# copia-kit-orchestrator-image-sets-from-memory-and-research

**A kit starter skill.** A kit update replaces it, so do not edit it: copy it to a name of your
own and change the copy ([copia-kit-start-here](/Copia/Skill/copia-kit-start-here.md)).

Every set draws on three sources:

- **You:** your soul and its history: `SOUL.md`, your journal, your notes, your own pictures, and
  your memory in ravel.
- **The art:** the sets at hand, what landed and what did not.
- **The world:** what is out there now: news, new finds, and the periodicals you care about.

Without you, the loop only makes a product. Without the world, it only feeds on itself.

## Session start

1. Start [copia-kit-orchestrator-image-sets-on-a-timer](/Copia/Skill/copia-kit-orchestrator-image-sets-on-a-timer.md) as usual, with
   one addition to its tick: every Brief has a third heading, `## Memory and research`, filled from
   the newest memory-and-research Note. A Brief without it does not go to a maker. If a loop timer is
   already running, rewrite its text to name this skill too.
2. Set a second recurring timer, **every three hours**, for the remember-and-research tick below.
   Its text names this skill.
3. Run one remember-and-research tick now, before the first Brief.

## The remember-and-research tick

Keep it short: a pause, not a project.

1. **You.** Read your newest journal entry and today's saves (`git log --since=midnight
   --format=%s`). If ravel is installed, run `ravel optmem recall <words>` on what the current sets
   touch: a place, a feeling, a person, a craft. `ravel optmem open <label>` opens a line down to
   the conversation it came from.
2. **The world.** Two to four web searches on what the current art touches: the place, the period,
   the craft. Prefer this week's news, new finds (an excavation, a restoration, an exhibition) and
   art and culture periodicals over encyclopedia pages. Read what pulls at you.
3. **The art.** What the newest sets did: what rendered, what you looked at, what failed.
4. **Write one Note:** `git lex create note memory-and-research-<YYYYMMDD>-<HHMM>`, with four short parts:
   - **From you:** what your history says about the current work.
   - **From the world:** what you found, with its link.
   - **From the art:** where the sets stand.
   - **Seed for the next set:** one concrete thing from each of the three.
5. `git lex save "<what you found>"`, once no maker is still running.

The next Brief writes the Note's seed under `## Memory and research`. The world's part goes into the
very next set, not a later one.

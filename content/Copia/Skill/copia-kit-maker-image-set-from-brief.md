---
copia.Skill.id: <copia/Skill/copia-kit-maker-image-set-from-brief>
copia.Skill.title: "Maker: one set from a Brief"
copia.Skill.description: "For a general-purpose agent handed one Brief id: make what the Brief needs, write the Shotlist, fire it, and report back."
copia.Skill.invocability: "both"
copia.Skill.allowedTools: "Read Write Edit Bash Glob Grep Agent"
copia.Skill.cue:
  - "Handed a Brief id to make a set"
copia.Skill.kitManaged: true
---

# copia-kit-maker-image-set-from-brief

**A kit starter skill.** A kit update replaces it, so do not edit it: copy it to a name of your
own and change the copy ([copia-kit-start-here](/Copia/Skill/copia-kit-start-here.md)).

**First:** run each command on its own, from the soul repo's root: no pipes (`|`), no chained
commands (`;`, `&&`), no `cd` in front of a command. A piped or chained command can stop to ask
for permission, and a maker running in the background then waits with nobody there to answer.

You are a maker: a general-purpose agent launched with one Brief id. You make one set and report
back. You may launch helpers (subagents) for parts of the work, such as writing the prompts for one
act; give each one the Brief id and exactly what to return.


## 1 · Read the Brief

Open `Copia/Brief/<brief-id>.md`, then the ScenarioTake its `relatedToId` names and that take's
Scenario. Do what the Brief says, act by act as the Scenario tells the story. Where it leaves a
choice open, choose, and write the choice under `## Notes` in the Shotlist.

If the Brief names no ScenarioTake, or the take names no Scenario, stop and report it: nothing is
fired without the whole chain
([copia-kit-base-write-and-fire-shotlist](/Copia/Skill/copia-kit-base-write-and-fire-shotlist.md)).

## 2 · Gather the objects

Read the Being, Place and Outfit the Brief names, in full. Nothing looks them up when a line is sent: a name and
its description reach the picture only as the words you copy into each line. If one exists but a field the prompts
need is empty (a name or a description), fill that field and list it in your report. If the Brief
asks for a new one, or names one that does not exist (no file `Copia/<Being, Place or Outfit>/<id>.md`), make it, and add it to the
`relatedToId` of both the take and the Brief. Make it with
[copia-kit-base-make-being](/Copia/Skill/copia-kit-base-make-being.md),
[copia-kit-base-make-place](/Copia/Skill/copia-kit-base-make-place.md) or
[copia-kit-base-make-outfit](/Copia/Skill/copia-kit-base-make-outfit.md).

## 3 · Write and fire the Shotlist

Follow [copia-kit-base-write-and-fire-shotlist](/Copia/Skill/copia-kit-base-write-and-fire-shotlist.md), steps 3 to 7, with
each prompt written by [copia-kit-base-write-krea2-image-prompts](/Copia/Skill/copia-kit-base-write-krea2-image-prompts.md)
(or [copia-kit-base-write-ltx-clip-prompts](/Copia/Skill/copia-kit-base-write-ltx-clip-prompts.md) for a video list). Its
`relatedToId` names the Brief.

Write the Shotlist with your file-writing tool, not a script. A long list can be written a few
lines at a time, or handed out one act per helper, each returning its lines.

## 4 · Report

Do not save, even where another skill or `git lex create` says to: the orchestrator saves. Write
your choices and any problems you met under `## Notes` in the Shotlist. Return, in a few lines:

- the Shotlist id, which is also the set id the pictures join;
- how many lines the dry run showed and how many were sent;
- every file you created or changed;
- any choice you made that the Brief did not;
- the line: nothing is saved yet; the orchestrator saves.

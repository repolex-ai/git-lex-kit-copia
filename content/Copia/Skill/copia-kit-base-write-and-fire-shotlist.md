---
copia.Skill.id: <copia/Skill/copia-kit-base-write-and-fire-shotlist>
copia.Skill.title: "Make a Shotlist"
copia.Skill.description: "How to write a ScenarioTake, a Brief and a Shotlist, image or video, and fire it with coquette."
copia.Skill.invocability: "both"
copia.Skill.allowedTools: "Read Write Edit Bash Glob Grep"
copia.Skill.cue:
  - "Writing a Shotlist"
  - "Firing a set of images or clips"
copia.Skill.kitManaged: true
---

# copia-kit-base-write-and-fire-shotlist

**A kit starter skill.** A kit update replaces it, so do not edit it: copy it to a name of your
own and change the copy ([copia-kit-start-here](/Copia/Skill/copia-kit-start-here.md)).

A Shotlist is the list of prompts for one set, one shot per line.

**Every set is traceable.** It comes from a Scenario, through a ScenarioTake and a Brief, and each
document names the one before it in `relatedToId`:

| document | its `relatedToId` names |
|---|---|
| ScenarioTake | the Scenario, one Place, every Being and every Outfit it uses, and any Item held |
| Brief | the ScenarioTake, and the same Beings, Place, Outfits and Items |
| Shotlist | the Brief |

Nothing is fired until all four exist and link each other. Anyone can then answer, for any
picture, which story it came from and what was asked.

## 1 · Write the take

A ScenarioTake is one attempt at a Scenario, written before anything is fired. Use an existing
Scenario (`Copia/Scenario/`; the kit ships three starters) or write one with
[copia-kit-base-make-scenario](/Copia/Skill/copia-kit-base-make-scenario.md).

```bash
git lex create scenariotake <take-id>
```

```markdown
---
type: ScenarioTake
copia.ScenarioTake.id: <copia/ScenarioTake/<take-id>>
copia.ScenarioTake.title: "<a short name>"
copia.ScenarioTake.relatedToId:
  - <copia/Scenario/<scenario-id>>
  - <copia/Being/<being-id>>
  - <copia/Place/<place-id>>
  - <copia/Outfit/<outfit-id>>
---

## Intent
What this take is reaching for.

## Prediction
What you expect to land, and what you think is risky.
```

Write both before firing. A take written afterwards, to trace a set that already fired, says so in
its first line and writes "none written before firing" under `## Prediction`, never a guess made
after the fact.

## 2 · Write the Brief

```bash
git lex create brief <brief-id>
```

Replace the file it makes with this, filled in:

```markdown
---
type: Brief
copia.Brief.id: <copia/Brief/<brief-id>>
copia.Brief.title: "<a short name>"
copia.Brief.relatedToId:
  - <copia/ScenarioTake/<take-id>>
  - <copia/Being/<being-id>>
  - <copia/Place/<place-id>>
  - <copia/Outfit/<outfit-id>>
---

## The brief
The instruction for the set: the take, the Being, Place and Outfit, and the Scenario's acts with
their shots, 10 in all unless you choose otherwise.

## Why
A line on what you are reaching for.
```

A maker is handed a Brief that already exists and skips steps 1 and 2.

## 3 · Plan the shots

Give each act of the Scenario the shots the Brief names. Within an act, change one thing per
shot: the pose, the action, the facing or the crop. Keep the camera position steady within an act,
and across the set unless the Brief moves through the Place.

## 4 · Write the prompts

Image prompts follow [copia-kit-base-write-krea2-image-prompts](/Copia/Skill/copia-kit-base-write-krea2-image-prompts.md);
clip prompts follow [copia-kit-base-write-ltx-clip-prompts](/Copia/Skill/copia-kit-base-write-ltx-clip-prompts.md).

## 5 · Create the Shotlist

```bash
git lex create shotlist <shotlist-id>
```

```markdown
---
type: Shotlist
copia.Shotlist.id: <copia/Shotlist/<shotlist-id>>
copia.Shotlist.title: "<name>"
copia.Shotlist.shotlistMedium: image
copia.Shotlist.relatedToId:
  - <copia/Brief/<brief-id>>
---

## The lines
SUBJECT: An image of a woman in THE BACK GARDEN. WOMAN: MARA. ... CROP: [13:16] portrait.
<pan/Image/ab12cd34> denoising_strength=0.4: SUBJECT: An image of a woman in THE BACK GARDEN. ...

## Notes
```

Under `## The lines`, one shot per line and nothing else: no numbers, no bullets, no code fence.
Each line is one of two forms:

- `prompt`: the whole line is the prompt, sent exactly as written.
- `<pan/Image/ID> setting=value ...: prompt`: built from that picture in Pan, keeping its shape.
  Settings are optional: `denoising_strength` (0 to 1, lower keeps more of the picture; the server
  default is 0.75), `seed`, `subseed`, `subseed_strength`, `batch_size` (1 to 4).

**A video list** sets `copia.Shotlist.shotlistMedium: video`. Every line uses the second form and
makes one 12-second clip from its picture; the only setting is `seed`. An Action is optional: put
`<copia/Action/<id>>` before the colon, and name it in `relatedToId` too.

Under `## Notes`, anything about this firing: what departed from the Brief, and why.

`git lex create` writes more fields than the example shows. Fill the ones above; the others can
stay empty.

## 6 · Read it back

Read the whole list from the top. Check that each shot follows from the one before, and fix any
line that jumps. Check each line against the prompt skill's rules (labels, never pronouns) and fix
it now: Notes are for choices made, not for work still to do.

## 7 · Fire it

From the repo root, do a dry run first. It prints one line per shot and ends with how many would
be sent: check that it is the number of lines you wrote. Use `-n --json` only to inspect a line's
full request:

```bash
coquette image -n --shotlist '<copia/Shotlist/<shotlist-id>>' --aspect portrait
```

Then the same command without `-n`. The same command fires a video list.

- The pictures join a set named after the Shotlist. Add `--set-id <name>`, once or more, to put
  them in other sets too.
- `--aspect` is `portrait` (1664x2048), `square` (1856x1856) or `landscape` (2048x1664), and the
  `CROP:` in every line matches it. Leave `--aspect` off when any line starts from a picture.
- `--batch N` makes N images per shot. `--variation` (0.0 to 1.0) sets how far they differ.
- The whole list renders with one seed. That keeps a Being's face the same across the set; the
  variety comes from the lines.

## 8 · Save

```bash
git lex save "fired <shotlist-id>"
```

A maker skips this step; the orchestrator saves.

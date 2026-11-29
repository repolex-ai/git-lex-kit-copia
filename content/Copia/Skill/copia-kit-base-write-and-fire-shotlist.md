---
copia.Skill.id: <copia/Skill/copia-kit-base-write-and-fire-shotlist>
copia.Skill.title: "Make a Shotlist"
copia.Skill.description: "How to write a Brief and a Shotlist, image or video, and fire it with coquette."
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

A Shotlist is the list of prompts for one set, one shot per line. Every Shotlist names the Brief
it was written from.

## 1 · Write the Brief

```bash
git lex create brief <brief-id>
```

Replace the body it makes with two headings. Under `## The brief`, write the instruction for the
set: the Being, Place and Outfit, the number of shots, and the acts if it follows a Scenario. Under `## Why`, a line on what you are reaching for.
A maker is handed a Brief that already exists and skips this step.

## 2 · Plan the shots

Divide the shots evenly across the acts or beats. Within a beat, change one thing per shot: the
pose, the action, the facing or the crop. Keep the camera position steady within a beat, and across
the set unless the Brief moves through the Place.

## 3 · Write the prompts

Image prompts follow [copia-kit-base-write-krea2-image-prompts](/Copia/Skill/copia-kit-base-write-krea2-image-prompts.md);
clip prompts follow [copia-kit-base-write-ltx-clip-prompts](/Copia/Skill/copia-kit-base-write-ltx-clip-prompts.md).

## 4 · Create the Shotlist

```bash
git lex create shotlist <shotlist-id>
```

```markdown
---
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

## 5 · Read it back

Read the whole list from the top. Check that each shot follows from the one before, and fix any
line that jumps. Check each line against the prompt skill's rules (labels, never pronouns) and fix
it now: Notes are for choices made, not for work still to do.

## 6 · Fire it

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

## 7 · Save

```bash
git lex save "fired <shotlist-id>"
```

A maker skips this step; the orchestrator saves.

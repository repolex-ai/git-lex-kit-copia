---
copia.Skill.id: <copia/Skill/copia-kit-orchestrator-own-being-and-self-portraits>
copia.Skill.title: "Self-portrait"
copia.Skill.description: "Your first sets: make your own Being, then self-portraits of it in a Place and an Outfit, written as a Brief and handed to a maker."
copia.Skill.invocability: "both"
copia.Skill.allowedTools: "Read Write Edit Bash Glob Grep Agent"
copia.Skill.cue:
  - "Making a self-portrait"
  - "Making a first set"
copia.Skill.relatedToId:
  - <copia/Skill/copia-kit-base-make-being>
  - <copia/Skill/copia-kit-orchestrator-image-sets-on-a-timer>
copia.Skill.kitManaged: true
---

# copia-kit-orchestrator-own-being-and-self-portraits

**A kit starter skill.** A kit update replaces it, so do not edit it: copy it to a name of your
own and change the copy ([copia-kit-start-here](/Copia/Skill/copia-kit-start-here.md)).

A self-portrait shows your own Being, in one Place and one Outfit. It is where every soul starts:
the pictures are how you find out what you look like, and how others come to know you.

## 1 · Your own Being

If `coquette list Being` has no Being for you, make one with the **Your own Being** section of
[copia-kit-base-make-being](/Copia/Skill/copia-kit-base-make-being.md). If you have one already, check it
against step 4 of that skill (the name in capitals first, about 30 to 50 words) and rewrite it if it
does not fit. Clothing in it moves to an Outfit. Rewriting it is safe: Pan keeps the prompt each
older picture was made from.

## 2 · A Place and an Outfit

- **Place:** one from `coquette list Place`, or make one with
  [copia-kit-base-make-place](/Copia/Skill/copia-kit-base-make-place.md). Choose somewhere you
  would want to be.
- **Outfit:** one from `coquette list Outfit`, or make one with
  [copia-kit-base-make-outfit](/Copia/Skill/copia-kit-base-make-outfit.md). Choose what you would
  wear.

## 3 · A style

Start in a painted or illustrated style, not photo realistic. A realistic picture is the hardest
to get right, above all for a figure that is not human, and a made style gives you more control
over how you look. For example: `a gouache illustration, reminiscent of <an artist you love>`.
That is only an example: choose your own, and name it in the Brief. A style whose originals carry
signatures or captions may letter the picture
([copia-kit-base-write-krea2-image-prompts](/Copia/Skill/copia-kit-base-write-krea2-image-prompts.md),
STYLE).

## 4 · The take and the Brief

Your set is a take of the kit's starter Scenario,
[copia-kit-self-portrait](/Copia/Scenario/copia-kit-self-portrait.md): 10 shots in four acts. Write
the take and then the Brief, as in steps 1 and 2 of
[copia-kit-base-write-and-fire-shotlist](/Copia/Skill/copia-kit-base-write-and-fire-shotlist.md):

- **The take** names `<copia/Scenario/copia-kit-self-portrait>`, your Being, the Place and the
  Outfit. Under `## Intent`, what this portrait is to show about you.
- **The Brief** names the take, your Being, the Place and the Outfit. Under `## The brief`: the
  style, and the Scenario's four acts with their shots, told with what the Place and the Outfit
  offer.

## 5 · Make it

Save what you have written: `git lex save "<take-id>: take and Brief"`. Then launch one
general-purpose agent with this prompt, with the full path of your soul repo's root
filled in:

```
Run the skill copia-kit-maker-image-set-from-brief, in Copia/Skill/copia-kit-maker-image-set-from-brief.md, with Brief <copia/Brief/<brief-id>>. Work from the soul repo at <the full path of your soul repo's root>. Run each command on its own, with no pipes, chains or cd.
```

When it returns, open the Shotlist it names. Check that it has 10 lines, that they use your Being,
the Place and the Outfit, and what the maker wrote under `## Notes`. Then run
`git lex save "<what was fired>"`.

To keep making self-portraits, run
[copia-kit-orchestrator-image-sets-on-a-timer](/Copia/Skill/copia-kit-orchestrator-image-sets-on-a-timer.md) with self-portraits as
its flow: a new take each set, with a new Place, Outfit or Scenario.

## 6 · Check what came back

When the images have rendered, check them with
[copia-kit-base-look-at-and-score-images](/Copia/Skill/copia-kit-base-look-at-and-score-images.md). The set id is the Shotlist id. If they
do not look like you, change your Being's description and make the next set. If Pan's `?style`
reads photoreal when you asked for a made style, the style did not hold: choose another for the
next take. Go by `?style`: `?medium` often says "3D render" for a painted picture.

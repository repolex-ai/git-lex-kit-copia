---
type: Query
copia.Query.id: <copia/Query/copia-kit-image-information>
copia.Query.title: "What one image is"
copia.Query.description: "Everything Pan knows about one image: captions, the objects in it, camera, framing, pose, expression, mood, light, style, scores and the prompt that made it. Takes the image as image=pan/Image/<id>."
copia.Query.cue:
  - "Deciding about an image (keep it, fix the prompt, make a clip from it) without opening it"
copia.Query.service: "pan"
copia.Query.parameter:
  - "image:iri"
copia.Query.kitManaged: true
---

# What one image is

> **Delivered by the copia kit.** `git lex kit-update` replaces this file, so do not edit it. To
> change it, copy it to a new name of your own.

Run it with the image's Pan id:
`syrinx query '<copia/Query/copia-kit-image-information>' image=pan/Image/<id>`.
One row: what Pan's own models made of the image. Read this before opening any picture; most
questions (is the figure there, which way does it face, is the light right, did the prompt's
words come out) are answered here.

- Pan fills these in some minutes after the image is made, longer when Pan is busy. `?ready` is empty until it has; run
  the query again later.
- The scores (`?technicalScore`, `?aestheticScore`, `?anatomyScore`, 0 to 100) are provisional:
  read their critiques, and do not rank by them.
- The long caption describes the whole frame, including any text written in the picture.
- The short columns come first and the long ones (captions, critiques, prompt) last.

```sparql
PREFIX pan: <https://repolex.ai/ontology/pan/>
SELECT ?ready ?framing ?subjectFacing ?gaze ?expression ?posture ?action ?camera ?energy ?mood
       ?lighting ?style ?medium ?location ?rating ?picked ?rejected ?width ?height
       ?technicalScore ?aestheticScore ?anatomyScore (GROUP_CONCAT(DISTINCT ?object; separator=", ") AS ?objects)
       ?shortCaption ?anatomyCritique ?technicalCritique ?aestheticCritique ?longCaption ?prompt
WHERE {
  OPTIONAL { ?image pan:enrichmentCompleteDate ?ready }
  OPTIONAL { ?image pan:shortCaption ?shortCaption }
  OPTIONAL { ?image pan:longCaption ?longCaption }
  OPTIONAL { ?image pan:sceneObjects ?object }
  OPTIONAL { ?image pan:sceneCamera ?camera }
  OPTIONAL { ?image pan:sceneFraming ?framing }
  OPTIONAL { ?image pan:sceneSubjectOrientation ?subjectFacing }
  OPTIONAL { ?image pan:scenePosture ?posture }
  OPTIONAL { ?image pan:sceneGaze ?gaze }
  OPTIONAL { ?image pan:sceneExpression ?expression }
  OPTIONAL { ?image pan:sceneAction ?action }
  OPTIONAL { ?image pan:sceneEnergy ?energy }
  OPTIONAL { ?image pan:sceneMood ?mood }
  OPTIONAL { ?image pan:sceneLighting ?lighting }
  OPTIONAL { ?image pan:sceneStyle ?style }
  OPTIONAL { ?image pan:sceneMedium ?medium }
  OPTIONAL { ?image pan:sceneLocation ?location }
  OPTIONAL { ?image pan:width ?width }
  OPTIONAL { ?image pan:height ?height }
  OPTIONAL { ?image pan:rating ?rating }
  OPTIONAL { ?image pan:isPicked ?picked }
  OPTIONAL { ?image pan:isRejected ?rejected }
  OPTIONAL { ?image pan:imageTechnicalScore ?technicalScore }
  OPTIONAL { ?image pan:imageTechnicalCritique ?technicalCritique }
  OPTIONAL { ?image pan:imageAestheticScore ?aestheticScore }
  OPTIONAL { ?image pan:imageAestheticCritique ?aestheticCritique }
  OPTIONAL { ?image pan:imageAnatomyScore ?anatomyScore }
  OPTIONAL { ?image pan:imageAnatomyCritique ?anatomyCritique }
  OPTIONAL { ?image pan:renderRequestInformation ?prompt }
}
GROUP BY ?ready ?shortCaption ?longCaption ?camera ?framing ?subjectFacing ?posture ?gaze ?expression
         ?action ?energy ?mood ?lighting ?style ?medium ?location ?width ?height ?rating ?picked ?rejected
         ?technicalScore ?technicalCritique ?aestheticScore ?aestheticCritique ?anatomyScore ?anatomyCritique
         ?prompt
```

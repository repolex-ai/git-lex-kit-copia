---
type: Query
copia.Query.id: <copia/Query/copia-kit-images-in-set>
copia.Query.title: "The images in a set"
copia.Query.description: "Every image in one Pan image set, with its rating and short caption where it has them. Takes the set as set=pan/ImageSet/<set-id>."
copia.Query.cue:
  - "Finding the images in a set, to look at them or make clips from them"
copia.Query.service: "pan"
copia.Query.parameter:
  - "set:iri"
copia.Query.kitManaged: true
---

# The images in a set

> **Delivered by the copia kit.** `git lex kit-update` replaces this file, so do not edit it. To
> change it, copy it to a new name of your own.

Run it with the set's Pan id:
`syrinx query '<copia/Query/copia-kit-images-in-set>' set=pan/ImageSet/<set-id>`.
One row per image, in order of id. `?ready` is when Pan finished reading the image, some minutes
after it was made, longer when Pan is busy; until then its caption is empty. For everything about one image, run
[copia-kit-image-information](/Copia/Query/copia-kit-image-information.md).

```sparql
PREFIX pan: <https://repolex.ai/ontology/pan/>
SELECT ?image ?ready ?rating ?caption
WHERE {
  ?image a pan:Image ;
         pan:relatedToId ?set .
  OPTIONAL { ?image pan:enrichmentCompleteDate ?ready }
  OPTIONAL { ?image pan:rating ?rating }
  OPTIONAL { ?image pan:shortCaption ?caption }
}
ORDER BY ?image
```

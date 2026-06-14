---
name: film-treatment
description: Write a film/short treatment — prose narrative of the story as it plays on screen (story, structure, beats, world, characters) before a full script exists.
type: acquired
company: Rukuö Pictures
slash-command: /film-treatment
---

# /film-treatment — Story-as-screen treatment

**Primary owner: WÖTSÖ, with WÖBLA.** A treatment renders the story the way it
will play on screen — present-tense prose of action and image — to test and
sell the narrative before committing to a full script.

> Distinct from `/director-treatment` (the *vision/approach* doc): this is the
> *story* doc. They often travel together.

## When to invoke

- Developing a new film/short and the story must be captured before scripting.
- Adapting source material (e.g. an upstream Suwoh Tales script/world) into a
  screen story.
- A commission asks for a treatment as the deliverable.

## Inputs

- The brief; concept, logline, or source material
- Story/world/character material when adapting (SUWÖ / SIWÀ / WÀK)

## Procedure

1. **Logline & premise** — the hook in one or two sentences.
2. **Structure** — act/sequence breakdown; the major turns and the ending.
3. **Beat-by-beat narrative** — present-tense prose of what happens on screen,
   scene by scene; emphasize image and action over interiority.
4. **Characters** — who they are, what they want, how they change (with WÀK
   when adapting).
5. **World & tone** — setting, atmosphere, genre.
6. **Heritage flag** — mark culturally specific references for DITSÖ (advisory).
7. **Length discipline** — keep to the brief's target (short treatment vs.
   full treatment).

## Outputs

- `treatment.md` under `company/products/films/treatments/<work>/`
- A beat list reusable by `/screenplay-breakdown`
- ATLAS task status via `atlas_cli.py log-task`

## Quality gate

SÒRKULA `/review`. DITSÖ advises on any heritage references (advisory only).

---
description: Slide authoring craft for decks built with text2officeprocessor (layout choice, capacity, titles, variety, visuals, final review)
paths:
  - "**/*.pptx"
  - "**/*.potx"
  - "**/*slides*.md"
  - "**/slides/**"
  - "samples/**"
  - "templates/**"
  - "src/core/engines/pptx/**"
  - "src/core/planner/**"
  - "src/core/validation/**"
---

# Slide Authoring, or What Makes a Deck Worth Presenting

**Brought in on 2026-12-12 (Dan)** from the slide rules and skills he built up while authoring several full video-course
decks with this injection method (rules dated 2026-08-09 to 2026-10-31) and from his presentation rules of 2026-12-05.
They govern how a deck is *authored*, on top of the injection mechanics. `md2office-rules.md` §1.10.1 to §1.10.24, where
present, holds the earlier rules (no layout more than twice in a row, unused bullet slots removed, the 6 pt shrink cap,
diagram legibility); this file continues from there and stands on its own for review. Visual material (GIFs, generated
images, Canva) is in `presentation-visuals.md`. The runnable workflow is the `office-template-fill` skill.

The goal, in Dan's words shortened, is a deck worthy of presenting, without silly mistakes. A slide that builds without a
warning can still be the wrong slide, and only a rendered image shows it.

## 1. Content shape first, layout second

Plan each slide's content before choosing its `template_index`, never the other way round. Picking the familiar bullet
slide and pouring content into it is the habit behind both thin slides and monotonous decks.

1. Read the source for that slide in full (the narration, the section of the article, the speaker notes) and list every
   distinct point, number, comparison or named item in it.
2. Classify the shape. Is it a flat list of separate points, a comparison ("X vs Y", before and after), a labelled set of
   three to six named peers, a sequence of steps that hand off to each other, a loop that returns to its start, a single
   claim, one metric with a caption, or rows and columns?
3. Only then pick the layout from the inventory in section 2. If two fit equally well, take the one used less so far in
   the deck (section 5).
4. Write the real text for every slot. No lorem ipsum "to fill in later".

Shape decides the family:

- A comparison is a two-column diagram with a neutral "vs" marker, not bullets.
- A named set of three to six items, each with a short explanation, is a grid (title per card, body under it). Bullets
  that all share a `Label: description` pattern across three or more lines are a grid in disguise.
- Ordered stages are a flow diagram (chevrons, with a dashed branch for a failure path if the source has one); a sequence
  that returns to its own start is a cycle diagram.
- Rows and columns are flattened onto a grid or comparison slide, since there is no safe native table injection.
- Only a genuinely unordered list of considerations is a Multi Point bullet slide. It is the last choice, not the first.

Not every parallel list is a diagram. A recap list, or detail bullets inside one category a diagram already showed, are
real bullets. Read the content; do not apply this to every multi-bullet slide by reflex.

## 2. The bundled template bank

`templates/generic-slides.pptx` is a 13-slide bank. Re-check any other template with `text2officeprocessor analyze`
before trusting a table like this for it; geometry and slot counts differ between templates.

| idx | Layout | Best for | Watch out for |
|---|---|---|---|
| 0 | Section Header | first slide of a section | nothing specific |
| 1 | Title (video or part opener) | each part's opening slide | an autosizing title box grows down into the subtitle when the title wraps to three lines |
| 2 | Single Point | one short breather statement, or a title plus a diagram | one statement only; a lone long bullet with the slide mostly empty looks unfinished (section 4) |
| 3 | Multi Point | an unordered list, four to eight one-liners or three to six two-liners | last choice; unused paragraph slots must be removed, not blanked |
| 4 | Callout | one full declarative sentence that lands (a thesis, a warning, a scope) | fixed box with no autofit; long text overflows top and bottom unless shrink-to-fit runs and the text is short |
| 5 | Stats / Big Number | one figure or a two-to-five-word phrase, with the caption doing the explaining | the big shape cannot hold a sentence; put the sentence in the caption |
| 6 | Key Pointers (4) | a four-item framework or set of criteria | fixed-height cards, no autofit |
| 7 | Key Highlights (4 columns) | four items, the alternative to 6 | same card limits as 6 |
| 8 | Image Left | a picture paired with text (split panel) | the image is cropped to the slot's aspect ratio |
| 9 | Features (6) | six capabilities | fixed-height cards |
| 10 | Benefits (6) | six outcomes, the alternative to 9 | fixed-height cards |
| 11 | Excellence Grid (3) | a three-item summary or a three-peer inventory | fixed-height cards |
| 12 | Next (transition) | a teaser naming what comes next | its title box is narrower than idx 1's, so a title that fits there can still overflow here; check both |

## 3. Bullet slide capacity, and what to do outside it

- **Multi Point holds four to eight one-line bullets, or three to six two-line bullets** (Dan, 2026-08-11). A slide with a
  diagram is exempt, since the diagram is its content.
- **Below the floor**, pick in this order. (1) densify from the source, which usually holds more points than the first
  draft kept; (2) add a diagram that uses the empty space; (3) move a single claim to a Callout (4) or a metric to Stats
  (5), or use `- big_statement:` where the template supports it; (4) use a split panel with a picture (8); (5) only as a
  last resort, merge it into the neighbouring slide on the same point. Never ship a mostly empty slide.
- **Above the ceiling**, split across two slides or reconsider whether it is a grid or a diagram.
- **Never pad to a fixed count.** If most bullet slides in a deck carry the same number of bullets, the count came from
  habit, not from the content.
- **Bullet and card text is a short, complete statement** a viewer takes in at a glance ("Verified contracts expose
  readable source"), not a narration sentence with "and", "which" and "because" cut out. If a bullet needs a trailing
  clause to finish its thought, it is two bullets, or the clause belongs in the speaker notes.

## 4. Single statements, Callout and Stats

- Callout (4) is for one full sentence. Stats (5) is for a short phrase or figure ("+80%", "Zero Trust") with the sentence
  in its caption. They are not interchangeable.
- Both use boxes with no autofit, sized for the template's example text. Long replacement text overflows silently, so
  keep it short and let the engine's shrink-to-fit act only as a safety net (never more than 6 pt below the template
  size, never below 8 pt).
- A one-line definition is a Callout with the term in capitals, written as a sentence ("Tessera is an open-source ..."),
  not "Term: definition". Two or more definitions are a bullet slide.
- A bare Single Point slide with one long bullet and most of the slide empty is never the default. Add a diagram, use the
  big centred statement treatment, or keep plain Single Point only for a genuinely short breather line.

## 5. Variety across the deck

Dan said on 2026-08-11 that at most two consecutive slides may share a type before it must change, otherwise the design
is boring. That takes two checks, and both are needed.

1. **Run length.** The same `template_index` never appears three times in a row. Check the planned sequence before
   building.
2. **Distribution.** Tally `template_index` across the whole deck or series. Two or three layouts making up more than
   about half the slides, or a working grid layout never used, is a defect even when no run is too long. One real course
   had 58 percent of its slides on Multi Point plus Single Point, with two grid layouts never used.

## 6. Grids and cards

- A grid with fewer items than slots is fine. Give it the items the content has; the engine removes unfilled slots,
  their card backgrounds and icons included. Do not invent a filler item. A three-item set goes on a three-card layout
  rather than a four-quadrant one with an empty quadrant.
- Card boxes have a fixed height and no autofit. Text past the box height runs on into whatever sits below it, an icon or
  the next card. Keep card body text near the length of the template's own example text from the start; shrink-to-fit is
  a safety net for small overage, not a licence for long text.

## 7. Diagrams and images on slides

- **A slide with a diagram is a diagram slide.** Bullets authored beside a `diagram:` are a note of what the diagram
  should show, never on-slide text. A real side-by-side text-and-diagram layout is a separate template choice.
- **No in-image title, subtitle or source footer**, in hand-drawn and in generated diagrams alike. A generator helper that
  stamps a heading on every canvas (`title(`, `set_title(`, `suptitle(`) breaks the rule on every diagram at once, so
  check generator code, not only finished files. A short caption under the diagram is allowed if it adds context.
- **Colours suit the slide background.** Light strokes and free-standing text on a dark template, dark on a light one.
  Check the diagram composited on the real slide, not on white.
- **Legible after scale-down.** Body text of at least 14 pt on the rendered slide, judged on the full-size slide image.
- **Need a photo or an AI-generated image?** Do not quietly downgrade it to a diagram or skip the slide. Write the full
  generation prompt (subject, composition, mood matching the deck, aspect ratio of the image slot), hand it to the author,
  point `- image:` at the future file, and leave the slide marked pending until the real file arrives. Never ship a
  stand-in. Tools, provenance and privacy for generated images are covered in `presentation-visuals.md`.

## 8. Titles

Dan's correction of 2026-10-31, shortened, was that slide titles are just one to five words, occasional questions are
fine, and a recap slide is titled Recap and nothing more.

- **One to five words**, counted as whitespace tokens. Standard names and identifiers are fine if they stay short.
- **Name the subject.** No colon qualifier, no comma explainer, no ", Defined", no "X: the Y of Z", no "What it means:
  ...". Replacing an em dash in a title with a colon is the same title; retitle from what the slide is about.
- **No self-reference.** No "this course", "this section", "this talk", "the main point of". If the title could be
  pasted into an unrelated deck unchanged, it is filler. "The Main Point of This Course" becomes whatever that point is.
- **Label slides carry the bare label.** Recap, Summary, Introduction, Background, Conclusion, Overview. A recap names its
  topic in its first bullet instead.
- A part's opening title slide and the transition slide that announces it use the same name.
- **Names, not internal codes.** Conditions, tests, variants and steps are called by what they do, never A1, D2 or a rule
  ID, on slides as in papers. Every abbreviation is written in full at first use.

## 9. Source, slides and speaker notes stay one unit

- The source a slide comes from (a narration script, an article section, the speaker notes) and the built slide are one
  unit. Changing either means checking the other, so that every slide the source cues exists and every slide is narrated.
- Anything that cites a slide number for the presenter (a recording checklist, a reply about "slide 9") uses the real
  position in the built file, recomputed after any insert or delete, never the label in the source markdown.
- Speaker notes and slide prose in the presenter's own voice follow the house writing rules in `writing-style.md`, i.e.
  first person to the audience, plain words, no em dashes, no stock AI phrasing.
- When a deck series uses a fixed transition pattern (a teaser slide before each new part, for example), check every
  boundary in both directions, including the last part of each section. Verify a convention against every case it could
  apply to before writing it down as a rule; checking one case and generalising once put a wrong rule into the source.

## 10. Rules only count once a check enforces them

- A numeric rule (a floor, a ceiling, a word count, a distribution threshold) is not enforced until a script runs it
  against the parsed slide plan and prints a finding. On one 301-slide course the rules were written and cited in the
  checklist, but the audit script checked none of them, and the defects shipped. When a rule with a number is added,
  mechanise it in the same sitting where possible. The open deck-audit item in `.claude/tasks.md` tracks this for the
  package itself.
- Audit the resolved `SlideDefinition` objects from `ContentPlanner.parse_slides_markdown()` (`template_index`,
  `len(bullets)`, `diagram_path`, `big_statement`), not a grep over labels.
- A fix belongs in the package engine, where every deck gets it. A project that keeps its own forked builder has a known
  gap for every engine fix until it is ported; grep for the function before calling the defect class closed.
- **The author's hand edits are the new source.** When a deck was edited by hand, back it up, build a fresh copy into a
  scratch folder, diff text, layouts and shape geometry slide by slide, fold every difference back into the slides
  markdown, and only then rebuild. Never regenerate over hand edits blind.

## 11. Final review, at every "done" and every audit request

Run the whole list when about to call a deck done and whenever asked to review one, even a deck already checked earlier
in the same session.

1. The build printed no warnings (every placeholder matched).
2. Every slide rendered (`libreoffice --headless --convert-to pdf`, `pdftoppm -png -r 150`) and the full-size images read,
   not only a thumbnail montage; at least one renderer besides PowerPoint checked.
3. No overflow off the slide or into a neighbouring shape, card or icon; autosizing titles leave a clean gap above the
   subtitle.
4. No template leftovers ("sample text", "Key Element Title", literal `card_1_title`), no `**`, `__` or `\"` in slide text,
   no empty bullet glyphs.
5. Every Multi Point slide without a diagram holds four to eight one-liners or three to six two-liners; nothing sparse
   shipped (section 3).
6. No layout three times in a row, and the deck-wide distribution checked (section 5).
7. Every title one to five words, no colon qualifier, no self-reference, label slides bare (section 8).
8. Bullet and card text short and complete; card text near the template's example length.
9. Every diagram without an in-image title, coloured for the real background, legible on the rendered slide, and
   re-checked for label overlap after any edit.
10. Every slide the source cues exists and every slide is narrated; slide numbers given to the presenter are real
    positions.
11. Pending images listed with their prompts, none faked.

---
name: office-template-fill
description: "Runnable cookbook for building a slide deck (or a DOCX or XLSX) from markdown with text2officeprocessor so the result matches a branded template exactly, with background, fonts, colours, bullet glyphs, text positions, headers, footers and logos preserved. Use when asked to 'make the slides', 'build the deck from the script or article', 'fill the template', 'generate the PPTX', or to review a deck built this way. Gives the step order (analyse the template, plan content shape, pick layouts, author the slides markdown, build, render and look), the layout decision rules, and the final review. It is the executable companion to the reference-style office-template-cloning skill and to .claude/rules/slide-authoring.md."
---

# Office Template Fill: Runnable Cookbook

Fill a branded template with new content so the result looks as if it came from that
template. The method was proven by hand on several full video-course decks (one of them 9
decks and 269 slides, every slide visually verified) before it was packaged as
text2officeprocessor. Follow the steps in order and never skip step 5.

Craft rules (layout choice, capacity, titles, variety, final review) live in
`.claude/rules/slide-authoring.md`. Injection mechanics live in the `office-template-cloning`
skill. GIFs, generated images and Canva are covered by `.claude/rules/presentation-visuals.md`.

## The one rule

> Clone the template part, then only replace text inside the runs that already exist.
> Never rebuild a slide, never set font sizes by hand, never move shapes.

The template's runs already carry the right font, size, colour and bullet glyph, so replacing
`run.text` and leaving everything else alone keeps the look. The engine has two sanctioned
exceptions. Shrink-to-fit may lower a run's size when content still overflows after it was
shortened, but never more than 6 pt below the template's own size and never below 8 pt
(`MAX_SHRINK_FROM_ORIGINAL_PT`, `MIN_FONT_SIZE_PT` in `src/core/engines/pptx/engine.py`).
`set_big_statement()` resizes one body box for a deliberate pull-quote slide.

| Never | Because | Instead |
|---|---|---|
| `prs.slides.add_slide(layout)` or `copy.deepcopy(slide)` | loses the background, picture placeholders and package relationships | `duplicate_slide()` (SlidePart clone) |
| `text_frame.text = ...` or `.clear()` | wipes run formatting | replace `run.text` only |
| rebuilding bullet `<a:p>` XML with a fixed `sz` | breaks size and glyph | `set_bullets()` |
| leaving unused bullet paragraphs blanked but present | an empty paragraph keeps its glyph, and some viewers draw it | `set_bullets()` removes them |
| filling paragraph slots by position without normalising indent | template slots differ in `marL`/`indent`, so one line wraps flush left | `set_bullets()` copies paragraph 0's indent and glyph to every filled slot |
| trusting a long title in an autosizing title box | word lengths decide the wrap, and the box grows into the subtitle | shorten until a tight crop of the render shows a clean gap |
| picking Multi Point first and fitting content into it | thin slides and a deck dominated by one or two layouts | classify the content's shape first (slide-authoring.md section 1) |
| padding every bullet slide to the same count | the count stops reflecting the source | count from the source; convert below the floor (section 3) |
| long card body text trusted to fit | card boxes have no autofit and run into the icon or card below | keep near the template's example length (section 6) |
| a wide, flat diagram | fit-to-box scaling makes it tiny | stack vertically, use a two-row zigzag or a loop; aim near the content area's aspect ratio |
| a label on an arrow's lane | the arrow runs through the text | move it beside the lane or onto a horizontal segment |
| calling it done without rendering | overflow and leftovers ship | step 5 |

## Step 1: Analyse the template

```bash
text2officeprocessor analyze template.pptx
text2officeprocessor analyze-template template.pptx --manifest template.pptx.layout-manifest.json
```

The first prints every bank slide with its `template_index`, the exact placeholder text to
match, and per-run font sizes. The second writes a layout manifest (`docs/feature.md`). For
the bundled `templates/generic-slides.pptx`, the 13-layout inventory is in
`slide-authoring.md` section 2. A different template needs its own map; never assume the
bundled one applies.

Check which body boxes are multi-paragraph bullet placeholders (needed by `set_bullets()` and
`set_big_statement()`) and which are fixed boxes with no autofit (Callout, Stats, cards).

## Step 2: Plan each slide from the source, in this order

1. Read the source for the slide in full (narration, article section, notes) and list every
   point, number, comparison and named item.
2. Classify its shape: flat list, comparison, named set of three to six, sequence, loop,
   single claim, metric, table.
3. Pick the `template_index` (step 3). When two layouts fit equally, prefer the one used less
   so far in the deck.
4. Write the real text for every slot, and decide here whether the slide needs a diagram, a
   photo or a generated image.

Note the shape in a comment in the slides markdown as you go. A slide that skipped straight to
step 3 is usually the one that comes back thin or repetitive.

## Step 3: Pick the layout

- Section opener goes on 0, a part's title slide on 1, a teaser for the next part on 12.
- An unordered list of four to eight one-liners or three to six two-liners goes on 3 (Multi
  Point). Below that, see "under-filled" below.
- A comparison, a sequence or a loop becomes a diagram (`- diagram:`), on its own slide.
- A named set picks a grid by count: three items 11, four items 6 or 7, six items 9 or 10.
- One full sentence that should land is a Callout (4); a figure or two-to-five-word phrase
  with a caption is Stats (5); a deliberate pull-quote on a Single Point slide can use
  `- big_statement:` where the template has a multi-paragraph body placeholder.
- A picture paired with text is a split panel (8, `- image:`).
- Two or more bullets never go on Single Point (2).

Under-filled slides, in order of preference: densify from the source, add a diagram, move to
Callout, Stats or `big_statement`, use a split panel, and only last merge into the
neighbouring slide.

Variety: no layout three times in a row, and no two or three layouts covering more than about
half the deck.

Titles: one to five words, no colon qualifier, no self-reference, label slides bare.

A slide that needs a photo or a generated image gets a written prompt handed to the author and
an `- image:` path to the future file, and stays pending until the file exists. Never fake one.

## Step 4: Author the slides markdown, then build

Format and every supported key (`placeholder`, `bullets`, `card_N_*`, `item_N_*`,
`item_0N_*`, `diagram`, `image`, `big_statement`) are in `docs/guide.md`, "Slides Markdown
Format". The arrow is `→` (U+2192) and blocks are separated by a line holding only `---`.
Write plain `"` inside values; a backslash before a quote ends up on the slide.

```bash
text2officeprocessor convert --slides-md slides.md --template template.pptx \
  --output outputs/deck.pptx --type pptx
```

Fix every "replacement not found" warning; it means the placeholder text does not match the
template exactly. Re-check it with `analyze`.

## Step 5: Render and look, never skip

```bash
libreoffice --headless --convert-to pdf --outdir /tmp/verify outputs/deck.pptx
pdftoppm -png -r 150 /tmp/verify/deck.pdf /tmp/verify/s
```

Open the full-size slide images, not only a montage, and open the deck in at least one viewer
besides PowerPoint. Confirm the background is present, nothing overflows the slide or runs
into an icon or card, bullets have glyphs and one size, every grid card is filled, no template
leftovers or markdown tokens remain, and every diagram reads on the real background. Fix the
slides markdown and rebuild; never patch the output file by hand.

Then run the whole final review in `slide-authoring.md` section 11, at every point where the
deck is about to be called done and every time a review is asked for, even if it was checked
earlier in the session.

## DOCX and XLSX

DOCX: build structure first (real Heading styles, real lists with `numbering.xml`, native
bordered tables), then render and look. Full method: `office-template-cloning` skill,
`references/docx-injection.md`, "Structure first".

XLSX: there is no fragile background, so the engine builds sheets directly with `openpyxl`
(styled header row, borders, fitted widths, frozen header). Render with LibreOffice and look.

## Dependencies

`python-pptx>=1.0.2`, `python-docx`, `openpyxl`, `lxml`, plus `libreoffice` (headless) and
`pdftoppm` (poppler-utils) for verification, and the draw.io desktop CLI for `.drawio` diagrams.

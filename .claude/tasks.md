# Tasks

Dan annotates an item directly with a line beginning `DAN:` underneath it —
that annotation is an instruction, work the item the way he answered it
there, not as commentary to re-litigate.

## Next-version release — shipped as 0.5.2 (2026-08-20)

Full plan was at `docs/internal/plan.md` (gitignored). All items landed;
see `docs/changelog.md`'s `[0.5.2]` entry for the public writeup and
`.claude/sessions.md`'s 2026-08-20 entry for how it was executed.

Nothing pending from that release.

## Deck authoring rules not yet enforced by the package (added 2026-12-12)

Found while bringing Dan's slide rules into `.claude/rules/slide-authoring.md`. Each is a
feature or a behaviour change, so it is listed here instead of being built on the spot.

- [ ] **Slide plan audit.** A check over the parsed `SlideDefinition` list (a `validate` step
  or an `audit-slides slides.md` command) that flags titles over five words, colon
  qualifiers, ", Defined" and self-referential titles; Multi Point slides outside four to
  eight one-liners or three to six two-liners; the same `template_index` three times in a
  row; two or three layouts covering more than about 60 percent of a deck, or a grid layout
  never used; a lone short Single Point line with no diagram or `big_statement`; a slide
  with both `diagram` and `bullets`; and a literal `\"` in any value. `title_max_length: 80`
  in `default_rules.yaml` is read by nothing today. (slide-authoring.md sections 3, 5, 8, 10)
- [ ] **Diagram wins the slide.** When `diagram_path` is set, skip `set_bullets()` and remove
  the body placeholder shapes, so bullets and a diagram never render on top of each other.
  Needs a test on the bundled bank and one other template. (section 7)
- [ ] **`set_big_statement()` on single-paragraph bodies.** It only recognises a body with
  three or more mostly empty paragraph slots, so on the bundled `generic-slides.pptx` Single
  Point slide it logs a warning and does nothing (checked 2026-12-12 by rendering). Since
  2026-12-12 `- big_statement:` is parsed from slides markdown, which makes this gap visible.
- [ ] **Speaker notes.** A `- notes: "..."` key in slides markdown written to the slide's notes
  page. The extractor already reads notes; the engine never writes them.
- [ ] **DOCX structure audit.** After any LibreOffice resave, check Heading styles with
  `outlineLvl`, no heading fused with its body, lists with `numPr` and a `numbering.xml`, native
  bordered tables with a header row and no mid-word column breaks, and no markdown tokens.
  (office-template-cloning skill, docx-injection.md "Structure first")
- [ ] **Planner variety.** `ContentPlanner.plan_slides()` (raw markdown path) does not avoid three
  identical layouts in a row or prefer the less-used of two fitting layouts.
- [ ] **Check the "high-capacity" index.** `high_capacity_layouts: [6, 7]` labels 6 as "Multi
  Point", and `content_fitter.py` sends split bullet content to `template_index=6`; in the
  bundled bank 6 is Key Pointers (4) and Multi Point is 3. Confirm which is intended before
  changing either.

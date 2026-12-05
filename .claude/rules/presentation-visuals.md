# Presentation Visuals: GIFs for Graphs, AI-Generated Images, Canva

**Standing instruction, 2026-12-05 (Dan):** "In presentations you should use GIFs to show different things like graphs.
Also use Claude in Chrome to get AI-generated images from Gemini or ChatGPT. You can use the Canva MCP or Canva in
Claude in Chrome to do that." Applies to every deck, talk, defence, pitch and slide-based report in this repo. Mirrored as
`.claude/rules/presentation-visuals.md` in every repo that makes presentations (the research companion repos,
`project-veritas`, `project-cogtwins`, `ec-council`, `training`, `text2officeprocessor`, `deep-boi-gov-pk`,
`AI-Lead-manager`, `biodiversity-system`, `fabric-inspector`, `MOL-cmms-maximo-alt`,
`speech-recognition-history-evolution-book`, `aeon-novel`, `coder-with-vibes-taylor-francis`). Change all together.

## What to do

1. **Animate what moves.** A result that unfolds (a curve growing over runs, bars filling per condition, a pipeline
   step by step, a before and after) goes on the slide as a GIF. Build it with a script from the frozen result files
   (matplotlib `FuncAnimation` or frames joined with Pillow or ImageMagick), never from typed numbers, and keep the
   script beside the deck. Four to eight seconds, looping, readable on the first frame.
2. **Illustrations come from image generators.** For title slides, concept pictures and section dividers, generate
   images with Gemini or ChatGPT through Claude in Chrome, in Dan's own signed-in session, or with Canva (the Canva MCP
   or Canva in Chrome). Never sign in on his behalf; if a session is signed out, say so.
3. **Canva for layout and polish** where a template does not bind the deck: generate, edit and export designs with the
   Canva MCP, then bring the exported slides or images into the deck.
4. **Data stays truthful.** Graphs, tables and numbers are never AI-generated; they come from scripts over the frozen
   results (`readme-and-figures.md`, `diagrams.md`). An AI image never stands in for a result, a diagram of our system
   or a real person, logo or product.
5. **Nothing private goes into a prompt.** No restricted data (NADARA, company data), unpublished numbers, client
   material or personal data is typed into Gemini, ChatGPT or Canva; prompts describe the idea only.
6. **Keep the provenance.** Save each generated image and GIF in the deck's `assets/` folder and log it in a short
   `assets/SOURCES.md` (tool, prompt, date, where used). Check the tool's terms allow the use, and label images as
   AI-generated where the venue or client asks.
7. **Check before it goes out.** Look at every slide rendered (`diagrams.md`). A GIF plays in PowerPoint and Google
   Slides but not in PDF, so the PDF export gets a clear static frame of each GIF instead.

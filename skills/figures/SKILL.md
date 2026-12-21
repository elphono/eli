---
name: figures
description: Draw a figure (a diagram, schema, flowchart, sketch or infographic) as a self-contained HTML page at two or three ELI levels, where a shape says what sort of thing a node is and a colour says who acts. Use it whenever the user asks for a drawing, a diagram, a schema, a chart of steps or an infographic, in any language (dessin, schema, diagramme, croquis, Zeichnung, Skizze, dibujo, esquema, disegno...), and whenever an explanation needs a diagram that branches, loops or has more than five nodes. Not for charts of data values.
---

# ELI figures

A figure is a page of its own: one subject, drawn at two or three levels, one visible at a time.
The levels and the writing rules live in the `eli` output style. Work through the steps in order.

## 1. Write the brief first

Before any markup, in your working notes: **the message** (one sentence the figure makes
obvious; two sentences, two figures), **the level** asked (ELI-lambda by default), **the form**
(step 2), and for every candidate element (step, actor, number, exception) whether each level
**shows**, **merges** or **hides** it. Then check every fact the figure states, all the reads in
one message.

## 2. Choose the form

| What the message says | Form |
|---|---|
| a sequence: this, then this, then this | `chain` |
| a fork: depending on one question, one way or another | `branch` |
| a repetition: the last step leads back to the first | `cycle` |
| a hand-off between actors, in order | `lanes` |
| a structure: parts and what passes between them | `map` |

A comparison stays a table; a single number or two nodes are a sentence.

**How a project is built**: the page carries the three levels and opens on ELI-Architect
(`data-open` on its panel, a link ending in `#eli-architect`). Each level holds the overview
(`map`) first, then one figure per flow that matters (`chain` or `lanes`), each with its lead
sentence; the least text, no sentence cut short.

## 3. What each level shows and hides

Ask of every element: **would the reader miss it if it were gone?** If only someone one level
down would, move it there.

| Level | Shows | Hides | Nodes per figure, at most |
|---|---|---|---|
| ELI-lambda | the promise and the path a person sees | mechanisms, component names, exceptions | 9 |
| ELI-initiate | the mechanisms; what works, what not yet; safeguards | components, formats, file names | 12 |
| ELI-Architect | the components and their flows, the numbers that constrain, the trade-off | code, function names | 15 |

A node label is **8 words at most**; one lead sentence above a figure, one short paragraph below
at most. Over budget: merge, move down a level, or split into two figures. A level never shows
less than the one above it.

## 4. The visual grammar

A **shape says what sort of thing** a node is (`data-node`); a **colour says who acts, or which
path** (`data-tone`). Both mean the same at every level of a page.

| Kind | Shape | Is |
|---|---|---|
| `actor` | a round badge with a pictogram | who acts: a person, a part of the system |
| `action` | a card | something done, a step |
| `question` | a hexagon | a choice that opens paths |
| `store` | a cylinder | what is kept: a catalogue, a memory, a file |
| `result` | a filled pill | what the reader gets in the end |
| `note` | a dashed card | an aside, a safeguard, a limit |

| Tone | Means |
|---|---|
| `you` | the reader |
| `sys` | the system the figure is about |
| `key` | a second actor, or the slow or costly path |
| `ok` | an outcome that is good or confirmed |
| `muted` | the outside, or an aside (a `note`) |

- **The figure is its own legend**: labels on nodes and arrows, never a key box; a path's colour
  is named on its answer chip ("Yes: known recipe").
- **Colour never carries a distinction alone**, and keeps its role at every level; one pictogram
  per meaning.
- **ELI-lambda names no component**: it says what the reader lives ("you type").
- Soft fills and rounded shapes, but **never decorative**: what carries no distinction goes.

## 5. The text

**Write in the reader's language**, the page and the reply that hands it over: a request in
French gets a French page and a French reply, though this skill is written in English.
Every label reads **on its own** ("The server builds the recipe", not "build"). An uncommon word
or abbreviation is defined at its first appearance in each level:
`<span class="term" tabindex="0" data-def="the definition">word</span>`. Technical words stay as
the code writes them; numbers carry their unit and range ("2 to 7 s"); no bare ticket or file
name above ELI-Architect.

## 6. Build it

The page is born at its final place and changed there with `Write` or `Edit`: the document check
answers those two tools only, on that path.

1. `cp ${CLAUDE_SKILL_DIR}/template.html docs/<yyyy-mm-dd>-<subject>.html`.
2. In one message, read the copy and `${CLAUDE_SKILL_DIR}/forms.html` (every form and shape); not
   the template as well.
3. With `Edit`, in one message: set `<html lang>`, replace every sample and the level selector's
   labels, take each figure's markup from `forms.html`. In a `map`, a link sits in the grid cell
   between its source and its target.

| Element | Carries |
|---|---|
| the root of a figure | `<figure data-figure="chain|branch|cycle|lanes|map">` |
| a node | `data-node="<kind>"`; `data-tone` on it or on its path |
| a level panel | `data-eli="lambda|initiate|architect"`, `id="eli-<level>"`; `data-open` on the one asked for |
| the TL;DR | `data-tldr`, above the level selector: one to three sentences enough alone |

ELI-lambda and ELI-initiate always; ELI-Architect when asked or when the subject has components.
Text lives in HTML laid out by grid or flex, **never SVG `<text>`**; SVG draws pictograms only.
The CSS between `/* eli-figures:start */` and `/* eli-figures:end */` is shared: never edit it
in a page. Nothing loads from the network.

## 7. The render loop

```bash
uv run ${CLAUDE_SKILL_DIR}/render.py PAGE --out <scratch folder>
```

uv installs Playwright for this script alone; where it is installed, `python3` does the same. It
captures every level at 1400x900 light and dark, 390x844, and a term shown, and prints one line
per defect (overflow, cut or overlapping text, text under 14 px or under WCAG AA contrast, more
than 15 nodes, an unknown form or kind, SVG text, an arrow reaching no node). Exit 0: no defect;
1: defects; 3: cannot render (it says what to install).

Open, in one message, the `*-1400-light.png` of each level at every pass, and every capture at
the last. Check: nodes that touch or crowd, cut labels, arrows leaving and reaching the right
node, the eye landing on the message first, labels readable alone; dark colours still distinct;
the phone reading top to bottom; the term's definition whole on screen. **Two passes at least**,
until exit 0 and nothing left to fix.

## 8. Hand it over

The page goes under `docs/<yyyy-mm-dd>-<subject>.html`. The reply holds the TL;DR, the link at
the level asked (`...html#eli-lambda`) and the level line; the figure stays in the page. If
docpin is installed, its `docpin:annotatable-documents` skill says how to give the link and wait
for notes.

**As a subagent**: if the ELI levels are not in your instructions, read
`${CLAUDE_SKILL_DIR}/../../output-styles/eli.md` first; start no background command meant to
report back (docpin's `annotate wait`): it dies with you; report the page's path, its link, the
TL;DR and what the hooks said, word for word.

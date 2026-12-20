---
name: documents
description: Give a document that explains or reports (spec, design note, report, comparison, procedure, review) the ELI form — an ELI-lambda surface whose every element opens on click into an ELI-initiate zoom, each zoom leading down to ELI-Architect, with occasional ELI-Tech inserts. Use it for every HTML document meant for a human reader, starting from the template next to this file.
---

# ELI documents

The levels and the writing rules live in the `eli` output style; figures, in the `eli:figures`
skill. This skill says how a **document** carries them. If docpin is installed, its
`docpin:annotatable-documents` skill gives where to write, how to hand over the link and wait for
notes: follow both.

## The model

| Floor | Level | Holds | Reached by |
|---|---|---|---|
| surface | ELI-lambda | the promise title; the TL;DR; one figure of 3 to 5 steps, each a title and a sentence with no jargon | the page |
| zoom | ELI-initiate | the mechanism, drawn; what works, what not yet; each new word defined | a click on an element |
| descent | ELI-Architect | the components and their flows; the number that constrains; options and trade-off (a table) | "Under the hood", in **every** zoom |
| insert | ELI-Tech | path, signature, command, short excerpt, edge case | ⚙, only where a precise point calls for it |

**The surface fits one screen: 900 px high at 1400x900, 300 words** — the check warns above 300.
What does not fit goes down into a zoom. The way to open the levels takes one line; a state mark
only where it differs; a level named once, quietly.

## Start from the template

The document is born at its final place and changed there with `Write` or `Edit`: the check
answers those two tools only, on that path. Check every fact first, all the reads in one message.

1. `cp ${CLAUDE_SKILL_DIR}/template.html docs/<yyyy-mm-dd>-<subject>.html`.
2. In one message, read the copy, and `${CLAUDE_SKILL_DIR}/../figures/forms.html` if a zoom needs
   another form; not the template as well.
3. With `Edit`, in one message, replace **every** sample, set `<html lang>` and translate the
   labels ("Click a step for its detail", "Under the hood", "Close").

| To | Do |
|---|---|
| have fewer steps | remove the node, its `.f-to` arrow and its `<dialog>` |
| a subject that is not a loop | set `data-figure="chain"`, remove the `.f-cycle` wrapper, its `.f-back` and the `z-loop` zoom |
| nothing done to show | remove `.proof` and the `z-done` zoom |
| another figure in a zoom | take its markup from `forms.html` |
| one more ELI-Tech insert | copy a `details.tech` into its descent, with a new `id` |

## The convention

| Element | Carries |
|---|---|
| the surface's `<main>` | `data-eli="lambda"` |
| each clickable element | `data-zoom="z-…"`, `role="button"`, `tabindex="0"`: opens the zoom with that `id` |
| each `<dialog class="zoom">` | `data-eli="initiate"`, `id="z-…"`, `data-tone` of its step |
| a `<details class="descent">` in **every** zoom | `data-eli="architect"`, `id="a-…"` |
| a `<details class="tech">` inside a descent | `data-eli="tech"`, `id="t-…"` |
| a figure | `data-figure`, its nodes `data-node` and `data-tone` (`eli:figures` grammar) |
| a term | `class="term" tabindex="0" data-def="…"` (an `<abbr title>` counts too) |

`id`s are unique: docpin anchors a note on the nearest one. A link ending in `#a-2` opens zoom 2
and its descent: give that in the terminal to point at a level.

## The TL;DR, and the decisions

The surface opens on a **TL;DR** (`data-tldr`): one to three whole sentences, written last, enough
for whoever stops there. A document that asks for decisions says in it how many and what applies
without an answer, then states each in a table that reads on its own: the choice and the problem
it settles (in whole sentences), the recommended option, the other choice and its cost, how the
outcome will show. Under it, one bold sentence: what applies without an answer. Flags and file
names go down into the descent.

## Pictures and words

An idea is **drawn first** — a concept (`map`), a mechanism (`chain`, `branch`), a flow between
actors (`lanes`), a use case (`chain`); a comparison is a table, a number that matters a tile
(`.target`). Prose keeps what does not draw. A two-node diagram is a regression. An abbreviation
or an uncommon word is a term at its first appearance; the check lists those nothing defines.

**Traps**: zooms open with `dlg.show()`, never `showModal()`, whose top layer would hide docpin's
note bubble. Text lives in HTML, never SVG `<text>`. A note pinned in a closed `<details>` shows
on its visible ancestor.

## Before handing over the link

1. The `eli-document` check stayed silent, or the page carries
   `<!-- eli: exemption — reason -->` in its first five lines (a transcript, raw data).
2. Render it — `uv run ${CLAUDE_SKILL_DIR}/../figures/render.py PAGE --out <scratch folder>`
   (`python3` where Playwright is installed) — until exit 0, and **look at** every PNG, those of
   a pass in one message.
3. In the reply: the link, and one line on what to look at first.

**As a subagent**: if the ELI levels are not in your instructions, read
`${CLAUDE_SKILL_DIR}/../../output-styles/eli.md` first; start no background command meant to
report back (docpin's `annotate wait`): it dies with you; report the path, the link at the level
asked, the TL;DR and what the hooks said, word for word.

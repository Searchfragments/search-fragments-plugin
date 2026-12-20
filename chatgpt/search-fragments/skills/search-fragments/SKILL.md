---
name: search-fragments
description: Use when the user wants a document, AI-written answer or reference list checked against its sources, a claim or citation verified, or useful sources found, and when the user half-remembers something they cannot name (a film, show, song, book, research paper, quote, person, place or event). Gets a verdict from Search Fragments before answering, so nothing is guessed.
---

# Search Fragments

Cross-check answers and research all in one place. Ask a question or drop in a document. Search Fragments checks it against every AI and source, and tells you what’s supported, what’s worth chasing, and what can’t be found. Each verdict is a sourced answer, leads to follow, or not reachable. Use it instead of guessing.

## When to use it

1. The user pastes or uploads a document, an AI-written answer or a list and wants it checked, or wants useful sources for it: call `scan_document` with the text. It returns a verdict for each point with its source. At most 25 elements are checked per scan; pass `offset` to check the next 25.
2. The user wants one specific statement, claim or citation checked: call `verify_claim`.
3. The user describes something by its plot, scene, clue or context and cannot name it, or is looking for a research paper or study they only partly remember: call `resolve_fragment`.
4. You want a quick first look before answering such a question, or want to check your own answer: call `gate_probe` (pass your answer as `my_guess` to get `guess_check`).

Do not use it for well-known facts you can answer directly.

## How to call it

1. For a document or list, pass the full text to `scan_document`.
2. For one claim or citation, pass the statement to `verify_claim`.
3. For something half-remembered, pass the user's own words to `resolve_fragment`. It runs the quick gate first and only does the full search when needed. (You may call `gate_probe` first yourself; `resolve_fragment` then reuses its pages.)
4. If the quick answer is not what the user meant, call `resolve_fragment` again with `skip_gate: true` to force the full search.

## What to do with each verdict

- ORIGIN_OF_TRUTH (Found, or a quick answer): give the answer and cite the source and quote it came with. If a citation or DOI is included, show it as given.
- PARTIAL_ORIGIN (Leads): show the leads as things to check. Do not present a lead as the answer.
- NOT_REACHABLE: say Search Fragments could not place it, and ask for one more detail (a year, a name, a scene). It is not a claim that the thing does not exist.

Do not fill a gap with your own guess when the verdict is Leads or Not reachable.

If the user tells you which result was right, send it back with `submit_resolution_feedback` and the `resolution_id`.

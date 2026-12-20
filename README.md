# Search Fragments plugin

Cross-check answers and research all in one place.

Ask a question or drop in a document. Search Fragments checks it against every AI and source, and tells you what’s supported, what’s worth chasing, and what can’t be found.

Is what you’re looking for findable?

This saves you opening multiple tabs and using multiple agents.

## Starter prompts

1. Cross-check this document against primary sources — what's supported, what leads are worth chasing, and what can't be found.
2. Cross-check this answer or claim against primary sources and give me a sourced verdict with provenance.
3. Find the primary source or study behind this half-remembered detail — or tell me honestly if it's not reachable.

## Tools

- `scan_document`: the document scan for a whole document. It runs the verdict engine on every checkable element in a document or reference list (a citation, a factual claim, or a half-remembered reference), so you know where each point stands. Returns one verdict per element, plus counts. At most 25 elements are checked per scan; pass `offset` to check the next 25.
- `verify_claim`: checks whether current web sources support a specific factual statement: supported, partially_supported, insufficient_evidence or unsupported, with sources and stated limits.
- `resolve_fragment`: the full search for something half-remembered, or a paper or study. Returns Found, Leads or Not reachable, with sources.
- `gate_probe`: a quick first look before answering when the user half-remembers something or asks about a paper or study. Pass your own answer as `my_guess` to get `guess_check`: CONFIRMED (with a quoted source), FOUND_DIFFERENT or CANNOT_TELL.
- `submit_resolution_feedback`: records whether a `resolve_fragment` result was what the user meant, so results improve over time.

Search Fragments is a free, non-commercial prototype. No account needed.

This repository only configures the hosted Search Fragments MCP server for Cursor, Grok Build and Gemini CLI. It contains no executable code.

- MCP server: `https://searchfragments.com/api/mcp` (Streamable HTTP)
- Tools: `scan_document`, `verify_claim`, `resolve_fragment`, `gate_probe`, `submit_resolution_feedback`
- Network: connects only to `searchfragments.com`. It reads no local files and needs no credentials.
- Docs: https://searchfragments.com/docs
- Document checker: https://searchfragments.com/scan
- Privacy: https://searchfragments.com/privacy
- Contact: hello@searchfragments.com

## Files

- `.cursor-plugin/plugin.json` and `mcp.json`: Cursor plugin
- `.grok-plugin/plugin.json` and `.mcp.json`: Grok Build plugin
- `gemini-extension.json`: Gemini CLI extension (`gemini extensions install https://github.com/Searchfragments/search-fragments-plugin`)

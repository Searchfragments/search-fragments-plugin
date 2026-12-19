# Search Fragments plugin

One API. Every AI checked. A verdict you can ship.

Search Fragments is the verdict engine for AI agents and the people who use them. Ask a question, check a fact, describe something you half-remember, or bring a whole document. Search Fragments checks it against every AI and source and returns a verdict: a sourced answer (supported, or Found), leads to follow, or not reachable. Not reachable says the search reached nothing; it is not a claim that the thing cannot be found.

## Tools

- `scan_document`: the document scan for a whole document. It runs the verdict engine on every checkable element in a document or reference list (a citation, a factual claim, or a half-remembered reference), so you know where each point stands. Returns one verdict per element, plus counts. At most 25 elements are checked per scan; pass `offset` to check the next 25.
- `gate_probe`: a quick first look before answering when the user half-remembers something or asks about a paper or study. Pass your own answer as `my_guess` to get `guess_check`: CONFIRMED (with a quoted source), FOUND_DIFFERENT or CANNOT_TELL.
- `resolve_fragment`: the full search for something half-remembered, or a paper or study. Returns Found, Leads or Not reachable, with sources.
- `verify_claim`: checks whether current web sources support a specific factual statement: supported, partially_supported, insufficient_evidence or unsupported, with sources and stated limits.
- `submit_resolution_feedback`: records whether a `resolve_fragment` result was what the user meant, so results improve over time.

Search Fragments is a free, non-commercial prototype. No account needed.

This repository only configures the hosted Search Fragments MCP server for Cursor, Grok Build and Gemini CLI. It contains no executable code.

- MCP server: `https://searchfragments.com/api/mcp` (Streamable HTTP)
- Tools: `scan_document`, `gate_probe`, `resolve_fragment`, `verify_claim`, `submit_resolution_feedback`
- Network: connects only to `searchfragments.com`. It reads no local files and needs no credentials.
- Docs: https://searchfragments.com/docs
- Document checker: https://searchfragments.com/scan
- Privacy: https://searchfragments.com/privacy

## Files

- `.cursor-plugin/plugin.json` and `mcp.json`: Cursor plugin
- `.grok-plugin/plugin.json` and `.mcp.json`: Grok Build plugin
- `gemini-extension.json`: Gemini CLI extension (`gemini extensions install https://github.com/Searchfragments/search-fragments-plugin`)

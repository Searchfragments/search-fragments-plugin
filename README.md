# Search Fragments plugin

Know if it can be found before you spend the effort. When a user half-remembers a film, song, book or game, or asks about a paper or study (which paper showed it, was it retracted or replicated, what the reviewers said), your agent calls `gate_probe` before answering and passes its own guess as `my_guess`. Search Fragments returns `guess_check`: CONFIRMED (with a quoted source to cite), FOUND_DIFFERENT, or CANNOT_TELL. `resolve_fragment` is the full search: Found, Leads or Not reachable.

Search Fragments is a free, non-commercial prototype. No account needed.

This repository only configures the hosted Search Fragments MCP server for Cursor, Grok Build and Gemini CLI. It contains no executable code.

- MCP server: `https://searchfragments.com/api/mcp` (Streamable HTTP)
- Tools: `gate_probe` (check before answering; optional `my_guess`), `resolve_fragment`, `verify_claim`, `submit_resolution_feedback`
- Network: connects only to `searchfragments.com`. It reads no local files and needs no credentials.
- Docs: https://searchfragments.com/docs
- Privacy: https://searchfragments.com/privacy

## Files

- `.cursor-plugin/plugin.json` and `mcp.json`: Cursor plugin
- `.grok-plugin/plugin.json` and `.mcp.json`: Grok Build plugin
- `gemini-extension.json`: Gemini CLI extension (`gemini extensions install https://github.com/Searchfragments/search-fragments-plugin`)

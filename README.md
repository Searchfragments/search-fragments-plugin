# Search Fragments plugin

Know if it can be found before you spend the effort, and fix what your AI answered. When a user half-remembers a film, song, book or game, or asks about a paper or study, your agent calls `gate_probe` and passes its own answer as `my_guess` (add the year and maker it believes). Search Fragments returns `guess_check`: CONFIRMED (with a quoted source), FOUND_DIFFERENT or CANNOT_TELL, with each detail confirmed or corrected and a note when the user meant another version; `answer_card`, one complete record of the answer (title, year, maker, journal, DOI, registry ID, retraction flag, each field with its source); and `sf_adds`, one line on what it added. It also checks citations. `resolve_fragment` is the full search: Found, Leads or Not reachable.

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

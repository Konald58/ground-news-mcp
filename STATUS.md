---
status: complete
---

# ground-news-mcp

## What it is

MCP server that exposes Ground News media-bias and coverage data as tools for any MCP client (Claude Code, Claude Desktop, Cursor, VS Code, Codex, ...). Instead of scraping rendered HTML, it fetches and parses the React Server Components (RSC) payload Next.js streams alongside every Ground News page — the field names come from the backend data model, so they're stable across normal deploys. 8 tools: story bias breakdown, topic browsing, keyword-to-slug search, missing-perspectives surfacing, content bias check, source filtering by lean, and settings get/update. Repo: github.com/Konald58/ground-news-mcp.

## Where it stands

**2026-10-09** — Public since today (github.com/Konald58/ground-news-mcp), v0.3.0 tagged, `main` holds everything, CI green. 55 tests pass offline, ruff and bandit clean. Wording and install docs are client-neutral (Claude Code, Claude Desktop, Cursor, Windsurf, VS Code, Codex). `mcp` is pinned `<2` because 2.x renamed `FastMCP`; the 2.x migration is open. Live check the same day: `get_topic_stories('ai')` and `get_story_bias` both work and the UTF-8 fix holds (Korean outlet name intact).

**2026-10-11** — Migrated to mcp 2.3.0 on branch `fix/mcp-2` (`FastMCP` -> `MCPServer`, pin now `mcp>=2.3,<3`); 55 tests, ruff and bandit clean, stdio list_tools and a tool call verified. Merged to `main` and pushed the same day (`d8cec18`), CI green. The portfolio card is already on the website's `main`.

Done this session (2026-10-09), from the previous Next up list:
- Source-count mismatch explained and fixed: `sourceCount` is every outlet, `biasSourceCount` only rated ones. `BiasBreakdown` now has `total_sources` (all), `rated_sources` and `unrated_count`; `StoryResult` has `rated_source_count`. Unrated outlets stay in `sources` as `Unknown`.
- User-Agent version read from package metadata; `pyproject.toml` aligned (it still said 0.1.0 after the 0.2.0 changelog entry).
- Non-Latin outlet regression test over the existing fixture (no new fixture needed).
- README: live demo with real output, two-count explanation, test count, install wording, Blindspot line reworded.
- Server docstring tool names corrected.

Earlier context: the RSC approach and the landscape check are in `docs/decisions.md` and the git log. Ground News has no official API or MCP; this is the only MCP returning the bias breakdown. It is a personal-use tool: rate-limited, cached, and not hosted as a service.

As of 2026-12-23: Marked complete (Kon). Public and working; reopen if Ground News changes its page format.

## Next up

- Optional: run API Anything once against the Ground News search page to find a real search request; `search_stories` still maps keywords to interest slugs.

## Open questions

- Timeline for the eventual Next.js RSC chunk-format migration risk (~1–2 year estimated half-life) — no action needed yet, just a known future maintenance trigger.

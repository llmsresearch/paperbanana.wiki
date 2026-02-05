# Changelog

All notable changes to PaperBanana are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.1.1] - 2026-02-04

### Added
- `server.json` for Official MCP Registry publishing
- MCP name validation comment to README for PyPI package verification
- Published to [Official MCP Registry](https://registry.modelcontextprotocol.io)
- Submitted to [mcp.so](https://mcp.so) community directory

## [0.1.0] - 2026-02-04

### Added
- Published to [PyPI](https://pypi.org/project/paperbanana/) as `paperbanana`
- `pip install paperbanana` provides CLI (`generate`, `plot`, `evaluate`, `setup`)
- `pip install paperbanana[mcp]` adds MCP server support (`paperbanana-mcp` entry point)
- `uvx --from "paperbanana[mcp]" paperbanana-mcp` runs the MCP server without local install
- 3 Claude Code skills in `.claude/skills/` (`/generate-diagram`, `/generate-plot`, `/evaluate-diagram`)
- MCP Server section in README with `uvx` configs for Claude Code and Cursor
- `mcp_server/README.md` with standalone MCP documentation
- `[project.urls]` in pyproject.toml (Homepage, Repository, Issues)
- Wheel includes `mcp_server/`, `prompts/`, `data/`, `configs/` directories
- CI workflow updated to lint `mcp_server/`

### Initial Implementation (pre-release)
- 5-agent pipeline (Retriever, Planner, Stylist, Visualizer, Critic)
- CLI with `generate`, `plot`, `evaluate`, and `setup` commands
- Python API via `PaperBananaPipeline`
- Google Gemini provider for VLM and image generation
- MCP server for IDE integration
- 13 curated reference examples across 4 categories
- VLM-as-a-Judge evaluation system with 4-dimension scoring
- NeurIPS-style aesthetic guidelines
- Test suite (34 tests)
- CI workflow via GitHub Actions
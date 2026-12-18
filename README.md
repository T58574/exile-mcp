# Exile MCP

Path of Exile intelligence suite and Model Context Protocol (MCP) server written in Python. Exposes live economy pricing (`poe.ninja`), Path of Building (PoB) build decoding, wiki lookups, GGG API queries, and `Client.txt` log monitoring through both MCP tools and a FastAPI HTTP layer.

## Components

- `mcp_servers_poe_intel/`: MCP server configuration, data models, and Path of Building evaluation engine (`pob_engine.py`).
- `poe_intel/clients/`: Integrations for `poe.ninja`, Path of Exile Wiki, GGG API, and PoB build code decoding (`pob_decoder.py`).
- `poe_intel/feeds/`: Economy feed aggregation and pricing lookups.
- `poe_intel/monitor/`: Real-time `Client.txt` log watcher and event handlers.
- `poe_intel/knowledge/` & `poe_intel/research/`: Structured reference notes for build archetypes, league mechanics, and API formats.
- `poe_intel_api.py`: FastAPI entrypoint exposing HTTP endpoints alongside the MCP toolset (`poe_intel/tools.py`).

## Quick Start

Requires Python `3.10+`.

```bash
git clone https://github.com/T58574/exile-mcp.git
cd exile-mcp

python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install fastapi uvicorn httpx pydantic mcp

# Start HTTP API
uvicorn poe_intel_api:app --reload
```

## License

MIT. See [LICENSE](LICENSE).

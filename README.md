# CagePixel — Public Puzzle Data

Open data from [CagePixel](https://cagepixel.com): verified daily Killer Sudoku, Nonogram and Jigsaw Sudoku puzzles, published so that tools, researchers and AI assistants can use the same puzzles people play on the site.

Every puzzle in this repository has been checked by an independent solver before publication: it has exactly one solution, and that solution is reachable by human-style logical steps.

## Contents

- `manifest.json` — index of the published daily puzzle files (game, date, difficulty, file path on cagepixel.com).
- Daily puzzle files themselves are served from the site under `https://cagepixel.com/data/{game}/{date}.json` and mirrored here in bulk releases.

## Tools

The same data is callable through the free CagePixel MCP endpoint (`https://cagepixel-mcp.pages.dev/mcp`): `get_daily_puzzle`, `get_practice_puzzle`, `cage_combinations`, `explain_technique`. See https://cagepixel.com/api/ for details.

## License

Data in this repository is published under CC BY 4.0. Attribution: "CagePixel (cagepixel.com)".

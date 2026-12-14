# torrent_match

A Python library and CLI for identifying movies and TV shows from torrent names, file listings, and `.torrent` files using multi-parser weighted consensus, TMDB validation, and optional LLM fallback.

## Features

- **Multi-Parser Consensus**: Runs GuessIt, PTN, ReBulk, and Regex parsers together and computes title confidence from weighted parser agreement.
- **Automatic LLM Fallback**: Invokes an OpenAI-compatible LLM parser (OpenRouter or OpenAI) when consensus confidence is `LOW` or `VERY_LOW`.
- **Parser Selection**: Restrict matching to a chosen subset of parsers (e.g. `guessit`, `ptn`).
- **Hierarchical Media Type Detection**: Classifies torrents as `movie`, `tv_episode`, `tv_season`, `tv_multi_season`, `tv_show`, or `unknown` using name patterns, file structure analysis, and TMDB dual-type validation.
- **TMDB Validation and Enrichment**: Recovers IMDB/TMDB IDs and canonical titles with `redislite` caching, plus optional offline-capable rich metadata (genres, ratings, cast, crew, posters) via the local `tmdb` library.
- **Episode Extraction**: Extracts individual episodes and season summaries from multi-file TV torrents when file sizes are provided.
- **Direct `.torrent` Parsing**: Decodes bencoded `.torrent` files with no external dependencies to extract the display name and file layout.
- **Batch and Dataset Pipeline**: Parallel batch matching, dataset processing, accuracy analysis, and ensemble evaluation tools.

## Installation

Requires Python 3.8+.

### Editable install (recommended)

```bash
cd torrent_match
pip install -e .
```

This installs the `torrent_match` and `torrent_detector` packages and registers the `torrent-match` CLI entry point (also runnable as `python -m torrent_match`).

### Dependencies only

```bash
pip install -r requirements.txt
```

For development and running unit tests:

```bash
pip install -e ".[dev]"
```

Note: TMDB validation and enrichment require a `TMDB_API_KEY` and the local `tmdb` library.

## Quick Start

### Python API

```python
from torrent_match import match, match_batch, match_torrent_file, TorrentMatcher

# Single torrent name
result = match("The.Matrix.1999.1080p.BluRay.x264")
print(f"{result.title} ({result.year}) - {result.imdb_id}")

# Batch matching
results = match_batch([
    "Inception.2010.1080p",
    "Breaking.Bad.S05E14.720p",
])

# From a .torrent file
torrent_result = match_torrent_file("/path/to/file.torrent")
print(f"{torrent_result.title} ({torrent_result.year}) - {torrent_result.media_type.value}")

# Restrict to specific parsers
result = match("Movie.2023.1080p", parsers=["guessit", "ptn"])

# Full control with TorrentMatcher
matcher = TorrentMatcher(enable_enricher=True, use_llm_fallback=True)
detailed = matcher.match("Interstellar.2014", detail=True)
```

For lower-level access, instantiate `TorrentContentDetector` directly from `torrent_detector`:

```python
from torrent_detector import TorrentContentDetector

detector = TorrentContentDetector(tmdb_api_key="your_api_key")
result = detector.identify("Breaking.Bad.S05E14.720p.HDTV.x264-KILLERS")
print(result.to_dict())
print(result.to_dict(detail=True))
```

See `examples/simple_match.py` for more runnable examples.

### Command Line Interface

```bash
# Identify a single torrent name
torrent-match identify "The.Matrix.1999.1080p.BluRay.x264"

# Identify from a .torrent file with detailed JSON output
torrent-match identify --torrent-file /path/to/file.torrent --detail

# Use specific parsers
torrent-match identify "Movie.2023" --parsers "guessit,ptn" --json

# Batch process names from a text file (one per line)
torrent-match batch torrents.txt --output results.json --workers 10

# Process and analyze a dataset
torrent-match process-dataset dataset.json --output /tmp/torrent_match/processed.json --limit 1000
torrent-match analyze /tmp/torrent_match/processed.json --output /tmp/torrent_match/analysis.json
```

## Configuration

`TorrentMatcher` and the CLI read these environment variables automatically:

| Variable | Description |
|---|---|
| `TMDB_API_KEY` | TMDB API key for validation, IMDB ID recovery, and enrichment |
| `LLM_API_KEY` | API key for the LLM fallback parser (OpenRouter or OpenAI) |
| `LLM_API_ENDPOINT` | OpenAI-compatible API endpoint (default: `https://api.openai.com/v1`) |
| `LLM_MODEL` | Model identifier for the LLM parser |
| `USE_LLM_FALLBACK` | Enable automatic LLM fallback (`1`, `true`, `yes`, `on`) |
| `VERBOSE` | Enable verbose debug output (`1`, `true`, `yes`, `on`) |

See `.env.example` for a template.

## Parser Architecture

All enabled non-LLM parsers run on each torrent name and vote on the title using fixed trust weights:

| Parser | Weight | Role |
|---|---|---|
| `guessit` | `1.0` | Primary parser for title and metadata extraction |
| `ptn` | `0.85` | Secondary parser (`parse-torrent-title`) |
| `rebulk` | `0.6` | Pattern-based parser |
| `llm` | `0.5` | Fallback parser invoked on `LOW` / `VERY_LOW` consensus confidence |
| `regex` | `0.15` | Basic regex fallback |

Confidence is calculated strictly from weighted inter-parser agreement on the normalized title (individual parser self-reported confidence is ignored). When TMDB validation succeeds, the canonical TMDB title is kept while retaining the consensus confidence score.

## Project Structure

```
torrent_match/
├── torrent_match/                 # Public high-level API and CLI
│   ├── __init__.py                # Package exports
│   ├── __main__.py                # `python -m torrent_match` entry point
│   ├── match.py                   # TorrentMatcher and convenience functions
│   ├── cli.py                     # `torrent-match` CLI commands
│   └── torrent_file_parser.py     # Bencode .torrent file parser
├── torrent_detector/              # Core detection engine
│   ├── detector.py                # TorrentContentDetector & ParallelDetector
│   ├── models.py                  # MediaType, ConfidenceLevel, MediaIdentification, DatasetSample
│   ├── preprocessor.py            # Name normalization and pattern detection
│   ├── title_confidence.py        # Weighted consensus voting and confidence bucketing
│   ├── file_structure_detector.py # File/folder layout analysis
│   ├── episode_extractor.py       # TV episode extraction from file lists
│   ├── tmdb_validator.py          # TMDB validation with redislite cache
│   ├── tmdb_enricher.py           # Rich metadata enrichment via local tmdb cache
│   ├── verbose.py                 # Verbose logging helpers
│   └── parsers/                   # GuessIt, PTN, ReBulk, Regex, and LLM parsers
├── scripts/                       # Dataset processing and evaluation scripts
│   ├── process_dataset.py
│   ├── analyse_dataset.py
│   └── test.py
├── analysis/                      # Ensemble and per-detector performance analysis
├── generate_dataset/              # Dataset sampling and peer statistics utilities
├── examples/                      # Library usage examples
├── tests/                         # Pytest unit tests
├── pyproject.toml
├── requirements.txt
└── USAGE.md
```

## Testing

Run unit tests with `pytest`:

```bash
pytest
```

Run the dataset evaluation suite:

```bash
torrent-match test --dataset dataset.json --limit 100
# or
python scripts/test.py --limit 100
```

## Documentation

- **README.md** (this file) — Overview, installation, and quick start
- **USAGE.md** — Detailed CLI, Python API, configuration, and troubleshooting reference
- **dataset.md** — Dataset JSON schema specification

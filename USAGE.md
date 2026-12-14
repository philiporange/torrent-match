# torrent_match Usage Guide

Practical reference for the `torrent-match` CLI, `torrent_match` and `torrent_detector` Python APIs, environment configuration, dataset scripts, and troubleshooting.

## Table of Contents

- [CLI Reference](#cli-reference)
- [Python Library API](#python-library-api)
- [Parsing `.torrent` Files](#parsing-torrent-files)
- [Output Modes & Data Models](#output-modes--data-models)
- [Media Types & Confidence Scoring](#media-types--confidence-scoring)
- [Parser Selection & LLM Fallback](#parser-selection--llm-fallback)
- [TMDB Validation & Enrichment](#tmdb-validation--enrichment)
- [Environment Variables](#environment-variables)
- [Dataset & Analysis Scripts](#dataset--analysis-scripts)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)

## CLI Reference

Invoke via the installed `torrent-match` command or `python -m torrent_match`.

Global flags must be passed **before** the subcommand:

```bash
torrent-match --version
torrent-match -v identify "The.Matrix.1999.1080p"
```

Global options:
- `--version` — Print CLI version (`0.1.0`) and exit
- `-v`, `--verbose` — Enable verbose diagnostic logging

### `identify` — Identify a single torrent

```bash
torrent-match identify "The.Matrix.1999.1080p.BluRay.x264"
torrent-match identify "Breaking.Bad.S01" --files ep1.mkv ep2.mkv --detail
torrent-match identify --torrent-file /path/to/file.torrent --json
torrent-match identify "Movie.2023" --parsers "guessit,ptn" --enricher
```

Arguments and options:
- `name` — Torrent name to identify (optional; ignored when `--torrent-file` is set)
- `--torrent-file PATH` — Decode and match a `.torrent` file directly
- `--files FILE [FILE ...]` — Optional file paths associated with the torrent (ignored when `--torrent-file` is set)
- `--detail` — Include detailed metadata and print output as JSON
- `--json` — Print output as JSON
- `--enricher` — Enable TMDB enricher for additional metadata (requires `TMDB_API_KEY`)
- `--parsers LIST` — Comma-separated parser names (`guessit`, `ptn`, `rebulk`, `regex`, `llm`)

### `batch` — Process a list of torrent names

Reads one torrent name per line from a text file and writes a JSON array of `{"input": ..., "output": ...}` objects.

```bash
torrent-match batch torrents.txt --output results.json --workers 10
torrent-match batch torrents.txt --parsers "guessit,ptn" --detail
```

Arguments and options:
- `input` — Path to text file with one torrent name per line
- `-o`, `--output PATH` — Output JSON file path (default: stdout)
- `--detail` — Include detailed metadata in each result
- `--workers N` — Parallel worker threads (default: `5`)
- `--enricher` — Enable TMDB enricher
- `--parsers LIST` — Comma-separated parser names

### `process-dataset` — Process a JSON dataset

Processes a dataset JSON file (see `dataset.md`) into an `id`/`input`/`output` structure with periodic checkpoint saves.

```bash
torrent-match process-dataset dataset.json \
  --output /tmp/torrent_match/processed_dataset.json \
  --limit 1000 \
  --save-interval 100
```

Arguments and options:
- `dataset` — Path to input dataset JSON file
- `-o`, `--output PATH` — Output JSON file (default: `/tmp/torrent_match/processed_dataset.json`)
- `--limit N` — Limit number of samples processed
- `--save-interval N` — Save intermediate output every `N` samples (default: `1000`)
- `--enricher` — Request TMDB enricher

### `analyze` — Analyze processed dataset results

```bash
torrent-match analyze /tmp/torrent_match/processed_dataset.json \
  --output /tmp/torrent_match/analysis.json \
  --min-confidence 0.8
```

Arguments and options:
- `input` — Path to processed dataset JSON
- `-o`, `--output PATH` — Output analysis JSON (default: `/tmp/torrent_match/analysis.json`)
- `--min-confidence FLOAT` — Minimum confidence threshold for flagging discrepancies (default: `0.8`)

### `test` — Run dataset evaluation script

```bash
torrent-match test --dataset dataset.json --limit 100
```

Options:
- `--dataset PATH` — Path to dataset JSON (default: `dataset.json`)
- `--limit N` — Limit number of test samples

## Python Library API

### Convenience functions (`torrent_match`)

These use a shared default `TorrentMatcher` instance unless `parsers` is specified (in which case a new `TorrentMatcher` is created).

```python
from torrent_match import match, match_batch, match_from_sample, match_torrent_file

# Single match (returns MediaIdentification, or dict when detail=True)
result = match(
    "The.Matrix.1999.1080p.BluRay.x264",
    files=None,
    detail=False,
    parsers=None,
)

# Batch match (list of names or list of (name, files) tuples)
results = match_batch(
    ["Inception.2010.1080p", "Breaking.Bad.S05E14.720p"],
    max_workers=5,
    show_progress=True,
    detail=False,
    parsers=None,
)

# Match a DatasetSample
sample_result = match_from_sample(sample, detail=False, parsers=None)

# Match a .torrent file directly
torrent_result = match_torrent_file("/path/to/file.torrent", detail=False, parsers=None)
```

### `TorrentMatcher` (`torrent_match`)

High-level wrapper that reads defaults from environment variables (`TMDB_API_KEY`, `LLM_API_KEY`, `LLM_API_ENDPOINT`, `LLM_MODEL`, `USE_LLM_FALLBACK`, `VERBOSE`).

```python
from torrent_match import TorrentMatcher

matcher = TorrentMatcher(
    tmdb_api_key=None,           # Falls back to TMDB_API_KEY
    enable_enricher=False,
    use_llm_fallback=False,      # Also enabled if USE_LLM_FALLBACK is truthy
    llm_api_key=None,            # Falls back to LLM_API_KEY
    llm_api_endpoint=None,       # Falls back to LLM_API_ENDPOINT
    llm_model=None,              # Falls back to LLM_MODEL
    cache_db_path=None,          # Default: "/tmp/torrent_match_cache.db"
    enricher_cache_path=None,    # Default: "/tmp/torrent_match/tmdb.sqlite"
    verbose=False,
    parsers=None,                # Default: all non-LLM parsers (+ LLM if fallback enabled)
)
```

Methods:
- `match(torrent_name, files=None, detail=False) -> MediaIdentification | Dict[str, Any]`
- `match_torrent_file(torrent_file, detail=False) -> MediaIdentification | Dict[str, Any]`
- `match_batch(torrents, max_workers=5, show_progress=True, detail=False) -> List[MediaIdentification | Dict[str, Any]]`
- `match_from_sample(sample, detail=False) -> MediaIdentification | Dict[str, Any]`

`files` accepts either a list of file path strings or a list of dicts with `path` (or `name`) and `length` (or `size`) keys. Providing file sizes enables `FileStructureDetector` and TV `EpisodeExtractor`.

### `TorrentContentDetector` & `ParallelDetector` (`torrent_detector`)

Lower-level orchestrator with explicit configuration (does not read env vars automatically).

```python
from torrent_detector import TorrentContentDetector
from torrent_detector.detector import ParallelDetector

detector = TorrentContentDetector(
    tmdb_api_key=None,
    llm_api_key=None,
    llm_api_endpoint=None,
    llm_model=None,
    cache_db_path="/tmp/torrent_interpret.db",
    use_llm_fallback=False,
    enable_caching=True,
    enable_enricher=False,
    enricher_cache_path="/tmp/torrent_match/tmdb.sqlite",
    enricher_use_local_cache=True,
    enricher_min_popularity=10.0,
    parsers=None,
)
```

Methods:
- `identify(torrent_name, files=None) -> MediaIdentification`
- `identify_from_sample(sample) -> MediaIdentification`
- `identify_batch(torrents, max_workers=5, show_progress=True) -> List[MediaIdentification]`
- `process_dataset_samples(samples, max_workers=5, show_progress=True) -> List[Dict[str, Any]]`

`ParallelDetector` subclasses `TorrentContentDetector` with a configurable default `max_workers` (default `10`).

## Parsing `.torrent` Files

`torrent_match` includes a bencode decoder (`torrent_match.torrent_file_parser`) that extracts the declared display name and file layout (`path` and `length` entries) from single-file and multi-file `.torrent` files.

```python
from torrent_match import (
    match_torrent_file,
    parse_torrent_file,
    ParsedTorrent,
    TorrentFileParsingError,
)

try:
    parsed: ParsedTorrent = parse_torrent_file("/path/to/file.torrent")
    print(parsed.name)
    for entry in parsed.files:
        print(entry["path"], entry["length"])

    result = match_torrent_file("/path/to/file.torrent")
    print(result.title, result.media_type.value)
except TorrentFileParsingError as exc:
    print(f"Could not parse torrent file: {exc}")
```

## Output Modes & Data Models

### `MediaIdentification`

Fields and properties:
- `imdb_id`: `Optional[str]`
- `tmdb_id`: `Optional[int]`
- `title`: `str`
- `year`: `Optional[int]`
- `media_type`: `MediaType`
- `medium`: `str` (`"MOVIE"`, `"TV"`, or `"UNKNOWN"`)
- `season`: `Optional[int]` (may be a list when multiple seasons are parsed)
- `episode`: `Optional[int]` (may be a list for multi-episode releases)
- `confidence`: `ConfidenceLevel`
- `confidence_value`: `float` (`0.9`, `0.7`, `0.5`, or `0.3`)
- `parser_used`: `str`
- `tmdb_match`: `bool`
- `metadata`: `Dict[str, Any]`

### Simple vs. Detailed Dictionary Output

```python
simple = result.to_dict()          # detail=False (default)
detailed = result.to_dict(detail=True)
```

Simple output (`detail=False`):

```json
{
  "imdb_id": "tt0133093",
  "tmdb_id": 603,
  "title": "The Matrix",
  "year": 1999,
  "media_type": "movie",
  "medium": "MOVIE",
  "confidence": 0.9,
  "tmdb_match": true
}
```

For TV content (`medium == "TV"`), `season` and `episode` keys are also included at the top level.

Detailed output (`detail=True`) adds a `detail` object containing `parser_used`, `confidence_level`, and all entries from `result.metadata` (such as `consensus`, `title_confidence`, TMDB fields like `overview`/`genres`/`vote_average`/`runtime`, `episodes`/`episode_summary` for TV torrents with file sizes, and `llm_fallback`/`original_confidence` when fallback ran).

## Media Types & Confidence Scoring

### `MediaType` values

| Enum | Value | Description |
|---|---|---|
| `MediaType.MOVIE` | `"movie"` | Single movie |
| `MediaType.TV_EPISODE` | `"tv_episode"` | Single TV episode (e.g. `S01E05`) |
| `MediaType.TV_SEASON` | `"tv_season"` | Complete season pack |
| `MediaType.TV_MULTI_SEASON` | `"tv_multi_season"` | Multiple seasons or complete series |
| `MediaType.TV_SHOW` | `"tv_show"` | General TV content |
| `MediaType.UNKNOWN` | `"unknown"` | Unclassified |

### Confidence scoring

Title confidence is computed in `torrent_detector/title_confidence.py` from weighted parser agreement, top-tier parser coverage (parsers with weight `>= 0.8`), and parser diversity:

- Parser weights (`PARSER_TRUST`): `GuessIt` (`1.0`), `PTN` (`0.85`), `ReBulk` (`0.6`), `LLM` (`0.5`), `Regex` (`0.15`).
- Raw score bucketing (`bucket_confidence_level`):
  - `ConfidenceLevel.HIGH` (`0.9`): raw score `>= 0.85`
  - `ConfidenceLevel.MEDIUM` (`0.7`): raw score `>= 0.65`
  - `ConfidenceLevel.LOW` (`0.5`): raw score `>= 0.40`
  - `ConfidenceLevel.VERY_LOW` (`0.3`): raw score `< 0.40`

## Parser Selection & LLM Fallback

### Selecting specific parsers

Valid parser names are `guessit`, `ptn`, `rebulk`, `regex`, and `llm`.

```python
from torrent_match import match, TorrentMatcher

# Fast two-parser consensus
result = match("Inception.2010.1080p", parsers=["guessit", "ptn"])

# Configure at matcher level
matcher = TorrentMatcher(parsers=["guessit", "ptn", "rebulk"])
result = matcher.match("Breaking.Bad.S05E14.720p")
```

### Automatic LLM fallback

In `TorrentContentDetector.identify()`, all enabled non-LLM parsers run first to form a consensus. If the resulting `confidence` is `LOW` or `VERY_LOW` and `LLMParser` is present in the pipeline, the LLM parser is invoked as a fallback:

- If TMDB validation succeeds on the LLM result, the TMDB-validated result is returned.
- Otherwise, the LLM result is returned with `ConfidenceLevel.MEDIUM` and `tmdb_match=False`.
- In both cases, `parser_used` is `"LLM (fallback)"`, `metadata["llm_fallback"]` is `True`, and `metadata["original_confidence"]` stores the pre-fallback `level` and `score`.

Note: `LLMParser` is skipped during the primary non-LLM consensus loop and only runs during the fallback step, so pair `'llm'` with at least one non-LLM parser and enable `use_llm_fallback=True` (or `USE_LLM_FALLBACK=true`) with `LLM_API_KEY` set.

```python
from torrent_match import TorrentMatcher

matcher = TorrentMatcher(
    use_llm_fallback=True,
    llm_api_key="your_api_key",
    llm_api_endpoint="https://openrouter.ai/api/v1",
    llm_model="google/gemini-2.5-flash-latest",
)
result = matcher.match("ambiguous.torrent.name")
if result.metadata.get("llm_fallback"):
    print("Original:", result.metadata["original_confidence"])
```

## TMDB Validation & Enrichment

### Standard validation (`TMDBValidator`)

When `tmdb_api_key` (or `TMDB_API_KEY`) is provided, `TorrentContentDetector` initializes `TMDBValidator`, which validates parsed titles against TMDB, resolves `imdb_id` and `tmdb_id`, and caches lookups in a `redislite` database (`cache_db_path`). When TMDB matches, the canonical TMDB title is used in `result.title`.

### Rich metadata enrichment (`TMDBEnricher`)

Enable `enable_enricher=True` (with a valid `tmdb_api_key` and the local `tmdb` package installed) to populate extended metadata such as `overview`, `genres`, `runtime`, `vote_average`, `cast`, `crew`, `budget`, and `revenue` using a local SQLite cache (`enricher_cache_path`, default `/tmp/torrent_match/tmdb.sqlite`).

```python
from torrent_detector import TorrentContentDetector

detector = TorrentContentDetector(
    tmdb_api_key="your_api_key",
    enable_enricher=True,
    enricher_use_local_cache=True,
    enricher_min_popularity=10.0,
)
result = detector.identify("The.Dark.Knight.2008.1080p.BluRay.x264")
print(result.metadata.get("genres"))

# Download and cache poster image
poster_path = detector.tmdb_enricher.download_poster(result)
```

## Environment Variables

| Variable | Used by | Description |
|---|---|---|
| `TMDB_API_KEY` | `TorrentMatcher`, `TMDBEnricher`, `scripts/process_dataset.py`, `scripts/test.py` | TMDB API key |
| `LLM_API_KEY` | `TorrentMatcher`, `scripts/process_dataset.py`, `scripts/test.py` | OpenAI-compatible API key |
| `LLM_API_ENDPOINT` | `TorrentMatcher`, `scripts/process_dataset.py`, `scripts/test.py` | API base URL (default: `https://api.openai.com/v1`) |
| `LLM_MODEL` | `TorrentMatcher`, `scripts/process_dataset.py`, `scripts/test.py` | LLM model name |
| `USE_LLM_FALLBACK` | `TorrentMatcher`, `scripts/process_dataset.py` | Truthy (`1`, `true`, `yes`, `on`) enables LLM fallback |
| `VERBOSE` | `torrent_detector.verbose.init_from_env()` | Truthy (`1`, `true`, `yes`, `on`) enables verbose logs |

Note: Cache paths (`cache_db_path`, `enricher_cache_path`) are configured via constructor parameters or CLI flags (`--cache-db` in `scripts/process_dataset.py`), not environment variables.

## Dataset & Analysis Scripts

### Dataset processing (`scripts/process_dataset.py`)

```bash
python scripts/process_dataset.py \
  --dataset dataset.json \
  --output /tmp/torrent_match/comprehensive_dataset.json \
  --limit 1000 \
  --save-interval 100 \
  --cache-db /tmp/torrent_interpret_cache.db
```

### Dataset analysis (`scripts/analyse_dataset.py`)

```bash
python scripts/analyse_dataset.py \
  --input /tmp/torrent_match/comprehensive_dataset.json \
  --output /tmp/torrent_match/analysis_results.json \
  --min-confidence 0.8
```

Outputs summary counts, IMDB/type match rates, file structure stats, episode extraction stats, parser performance, confidence distribution, media type breakdown, and flagged discrepancies.

### Ensemble analysis (`analysis/run_analysis.py`)

Evaluates individual detector accuracy and inter-detector agreement on a processed dataset:

```bash
python analysis/run_analysis.py /tmp/torrent_match/comprehensive_dataset.json
```

## Testing

### Unit tests (`pytest`)

```bash
pytest
```

Configured in `pyproject.toml` to run `tests/` (`tests/test_matching.py`, `tests/test_torrent_file_parser.py`) with coverage reporting for `torrent_match` and `torrent_detector`.

### Dataset evaluation script (`scripts/test.py`)

```bash
python scripts/test.py --limit 100 -v
# or via CLI
torrent-match test --dataset dataset.json --limit 100
```

## Troubleshooting

- **`RuntimeError: No parsers available`**: Ensure parsing dependencies (`guessit`, `parse-torrent-title`, `rebulk`) are installed, or check that `--parsers` / `parsers` names are valid (`guessit`, `ptn`, `rebulk`, `regex`, `llm`).
- **TMDB validation or enricher skipped**: Verify `TMDB_API_KEY` is set and the local `tmdb` package is importable. Enable verbose output (`-v` or `VERBOSE=1`) to inspect initialization warnings.
- **LLM fallback not triggering**: Confirm `use_llm_fallback=True` (or `USE_LLM_FALLBACK=true`), `LLM_API_KEY` is set, and at least one non-LLM parser is active. LLM fallback only runs when consensus confidence is `LOW` or `VERY_LOW`.
- **Stale TMDB cache entries**: Delete the `redislite` cache file (default `/tmp/torrent_match_cache.db` for `TorrentMatcher` or `/tmp/torrent_interpret.db` for `TorrentContentDetector`) or pass `enable_caching=False` to `TorrentContentDetector`.
- **`.torrent` parsing error**: `TorrentFileParsingError` is raised when a file is missing, malformed bencode, or lacks an `info` dict with `name` and file entries.

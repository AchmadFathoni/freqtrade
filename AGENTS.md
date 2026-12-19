# AGENTS.md

Freqtrade — crypto trading bot (fork, branch `tony`). Two installable packages in one repo:
- `freqtrade/` — the bot (CLI entrypoint `freqtrade.main:main`)
- `ft_client/` — `freqtrade-client`, a **separate PyPI package** that freqtrade depends on. Keep its `__version__` (`ft_client/freqtrade_client/__init__.py`) in sync. CI checks this with `build_helpers/freqtrade_client_version_align.py`.

## Answering doc questions

Docs: `docs/*.md` (nav in `mkdocs.yml`). This is a fork: trust the local docs over freqtrade.io.

| Question | Read |
|---|---|
| CLI command/flags | `docs/commands/<cmd>.md` (**generated** from argparse, authoritative) |
| Strategy development | `strategy-101.md`, `strategy-customization.md`, `strategy-callbacks.md`, `stoploss.md`, `plugins.md`, `strategy-advanced.md` |
| Backtesting / results analysis | `backtesting.md`, `advanced-backtesting.md`, `data-analysis.md`, `strategy_analysis_example.md` |
| Hyperopt | `hyperopt.md`, `advanced-hyperopt.md` |
| FreqAI | `freqai*.md` (configuration, parameter-table, feature-engineering, running, reinforcement-learning, developers) |
| Configuration | `configuration.md`, `config_examples/*.json` |
| Live / dry-run operation | `bot-usage.md`, `bot-basics.md`, `telegram-usage.md`, `rest-api.md`, `webhook-config.md`, `freq-ui.md` |
| Data download / conversion | `data-download.md`, `utils.md` |
| Plotting, bias checks | `plotting.md`, `lookahead-analysis.md`, `recursive-analysis.md` |
| Exchange-specific | `exchanges.md`, `leverage.md`, `advanced-orderflow.md` |
| Anything else | `faq.md`, `trade-object.md`, `sql_cheatsheet.md`, `deprecated.md`, `updating.md`, `producer-consumer.md` |

Docs can be stale, so confirm concrete claims in the code:
- strategies → `freqtrade/strategy/`, template `freqtrade/templates/sample_strategy.py`
- CLI → `freqtrade/commands/` (`arguments.py`)
- config options → `freqtrade/config_schema.py` (source of truth; `build_helpers/schema.json` is generated)
- backtest/hyperopt → `freqtrade/optimize/`; freqai → `freqtrade/freqai/`; telegram/API → `freqtrade/rpc/`; exchanges → `freqtrade/exchange/`; loading user strategies/losses/models → `freqtrade/resolvers/`

## Strategy development (source + CLI, no MCP)

Strategy development means the strategy source **plus** freqtrade CLI commands. Read the source in this repo and run commands in the shell. Don't suggest a freqtrade MCP server: the ones reviewed in Dec 2026 either wrap only the live REST API, or cover only download/backtest/hyperopt and take no `--config`, `--strategy-path` or `--freqaimodel`.

Pass the same `-c`, `-s`, `--strategy-path` and `--freqaimodel` to every command that accepts them. The loop:

1. **Inspect**: `list-strategies`, `list-data --show-timerange`, `list-freqaimodels`, `list-hyperoptloss`, `show-config`
2. **Data**: `download-data` (futures: `--trading-mode futures`)
3. **Backtest**: `backtesting ... --export signals` (step 4 needs `signals`)
4. **Analyze**: `backtesting-show`, `backtesting-analysis --analysis-groups 0 1 2 ...` (`--indicator-list`, `--rejected-signals`)
5. **Bias checks**: `lookahead-analysis`, `recursive-analysis`. Both support FreqAI. `lookahead-analysis` forces market orders and falsely flags `set_freqai_targets()` columns as biased, so ignore those.
6. **Optimize**: `hyperopt`, then `hyperopt-list --best --profitable` and `hyperopt-show -n <epoch>`
7. **Visualize**: `plot-dataframe --indicators1 ... --indicators2 ...`, `plot-profit`

Canonical run on this branch (produced the latest `user_data/backtest_results/`):
`freqtrade backtesting --strategy FreqaiExampleHybridStrategy --strategy-path freqtrade/templates --config config_examples/config_freqai.example.json --freqaimodel LightGBMClassifier --timerange 20210101-20260101`

Paths:
- `user_data/` (gitignored) is the live userdir: candles in `data/binance/futures/*.feather`, plus `strategies/` (empty), `backtest_results/`, `hyperopt_results/`, `models/`, `logs/`. DBs: `tradesv3.sqlite` (live), `tradesv3.dryrun.sqlite`. `new-strategy -s X` scaffolds into `user_data/strategies/`.
- Offline fixtures: `tests/testdata/` (`config.tests.json`), used with `--datadir tests/testdata` as in CI.

### FreqAI gotchas

- **Model training parameters** (`freqai.model_training_parameters`: `learning_rate`, `n_estimators`, ...) live in the config. Strategy `Parameter`s can't reach them and hyperopt can't tune them, so to change them, edit the config and rerun the backtest.
- **Models and predictions are cached per `identifier`** in `user_data/models/<identifier>/` (`freqai_interface.py`: train only `if not self.model_exists(dk)`). Change any model, feature or target setting while keeping the `identifier`, and the backtest **silently reuses the stale models**. Always bump `identifier`. `save_backtest_models: false` stops saving new models but still loads existing ones.
- **FreqAI hyperopt** = normal hyperopt + `--freqaimodel`. It runs on cached predictions, so only hyperopt entry/exit thresholds and criteria. Feature/target indicators and model params can't be hyperopted, and `--analyze-per-epoch` is incompatible.

## Dev workflow

- Env: direnv `layout python` (system Python 3.14 via nix profile; venv in `.direnv/python-3.14`). Install: `pip install -r requirements-dev.txt -r requirements-tony.txt && pip install -e ft_client/ -e .`
- Tests: `pytest tests/path::test_foo` (addopts force `--dist loadscope`). CI: `pytest --random-order -n auto`; online tests need `--longrun` + `CI_WEB_PROXY`.
- Lint: `ruff check`, `ruff format --check`, `mypy freqtrade scripts tests`, or everything with `pre-commit run -a`.
- **Generated files**: never hand-edit `docs/commands/*.md` or `build_helpers/schema.json`. After changing CLI help or argparse, run `python build_helpers/create_command_partials.py`. After changing the config schema, run `python build_helpers/extract_config_json_schema.py`. CI rejects drift.
- Never commit `tradesv3*.sqlite` or `user_data/` content.

## Doc conventions

- Shared fragments live in `docs/includes/*.md`, pulled in with `--8<-- "includes/x.md"`. Edit the include, not the copies.
- Use mkdocs-material admonitions (`!!! note "..."`). Images go in `docs/images/`.
- CI runs `tests/test_docs.sh`, `mkdocs build` and codespell. Preview locally with `mkdocs serve` (`pip install -r docs/requirements-docs.txt`).

## EPUB build (`build_helpers/build_epub.py`)

`python build_helpers/build_epub.py` writes `~/Documents/freqtrade-docs.epub` and updates the "Freqtrade" book in Calibre (`--no-calibre` writes the file only).
- It stops `calibre-server` with `sudo` (password prompt) and restarts it afterwards. It halts if the Calibre GUI or viewer is open.
- **Highlight preservation**: the build is deterministic, and unchanged chapters keep their filenames (matched by content hash), so Calibre annotations on them survive. Highlights on changed chapters are orphaned. Test: `tests/test_build_epub.py`.
- Metadata comes from `mkdocs.yml`. The published date is the latest release (git tag, else the newest `bump version to X.Y` commit). Needs `beautifulsoup4`, mkdocs-material and pygments.
- Known limits: MathJax stays raw LaTeX; a changed-and-renamed page breaks cross-links from unchanged pages.

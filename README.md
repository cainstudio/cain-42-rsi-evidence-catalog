# cain-42-rsi-evidence-catalog

Part of the **CAIN-42** evidence and product family: a Byzantine trust fabric
and the governed execution paradigm for autonomous AI.

## What this repository is

Catalog of CAIN-42 sealed RSI evidence and per-study repositories. AGI not established.

## Verify

```bash
python verify_packaging.py
python -m unittest discover -s tests -v
```

If this repository ships a `MANIFEST.json`, `verify_packaging.py` checks every
declared file hash. If it ships its own `verify_*.py`, run that too; packaging
checks do not replace an evidence verifier.

## What it does not prove

A passing packaging check proves the repository is complete and internally
consistent. It does not prove a research claim, and it is not a third-party
audit.

## License

Apache-2.0. See `LICENSE` and `NOTICE`.

**AGI: NOT ESTABLISHED. RSI: EXPERIMENTAL.**

## Summary

<!-- What does this change, and why? -->

## For users

<!-- What do they notice? What breaks, and what do they have to do? Delete if nothing. -->

## How it was tested

<!-- How did you verify it? Name the switch model and firmware if you tested on a device. -->

## Checklist

- [ ] `uv run pytest --cov`, `uv run mypy`, `uv run ruff check .` pass
- [ ] Only reads (GET, GETNEXT, GETBULK); new OIDs are standard MIB objects in `oids.py`
- [ ] New fixtures are anonymized with `scripts/anonymize.py` and checked by eye
- [ ] No personal data (addresses, host names, network layout) in code, docs or fixtures
- [ ] Breaking changes are marked as such in `CHANGELOG.md`
- [ ] `CHANGELOG.md` and, if relevant, `docs/` updated
- [ ] Reviewed by someone who did not write it

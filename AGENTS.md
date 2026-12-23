# AGENTS.md

pyjazzmusicarchives reads the artist list and artist pages of Jazz Music Archives.

| Path | Content |
| :--- | :--- |
| `pyjazzmusicarchives/_transport.py` | How a page is read |
| `pyjazzmusicarchives/parse.py` | HTML parsers |
| `pyjazzmusicarchives/artists.py` | Calls and client |
| `pyjazzmusicarchives/types.py` | Models |
| `pyjazzmusicarchives/dataset.py` | Rows |
| `tests/fixtures/` | Saved pages |

Setup and tests:

```bash
uv venv
uv pip install --prerelease=allow -e ".[test]"
.venv/bin/pytest -m "not live"
```

Rules:

- Never edit `pyjazzmusicarchives/version.py`.
- Test a parser with a saved page, without a request.

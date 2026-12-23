# pyjazzmusicarchives
<!-- agent-hint
covers: what the package does, install, one example, links
source: pyjazzmusicarchives/__init__.py, pyjazzmusicarchives/artists.py, pyproject.toml
generated: no
verify: python ../.github/scripts/check_examples.py
see: docs/index.md
-->

pyjazzmusicarchives reads [Jazz Music Archives](https://www.jazzmusicarchives.com), a catalogue of jazz artists. It gives the artist list from A to Z, a search by name, and the page of an artist with its styles, biography and rated albums.

## Install

Python 3.11 or later. The package is not on PyPI.

```bash
git clone https://github.com/LeMetadatarr/pyjazzmusicarchives
cd pyjazzmusicarchives
uv venv
source .venv/bin/activate
uv pip install --prerelease=allow ".[stealth]"
```

The extra `stealth` adds `curl_cffi`. The site is behind Cloudflare, which refuses many requests without it.

## Use

This code sends requests to Jazz Music Archives.

```py
import pyjazzmusicarchives as jma

artist = jma.search_artists("miles davis")[0]
for album in jma.fetch_artist(artist.slug).albums:
    print(album.year, album.subgenre, album.avg_rating, album.title)
```

## Without the network

A transport of your own gives the page. This page is made up.

```python
import pyjazzmusicarchives as jma

PAGE = ('<title>Jazz artists/bands starting with letter M</title>'
        '<div class="artistsListContainer"><ul><li>'
        '<a href="/artist/made-up-trio">MADE UP TRIO, THE</a>'
        '<span>Post Bop \u2022 Portugal</span></li></ul></div>')


class MadeUp:
    def get_html(self, path, **params):
        return PAGE


artist = jma.get_artists_by_letter("M", transport=MadeUp())[0]
print(artist.display_name, "/", artist.genre, "/", artist.country)
print(artist.to_external_ids_dict()["jazzmusicarchives_url"])
```

```text
THE MADE UP TRIO / Post Bop / Portugal
https://www.jazzmusicarchives.com/artist/made-up-trio
```

## Documentation

| Page | Content |
| :--- | :--- |
| [Index](docs/index.md) | The reading order |
| [Quickstart](docs/quickstart.md) | Browse, search, fetch |
| [Reference](docs/api.md) | Functions and models |
| [Transport](docs/advanced.md) | Modes, errors, parsers |
| [Ids](docs/canonical_ids.md) | Ids for other systems |
| [Dataset](docs/dataset.md) | Rows and JSON Lines |

[`examples/`](examples/) has numbered scripts.

## Terms

You are responsible for the terms of Jazz Music Archives.

## Licence

Apache-2.0.

# Transport
<!-- agent-hint
covers: modes, arguments, variables, parsers
source: pyjazzmusicarchives/_transport.py, pyjazzmusicarchives/parse.py
generated: no
verify: python ../.github/scripts/check_examples.py
see: api.md
-->

| Mode | How a page is read |
| :--- | :--- |
| `curl_cffi` (default) | with the TLS fingerprint of Chrome when `curl_cffi` is installed, else with `requests` |
| `requests` | with `requests` |
| `wayback` | the latest copy of the Internet Archive, without a request to the site |
| `flaresolverr` | through a [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) server, which runs a browser |

```py
import pyjazzmusicarchives as jma

jma.JazzMusicArchives(wayback=True)
jma.JazzMusicArchives(flaresolverr_url="http://localhost:8191", wayback_fallback=True)
transport = jma.Transport(mode="flaresolverr", flaresolverr_timeout_ms=90000)
jma.get_artists_by_letter("A", transport=transport)
```

| Variable | Meaning |
| :--- | :--- |
| `PYJAZZMUSICARCHIVES_TRANSPORT` | Mode |
| `PYJAZZMUSICARCHIVES_FLARESOLVERR_URL` | Server address. Without a mode, it selects `flaresolverr` |
| `PYJAZZMUSICARCHIVES_FLARESOLVERR_TIMEOUT` | Milliseconds, 60,000 by default |
| `PYJAZZMUSICARCHIVES_WAYBACK_FALLBACK` | `1`: use the archive when the live request fails |

An argument wins over its own variable. A mode in `PYJAZZMUSICARCHIVES_TRANSPORT` wins over a server address. In `flaresolverr` mode without an address, the server is `http://localhost:8191`.

## The archive

A copy can be old, and not every page has one. In `wayback` mode, a page without a copy raises `RuntimeError`. As a fallback, the error of the live request stays.

## Parse a page that you have

```py
from pyjazzmusicarchives.parse import parse_artist, parse_listing

artists = parse_listing(open("list-A.html").read())
artist = parse_artist(open("miles-davis.html").read(), slug="miles-davis")
```

## Long runs

The client does not wait between requests. An artist page is one request, so add a pause in a loop over many artists.

---
[← Prev](api.md) · [Home](index.md) · [Next →](canonical_ids.md)

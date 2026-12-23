# Reference
<!-- agent-hint
covers: functions, client, models, errors
source: pyjazzmusicarchives/artists.py, pyjazzmusicarchives/types.py, pyjazzmusicarchives/parse.py
generated: no
verify: python ../.github/scripts/check_examples.py
see: advanced.md
-->

## Functions

All take `transport=` by name.

| Call | Result |
| :--- | :--- |
| `get_artists_by_letter(letter)` | artists of `A` to `Z` |
| `iter_artists(letters=None)` | the whole list, one letter at a time |
| `get_all_artists(letters=None)` | the same as a list |
| `search_artists(query, limit=None)` | exact and partial name matches first |
| `fetch_artist(slug)` | `ArtistDetail` |

`JazzMusicArchives` has these five as methods with one [transport](advanced.md). It takes each object with a `get_html` method as the transport.

## Models

| Model | Fields |
| :--- | :--- |
| `Artist` | `slug`, `name`, `genre`, `country` |
| `ArtistDetail` | `slug`, `name`, `genres`, `country`, `bio`, `albums` |
| `Album` | `album_id`, `title`, `slug`, `subgenre`, `year`, `avg_rating`, `num_ratings`, `cover`, `artist_slug`, `artist_name` |

All have `site_id`, `url`, `to_dict()` and `to_external_ids_dict()`. `Artist` has `display_name`. `ArtistDetail.genre` is the first of its `genres`. `avg_rating` is from 0 to 5, rounded to two decimals, and `None` for an album without ratings.

## Errors

| Case | Error |
| :--- | :--- |
| `get_artists_by_letter` with another character | `ValueError` |
| The site answers that the page is not found | `ArtistNotFound` |
| The reply is not the page that was asked | `UnexpectedPageError` |
| A Cloudflare check page with a success status. With status 403 or 503, the HTTP error comes first | `RuntimeError` |
| An HTTP error status, or no connection | the error of the HTTP library |

---
[← Prev](quickstart.md) · [Home](index.md) · [Next →](advanced.md)

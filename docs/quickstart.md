# Quickstart
<!-- agent-hint
covers: browse, search, fetch
source: pyjazzmusicarchives/artists.py
generated: no
verify: python ../.github/scripts/check_examples.py
see: api.md
-->

All calls on this page send requests to Jazz Music Archives.

```py
import itertools
import pyjazzmusicarchives as jma

artists = jma.get_artists_by_letter("A")
for artist in itertools.islice(jma.iter_artists(), 20):
    print(artist.display_name)
```

## Search

The library has no call to a search of the site. It reads the lists of the first letter of each word of the query, and keeps the names that hold all words. A word that starts with a digit adds no list.

```py
jma.search_artists("coltrane", limit=1)
```

## An artist page

```py
artist = jma.fetch_artist("miles-davis")   # a slug or the address of the page
print(artist.name, artist.genres, artist.country, len(artist.albums))
rated = [a for a in artist.albums if a.avg_rating]
print(max(rated, key=lambda a: a.avg_rating).title)
print(artist.to_dict()["url"])
```

The list of the site gives a name as `DAVIS, MILES`. `display_name` gives `MILES DAVIS`.

---
[← Prev](index.md) · [Home](index.md) · [Next →](api.md)

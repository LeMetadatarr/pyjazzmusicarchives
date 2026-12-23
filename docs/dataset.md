# Dataset
<!-- agent-hint
covers: row functions and JSON Lines
source: pyjazzmusicarchives/dataset.py
generated: no
verify: python ../.github/scripts/check_examples.py
see: api.md
-->

`pyjazzmusicarchives.dataset` makes flat rows. Both tables have `artist_slug`.

| Function | Row for | Columns |
| :--- | :--- | :--- |
| `artist_rows(artists)` | each artist of the list | `artist_slug`, `name`, `display_name`, `genre`, `country`, `url` |
| `artist_detail_row(detail)` | one artist page | `artist_slug`, `name`, `genres`, `genre`, `country`, `bio`, `url`, `n_albums` |
| `album_rows(detail)` | each album of an artist | `album_id`, `artist_slug`, `artist_name`, `title`, `subgenre`, `year`, `avg_rating`, `num_ratings`, `cover`, `url` |

```py
import itertools
import pyjazzmusicarchives as jma
from pyjazzmusicarchives import dataset

dataset.write_jsonl("artists.jsonl", dataset.build_dataset())

albums = []
for artist in itertools.islice(jma.iter_artists(), 100):
    albums.extend(dataset.album_rows(jma.fetch_artist(artist.slug)))
dataset.write_jsonl("albums.jsonl", albums)
```

`build_dataset(letters=None, *, with_detail=False)` gives artist rows. With `with_detail=True`, it reads each artist page, one request for each artist, without a pause.

`write_jsonl(path, rows)` replaces the file and returns the number of rows. When the run fails, the old file stays.

With the package `datasets`:

```py
from datasets import Dataset

Dataset.from_json("artists.jsonl")
```

---
[← Prev](canonical_ids.md) · [Home](index.md)

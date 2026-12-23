# Ids
<!-- agent-hint
covers: site_id and external ids
source: pyjazzmusicarchives/types.py
generated: no
verify: python ../.github/scripts/check_examples.py
see: api.md
-->

The id of an artist is the slug of its address, such as `miles-davis`. The id of an album is a number.

| Model | `site_id` | Keys of `to_external_ids_dict()` |
| :--- | :--- | :--- |
| `Artist`, `ArtistDetail` | slug | `jazzmusicarchives_artist`, `jazzmusicarchives_url` |
| `Album` | album number | `jazzmusicarchives_album`, `jazzmusicarchives_url` |

```python
from pyjazzmusicarchives import Album

print(Album(album_id=12, title="Made up", slug="made-up-trio/made-up").to_external_ids_dict())
```

```text
{'jazzmusicarchives_album': '12', 'jazzmusicarchives_url': 'https://www.jazzmusicarchives.com/album/made-up-trio/made-up'}
```

Two records with the same `jazzmusicarchives_artist` are the same artist.

---
[← Prev](advanced.md) · [Home](index.md) · [Next →](dataset.md)

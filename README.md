# hugo-crosspost

Two-way cross-posting for Hugo blogs.
- **crosspost.py**: blog → Bluesky, Mastodon (and optionally /dev/null)
- **import_social.py**: Bluesky, Mastodon → blog

Both tools share the same front-matter format and dedup logic.

## Blog → social (`crosspost.py`)

```yaml
# .github/workflows/crosspost.yaml
- name: Cross-post
  run: tools/crosspost.py
  env:
    BLUESKY_HANDLE: myhandle.com
    BLUESKY_APP_PASSWORD: ${{ secrets.BLUESKY_APP_PASSWORD }}
    MASTODON_INSTANCE: social.lol
    MASTODON_TOKEN: ${{ secrets.MASTODON_TOKEN }}
    SITE_URL: https://mysite.com
```

## Social → blog (`import_social.py`)

```sh
tools/import_social.py            # last 30 days, both networks
tools/import_social.py --days 7   # last week only
tools/import_social.py --dry-run  # preview without writing
tools/import_social.py bluesky    # only Bluesky
```

## Tests

```sh
python3 -m unittest discover -s tools -p 'test_*.py'
```

## Configuration

| Variable | Tool | Purpose |
|---|---|---|
| `BLUESKY_HANDLE` | both | Bluesky handle (e.g. `myhandle.com`) |
| `BLUESKY_APP_PASSWORD` | both | Bluesky app password |
| `MASTODON_INSTANCE` | both | Mastodon instance (e.g. `social.lol`) |
| `MASTODON_TOKEN` | both | Mastodon access token |
| `SITE_URL` | both | Site base URL |
| `DEVNULL_ENABLED` | crosspost | Toggle /dev/null posting |
| `DRY_RUN=1` | both | Preview mode |

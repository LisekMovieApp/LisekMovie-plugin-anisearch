# LisekMovie-plugin-anisearch

aniSearch metadata provider extension for [LisekMovie](https://github.com/LisekMovieApp/LisekMovie-app), the self-hosted video-on-demand server.

| | |
|---|---|
| Provider key | `anisearch` |
| Covers | Anime |
| Status | Skeleton: registered, returns no results |
| API key | Optional (reserved for a partner key) |
| Fix match ids | `anisearch:2227`, `https://www.anisearch.com/anime/2227,one-piece` |

## What it does

Nothing yet. aniSearch gives access to its Database API on request (api@anisearch.com); the shape of the answers is not public, so nothing is guessed here, and its pages are not scraped.

Extra data for later (`item_external_metadata`): none.

What every plugin can and cannot do: [docs/WTYCZKI_STAN.md](docs/WTYCZKI_STAN.md) (Polish).

## Terms of the source

Access only by agreement ([api.anisearch.de](https://api.anisearch.de/)).

## How it plugs in

The crate implements `lisek_plugin_api::MetadataProvider` and is compiled into `lisek-server` as a Cargo path dependency; there is no runtime plugin loading. Clone it **next to** `LisekMovie-app`:

```
LisekMovie/
  LisekMovie-app/
  LisekMovie-plugin-anisearch/
  ...
```

The server lists the provider under **Admin → Plugins**. Turn it on, add the key if it needs one, test the connection, and set its priority, globally or per library. A plugin that is off makes no requests.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo deny check licenses sources bans
```

Tests run against a local mock server; nothing calls the real service.

## License

[MIT](LICENSE), like LisekMovie itself.

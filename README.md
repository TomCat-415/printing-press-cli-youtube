# youtube-pp-cli

A small, agent-friendly CLI for pulling recent uploads from a watchlist of YouTube channels. Reads YouTube's public Atom feeds — no API key, no OAuth, no quota — and returns title, description, publish time, and URL as JSON (for agents) or a tab-aligned table (for humans). Description cleanup strips sponsor blocks, link-drops, and trailing hashtag chains so the output is content, not boilerplate.

Generated with [Matt Van Horn's CLI Printing Press](https://github.com/mvanhorn/cli-printing-press) (synthetic OpenAPI spec wrapping the public Atom endpoint) and extended with RSS-native commands.

## Install

Requires Go 1.23+.

```bash
go install github.com/TomCat-415/printing-press-cli-youtube/cmd/youtube-pp-cli@latest
```

Make sure `$(go env GOPATH)/bin` is on your `PATH`.

## Quickstart

```bash
# Show the configured watchlist (seeded on first run)
youtube-pp-cli channels list

# Add a channel (resolves @handle → canonical UC channel ID)
youtube-pp-cli channels add @ChannelHandle

# Fetch uploads from every configured channel in the last 48h, JSON for agents
youtube-pp-cli uploads --since 48h --agent

# Filter on title + cleaned description (case-insensitive regex)
youtube-pp-cli uploads --since 7d --keyword "claude|expo|supabase" --agent

# Inspect one channel in the human table view
youtube-pp-cli uploads @NateHerk --since 72h
```

## Watchlist

Configuration lives at `~/.config/youtube-pp-cli/channels.json`. The file is seeded on first run with a small AI-tooling watchlist; edit it directly, or use:

```bash
youtube-pp-cli channels add <@handle>
youtube-pp-cli channels resolve <@handle>   # re-resolves if a handle's UC id drifted
youtube-pp-cli channels remove <@handle>
```

## Output

In `--agent` mode the CLI emits a flat JSON array sorted by published-desc, with description truncated to 200 chars and stripped of sponsor lines, link-drops, and trailing hashtag chains. In non-agent mode you get a tab-aligned table for terminal reading.

## License

MIT — see [LICENSE](LICENSE).

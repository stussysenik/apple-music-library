# apple-music-vault

Sixteen thousand Apple Music songs exported as linked Markdown notes.

**Reviewed 2026-11-27** · 2026-05-30 → 2026-08-20 · 3 commits

- **What it is** — Obsidian vault of songs, albums, artists, and playlists with JSON frontmatter and wikilinks
- **Focus** — Owning a music library as plain files instead of a streaming service's database
- **Learning outcome** — Graph samples, interpolations, and motif reuse through timestamped segment links
- **Innovation** — A `## Segments` block on each song builds a second-order graph of musical relationships independent of album and artist hierarchy
- **Build** — 82 days, 3 commits

## Screenshots / evidence

No captured visual surface — the artifact is a Markdown vault; no screenshot of Obsidian was taken

## Run

```
Open Obsidian → Open folder as vault → select this directory
Browse from _index.md or use Ctrl/Cmd+O to fuzzy-search any song, album, artist, or playlist
Open Graph view to explore the cross-linked network
```

## Details

- Counts: 16,316 songs, 5,618 albums, 4,703 artists, 542 playlists
- Only populated frontmatter fields are written; Dataview can query plays, genre, and year
- Git-tracked for version history and sync across machines

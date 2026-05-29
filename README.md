# Apple Music Library — Obsidian Vault

Personal music library exported from Apple Music. Fully portable: plain Markdown + JSON frontmatter. No dependencies, no database. Works with any Obsidian install, any platform.

## Quick Start

1. Open Obsidian → **Open folder as vault** → select this directory
2. Browse from `_index.md` or use **Ctrl/Cmd+O** to fuzzy-search any song, album, artist, or playlist
3. Open **Graph view** to explore the cross-linked network

## Vault Structure

```
_index.md              Entry point — top 20 most played, browse links
songs/     16,316 .md  One note per song, sequentially numbered 00001–16316
albums/     5,618 .md  Album MOCs with tracklists in original order
artists/    4,703 .md  Artist MOCs with discography and full song list
playlists/    542 .md  Playlist MOCs
```

## Data Relationships

Every note is cross-linked via Obsidian wikilinks (`[[...]]`):

```
Song → Album → Artist
Song → Playlists
Album → Artist → Songs
Artist → Albums → Songs
Playlist → Songs → Artists
```

This makes the **Graph view** a navigable map of your entire library. Filter by depth, group by folder, or color by `type` (song/album/artist/playlist).

## Song Note Anatomy

```yaml
---
name: In My Room
artist: Frank Ocean
album: In My Room - Single
year: 2019
genre: Pop
duration: "2:13"
plays: 143
composer: Frank Ocean
loved: true
---
```

Metadata is minimal — only populated fields are included. Frontmatter is valid JSON, queryable with Dataview plugin.

## Segment Linking

Each song note has a `## Segments` block for timestamp-based annotations and cross-references:

```markdown
## Segments
- `0:00–0:45` Intro riff → cf. [[06430 - In My Room#Segments|In My Room]]
- `0:45–1:30` Verse — lifts melody from [[00123 - Some Song#Segments]]
- `1:30–2:13` Chorus — samples [[04567 - Another Track#Segments]]
```

Conventions:
- Timestamps in `` `code` `` (monospace, scannable)
- Arrow `→` denotes a relationship to another song segment
- Link to the song's `#Segments` heading to jump directly to its timestamp map
- One line per segment — keep it scannable

This creates a **second-order graph** of musical relationships (samples, interpolations, motif reuse) independent of album/artist hierarchy. Non-cyclic by construction: segments point to other song notes, which point back via album/artist MOCs.

## Recommended Plugins

| Plugin | Purpose |
|--------|---------|
| **Dataview** | Query frontmatter: most played, by genre, by year |
| **Graph Analysis** | Node centrality, clustering, shortest-path discovery |
| **Tag Wrangler** | Bulk-manage tags |

## Portability

- Pure Markdown files, zero lock-in
- Usable with any text editor, grep, or static site generator
- Git-tracked for version history and sync across machines

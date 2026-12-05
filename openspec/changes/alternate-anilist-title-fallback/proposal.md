# Proposal: Alternate AniList Title Provider Lookup

Serves: niStee/ani-cli-sync#126

## Why

Managed playback prefers an AniList entry's Romaji title when searching with
ani-cli. A provider may index the same series only under its English title. In
that case, the current lookup can fail even though the provider has the series.
An unmatched menu query must not silently select an unrelated first result.

## What Changes

- After a failed managed provider lookup, retry once with the selected AniList
  entry's distinct English title.
- Require the provider result to match that alternate title; do not select an
  unrelated first result when no title matches.
- Keep the selected AniList media identity and progress rules unchanged.

## Out of Scope

- Changing native ani-cli's own search or fzf behavior.
- Provider rate-limit handling, adult-category filtering, or title catalog
  completeness.
- Changing AniList watchlist matching or episode-offset mapping.

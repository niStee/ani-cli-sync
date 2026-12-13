# Proposal: Provider Title Variants for Season-Safe Selection

Serves: niStee/ani-cli-sync#126

## Why

Managed playback searches the provider with the selected AniList entry's Romaji
title. Provider search results display English titles, and the automated menu
matches by substring. When the Romaji title prefixes another season -- for
example `Kusuriya no Hitorigoto` against `Kusuriya no Hitorigoto 3rd Season
Part 2` -- the selector picks that other season and the requested episode does
not exist (`Invalid episode!`), even though the same result list contains the
correct entry under its English title (`The Apothecary Diaries`).

## What Changes

- Carry the AniList entry's distinct English title alongside the preferred
  search title into the automated provider menu.
- Match provider candidates against every provided title, with an exact
  normalized match on any title taking precedence over a substring match on
  another title.
- Keep single-title selection and the existing cut preference unchanged when
  no alternate title is available or when a static search override is active.

## Out of Scope

- Retrying a lookup only after it fails, and rejecting unmatched results
  (`fix/alternate-anilist-title-lookup`, #126).
- Title translation, provider catalog completeness, rate-limit handling.
- Changing AniList progress or episode-offset mapping.

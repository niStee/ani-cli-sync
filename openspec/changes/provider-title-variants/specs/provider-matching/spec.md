## ADDED Requirements

### Requirement: Provider Menu Matches All AniList Titles

Managed playback SHALL provide the automated provider menu with both the
preferred search title and, when it is distinct, the selected AniList entry's
English title. The menu SHALL prefer a candidate whose normalized title
exactly equals any provided title over a candidate that only contains a
provided title as a substring.

#### Scenario: Romaji title prefixes another season
- **WHEN** the Romaji title matches only a longer title for a different season and the English title exactly matches the selected season's candidate
- **THEN** the selector returns the candidate for the selected season

#### Scenario: Only a substring match exists
- **WHEN** no candidate exactly matches any provided title and one or more candidates contain a provided title
- **THEN** the selector narrows to those substring candidates and applies the configured cut preference

#### Scenario: No alternate title is available
- **WHEN** the English title is absent or identical to the preferred title
- **THEN** the selector receives one title and keeps its previous selection behavior

#### Scenario: Static search override is active
- **WHEN** episode offset resolution supplies an explicit provider search override
- **THEN** the selector is not given the AniList title variants for that lookup

### Requirement: Consistent Title Variants Across Playback Paths

The same title variants SHALL drive the provider menu for subtitle stream
resolution and for the native ani-cli fallback.

#### Scenario: Stream resolution falls back to native playback
- **WHEN** managed stream resolution does not yield a stream and playback falls back to native ani-cli
- **THEN** the fallback menu uses the same title variants and selects the same provider entry

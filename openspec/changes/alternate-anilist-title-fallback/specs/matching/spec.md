## ADDED Requirements

### Requirement: Managed Provider Lookup Retries an Alternate AniList Title

When managed provider lookup fails for the preferred title and the selected
AniList entry has a distinct English title, ani-cli-sync SHALL retry the
provider lookup with that English title before falling back to native playback.

#### Scenario: Romaji lookup misses but English title resolves
- **WHEN** lookup with the preferred title fails and the provider has a matching result for the distinct AniList English title
- **THEN** managed playback retries with the English title and uses that matching result

#### Scenario: No distinct English title is available
- **WHEN** lookup with the preferred title fails and the English title is absent or identical
- **THEN** ani-cli-sync does not make a redundant alternate-title lookup

### Requirement: Alternate Title Lookup Rejects Unmatched Provider Results

An alternate-title retry SHALL select only a provider candidate whose
normalized title matches or contains the alternate title. If no candidate
matches, it SHALL return no result rather than selecting the first unrelated
candidate.

#### Scenario: Alternate title has no provider match
- **WHEN** the provider returns candidates but none matches the alternate title
- **THEN** the retry fails without selecting or launching an unrelated anime

#### Scenario: Alternate title matches a release variant
- **WHEN** the provider returns a matching title with release tags or a cut variant
- **THEN** the matching title group is selected using the configured cut preference

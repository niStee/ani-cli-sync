## ADDED Requirements

### Requirement: Managed playback forwards provider request context

When managed playback selects a provider stream, the system SHALL forward its usable Referer and Origin request context to the player without changing the selected stream URL.

#### Scenario: Selected provider supplies Referer and Origin
- **WHEN** the selected stream metadata contains valid provider Referer and Origin values
- **THEN** the player receives both values with the selected stream URL unchanged

#### Scenario: Selected provider omits Origin
- **WHEN** the selected stream metadata contains a valid Referer but no usable Origin
- **THEN** the player receives the Referer and an Origin derived from its scheme and authority

#### Scenario: Legacy output has no provider context
- **WHEN** older stream output contains no usable provider Referer or Origin
- **THEN** the existing default Referer is retained and no invalid Origin is sent

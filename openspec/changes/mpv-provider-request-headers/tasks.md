# Tasks

- [x] (tier: mid) Add positive and negative regression tests for selected-link Referer/Origin parsing and the legacy fallback; run a sensitivity probe by disabling the new parsing/header behavior and verify the tests fail. Both weakened behaviors failed their corresponding tests; restored the implementation afterward.
- [x] (tier: mid) Preserve selected provider metadata in `StreamInfo` and pass the Referer and Origin through the managed MPV command, keeping the resolved URL unchanged.
- [x] (tier: low) Run the focused subtitle/MPV tests and the full unit suite; repeat the WSL first-watchlist-entry playback check and inspect only redacted MPV status/log details. Focused tests: 81 passed; full WSL suite: 392 passed. MPV opened the stream (HTTP 200/206) before later HTTP 429 segment responses. Ruff ratchet was unavailable because Ruff is not installed.

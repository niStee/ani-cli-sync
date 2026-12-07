# Proposal

**Issue:** https://github.com/niStee/ani-cli-sync/issues/124

## Current behavior

On the authenticated WSL watchlist path, `ani-cli-sync` resolves an HLS URL and launches Windows MPV, but MPV receives HTTP 403 opening the playlist. The direct native `ani-cli` path works through the same WSL/Windows player. The integrated path currently hardcodes a generic referrer and omits the provider's Origin header.

## Expected behavior

Managed playback forwards the selected provider server's Referer and Origin values to MPV. When older native debug output lacks Origin, derive it from a valid Referer.

## Unchanged behavior

Native fallback playback, AniList selection and progress rules, subtitle selection, skip options, and the resolved stream URL remain unchanged.

## What changes

Preserve the selected link's provider request context from native `ani-cli` debug output through MPV command construction. Keep the existing referrer fallback for older output and avoid emitting an invalid Origin.

## Out of scope

Changing the native `ani-cli` playback backend, provider selection or retry policy, Windows installation guidance, AniList watchlist behavior, or subtitle synthesis.

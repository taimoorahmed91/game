# Gameplay advancements

## Rebuild prompt

> In Neon Multiplier, make keyboard and swipe movement feel more responsive, with a short jump buffer but no double jump. Make boss shield blocks, weak-point hits, and misses distinguishable without obscuring the road. Add occasional clearly marked safe and guarded high-reward routes with a neutral skip. Offer Balanced, Crowd, Boss, and Guard squad roles with visible trade-offs. On defeat, let players retry the same level with the loadout and one-level perks they started it with, while retaining a separate fresh-run action and the cause of defeat. Keep the existing boss laser collision fix and do not restore the heavy visual effects.

The game is a standalone `index.html`; there are no build steps, external assets, or new dependencies. The route and retry features reuse the existing encounter director, gate preview, and results screen. A retry is a new attempt with regenerated encounters, not a replay of the failed run. Preserve the failed attempt on the session scoreboard and identify entries from retried runs.

Boss feedback uses separate lines for overlapping outcomes from a single volley. A clean miss is confirmed only when the shot expires without hitting anything, so a minion behind the boss can still intercept it without triggering a false callout.

## Verification

- Check the inline JavaScript syntax and load the game at desktop and phone sizes.
- Exercise keyboard and touch steering, including reversal at an outer lane, and a jump press just before landing. Early airborne presses must not double-jump.
- Check the safe/guarded/skip route preview against the actual guard placement and rewards. The opening tutorial and low-squad recovery should not offer guarded routes.
- Check results and retries with a later-level Custom loadout, a role, and one-level utility picks. Retrying twice should restore the same level-start state and keep previous attempts on the scoreboard.
- Check blocked, weak-point, and missed boss shots without reintroducing laser pass-through or screen-wide effects.

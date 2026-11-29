# TESTING
## Verification vs Validation

The game is fully deterministic: the enemy always hits for exactly 10 and there is no randomness, so the same inputs always give the same result. My implementation follows this rule correctly and all tests pass, so it is verified (the code matches the spec). But once a player finds a winning sequence (for example Special, Attack, Attack in Encounter 1), it wins every time, so there is no challenge after the first game. This is a validation problem, the spec itself does not make an interesting game, and no test can detect that.


# TESTING
## Verification vs Validation

The game is fully deterministic: the enemy always hits for exactly 10 and there is no randomness, so the same inputs always give the same result. My implementation follows this rule correctly and all tests pass, so it is verified (the code matches the spec). But once a player finds a winning sequence (for example Special, Attack, Attack in Encounter 1), it wins every time, so there is no challenge after the first game. This is a validation problem, the spec itself does not make an interesting game, and no test can detect that.

## AI Reflection

Prompt (summary):I asked Claude  to read my classes and existing tests and suggest
5 additional JUnit test ideas (setup, action, expected numbers). I gave it the rules: profile stats, Special 15 for 3 resource, Recover +3 up to 10, Defend blocks only the next hit, POWER +2 attack, RECOVERY +25 capped at max HP.

I checked all the ai's numbers myself before using them. For example: Standard defends and takes 10, so 100 - (10 - 5) = 95, and then the next hit is not blocked, so 95 - 10 = 85. All five numbers were correct.

Useful suggestion-defendBlocksOnlyNextHit: Standard defends, takes 10 (HP 95), then takes
10 again (HP 85). This is exactly oracle T14 from the table, and none of my tests covered it.

Rejected suggestion-specialOnDefendingEnemyIsBlocked: The AI said that if the enemy defends, Special should only do 10 damage (30 -> 20). I didn't use this test because the spec never says if Defend works against Special, it only talks about the next direct hit. The AI also said it checked the number against my code, so the expected result came from the code and not from the rules. Also, enemies never defend in my game, so this can't even happen when playing.
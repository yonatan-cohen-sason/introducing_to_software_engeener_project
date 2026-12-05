# TESTING

## How to Run the Tests

The tests are in `src/test/java/edu/starter/CombatantTest.java`.

- VS Code (what I used): open the Testing panel and  click the green arrow next to a test.
- Maven: `mvn test` from the project folder.

To run the game: run `Main.java`, then choose a profile (1 Standard, 2 Guardian, 3 Striker).

Maven is not installed on my computer, so `mvn test` didn't work for me. I ran all the tests from VS Code instead.


## Oracle Table
I took the expected numbers from the rules in the homework, not from what my code prints.

| Test | Type | What it checks | Expected |
|---|---|---|---|
| t01 | Unit | new Standard | 100 HP, attack 10, block 5 |
| t02 | Unit | new Guardian | 130 HP, attack 8, block 7 |
| t03 | Unit | new Striker | 80 HP, attack 12, block 5 |
| t04 | Unit | Guardian defends and gets hit for 10 | HP 127 |
| t05 | Unit | Striker defends and gets hit for 10 | HP 75 |
| t06 | Unit | Guardian gets hit for 200 | HP 0 |
| t07 | Unit | Striker at 70 HP heals 25 | HP 80 |
| t08 | Unit | Guardian gets POWER | attack 10 |
| t10 | Integration | second Special with only 2 resource in a real fight | win, HP 80, resource 2 |
| t13 | Integration | POWER stays in the second fight | win, HP 50, attack 12 |
| b1 | Boundary | Guardian gets hit for 129 | HP 1 |
| b2 | Boundary | Guardian gets hit for 130 | HP 0 |
| b3 | Boundary | Special with exactly 3 resource | works, resource 0, enemy 15 |
| b4 | Boundary | Guardian defends and gets hit for 5 | HP 130 |
| m1 | Metamorphic | two Guardians, only one gets POWER | +2 attack, same max HP, same Special |

t01-t13 are from the table in the homework (T01-T13).


## Partitions and Boundaries

Resource for Special
If you have 0-2 resource, Special doesn't work and nothing changes (t10). If you have 3 or more it works, you lose 3 resource and the enemy loses 15 (b3). The line is between 2 and 3, so in b3 I used exactly 3.

Damage vs HP
If the hit is smaller than your HP you stay alive (b1, 129 on 130 = 1 HP). If it's exactly your HP you get to 0 (b2). If it's bigger, you still stay at 0 and not minus (t06).

Black box / white box
I got most of the tests from the rules (black box). b4 is the only white box one. I saw in the code that `damage()` only blocked if `dam >= blockAmount()`, so I wanted to check a hit smaller than the block. The test failed, so I found a bug and fixed `damage()`.


## Mutation Test

Before the change I ran all the tests and all 14 passed (before I added m1).

Then I changed `blockAmount()` in `Guardian.java` from `return 7;` to `return 5;` and ran the tests again. 2 tests failed:
`t02_freshGuardianHasCorrectStats`-expected 7 but got 5
`t04_guardianDefenseBlocksSeven`-expected 127 but got 125

So my tests found the mutation.
After that I changed it back to 7, ran the tests again and all 14 passed. I didn't commit the change.
The other Guardian tests passed even with the mutation. `t06`, `b1` and `b2` don't use defend, and `t08` only checks the attack. `b4` passed too, because the hit is only 5, so with block 5 or block 7 the HP stays 130. If the hit was 6 or more, b4 would catch it too.


## Metamorphic Test

In `m1_powerAddsExactlyTwoAndChangesNothingElse` I made two Guardians that are the same, and gave POWER only to one of them. Then I checked that the one with POWER has 2 more attack than the other, and that the max HP and the Special damage are the same for both. I know this is right because in the spec POWER only adds 2 to the basic attack and doesn't change anything else.


## Verification vs Validation

The game is fully deterministic: the enemy always hits for exactly 10 and there is no randomness, so the same inputs always give the same result. My implementation follows this rule correctly and all tests pass, so it is verified (the code matches the spec). But once a player finds a winning sequence (for example Special, Attack, Attack in Encounter 1), it wins every time, so there is no challenge after the first game. This is a validation problem, the spec itself does not make an interesting game, and no test can detect that.


## AI Reflection

Prompt (summary):I asked Claude to read my classes and existing tests and suggest 5 additional JUnit test ideas (setup, action, expected numbers). I gave it the rules: profile stats, Special 15 for 3 resource, Recover +3 up to 10, Defend blocks only the next hit, POWER +2 attack, RECOVERY +25 capped at max HP.

I checked all the ai's numbers myself before using them. For example: Standard defends and takes 10, so 100 - (10 - 5) = 95, and then the next hit is not blocked, so 95 - 10 = 85. All five numbers were correct.

Useful suggestion-defendBlocksOnlyNextHit: Standard defends, takes 10 (HP 95), then takes 10 again (HP 85). This is exactly oracle T14 from the table, and none of my tests covered it.

Rejected suggestion-specialOnDefendingEnemyIsBlocked: The AI said that if the enemy defends, Special should only do 10 damage (30 -> 20). I didn't use this test because the spec never says if Defend works against Special, it only talks about the next direct hit. The AI also said it checked the number against my code, so the expected result came from the code and not from the rules. Also, enemies never defend in my game, so this can't even happen when playing.
Algorithms detailed:
- [Shutdown bounty](#shutdown-bounty)
- [MVP score](#mvp-score)
- [Powerscore](#powerscore)

## Shutdown bounty
The code for this algorithm with named symbols and some comments can be found [here](../tree/main/algorithms/shutdown_bounty.cs)

### Facts
- The most important metric is the **average power score** of the teams, and the amount of power score you have above the other team's average power score
- The players in the team with the lowest average power score cannot have any bounty

### Details
Let's consider the team whose average power score is the highest. This team has `teamAhead_numUsers` active players\
Now, let's take the absolute difference of average power score with the other team:\
`absoluteAvgPowerScoreDifference = |avgPowerScore_teamLeft - avgPowerScore_teamRight|`

First the algorithm defines the bounty amount of the team:\
`bountyAmount = (absoluteAvgPowerScoreDifference / 6.0) * teamAhead_numUsers`

Then, for each active player of the team ahead, the amount of power score he has over the average of the losing team is computed.\
Note that this is always positive, so if the result is negative, the value kept is 0.\
`powerscoreAboveAvgLosingTeam[user] = powerScores[user] - behindTeamPowerScore`

We save the value of the sum of all the `powerscoreAboveAvgLosingTeam` of the players in the team ahead, all call it `totalPowerscoreAboveAvgLosingTeam`.\
If that value is 0 by any chance, then the bounty of all players in the leading team is 0.

Otherwise, we define:\
`finalWeight = bountyAmount / totalPowerscoreAboveAvgLosingTeam`

The raw bounty for a given `player` is then its power score amount above the average of the losing team, weighted by the `finalWeight` we just defined.\
`raw_bounty[player] = powerscoreAboveAvgLosingTeam[player] * finalWeight`

And finally, this raw result is rounded down to the closest multiple of 25.\
The actual shutdown bounty of `player` is then:\
`shutdown_bounty[player] = 25 * Math.Floor(raw_bounty[player] / 25.0)`

## MVP score
This is how is computed the MVP score. It is then the player with the highest that becomes the MVP of a team.
### Computation:
```c#
+ 1.0  * EndValue
+ 0.7  * TotalMythium_PlayerAttackingYou
+ 1.0  * WavesSavedFactor
+ 1.0  * WavesSavedFactor_PlayerAttackingYou
+ 1.25 * MythiumSpentOnKingUpgrades
- 5.0  * LeakPercentValue
+ 5.0  * LeakPercentValue_PlayerYouAttack
+ 5.0  * LeakCaughtPercentValue
+ 0.25 * PowerScoreFinal

// Unused but present in code
+ 0.0 * TotalMythium
- 0.0 * LeaksValue
+ 0.0 * LeaksValue_PlayerYouAttack
```

### Definitions:

Given:
- $N$ the number of the last wave of the game (maxed at 21 if game goes in overtime)
- $MythiumSent_k$ the mythium sent on wave k

Then $WavesSavedFactor(N) = {{\frac{1}{7}}\cdot{{\sum\nolimits_{k=1}^{N} {{MythiumSent_k}\cdot{1.1699999570846558^{(21 - k)}}}}}}$

## Powerscore
This is how is computed the power score. Some details of the algorithm are still unknown.
### Computation:
```c#
+ 1.0  * (NetWorth + PowerScoreValueOffset)
- 1.0  * (Income - IncomePreviousWave, 0 on wave 1)
+ 1.15 * (Mythium + MythiumSent)
+ 1.0  * IncomeMultiplier // See definition below
+ 1.0  * ExtraPowerScore // ? No idea how ExtraPowerScore is computed
+ 1.0  * (25 on wave 1, 0 otherwise)

// + Something that varies depending on your Mastermind variant (Cartel or not)
```
### Definitions:

Given:
- $N$ the wave number of the game
- $Income_{k}$ the income on wave k

For 4v4 (classic):\
$IncomeMultiplier_{4v4}(N) = Income_{N - 1} \cdot \left(3.49 + 0.403 \cdot \left(1 - e^{0.108 \cdot (N + 1)}\right)\right)$

For 2v2 (ranked):\
$IncomeMultiplier_{2v2}(N) = Income_{N - 1} \cdot \left(3.49 + 0.8 \cdot \left(1 - e^{0.08 \cdot (N + 1)}\right)\right)$

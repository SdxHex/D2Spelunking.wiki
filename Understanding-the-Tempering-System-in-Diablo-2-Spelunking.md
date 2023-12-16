# Understanding the Tempering System in Diablo 2 Spelunking

Tempering in *Diablo 2 Spelunking* is an innovative system that allows players to enhance their items using runes. It combines elements of chance and strategy, making item improvement both exciting and tactical.

![Tempering System Overview](https://github.com/SdxHex/D2Spelunking/assets/39488762/904b7399-c06b-4253-8812-0c1c0cbf4cb7)

## Tempering Overview

### The Basics
To temper an item (like Battle Boots), you combine it with a rune in the cube. Runes are numbered from 1 to 33 (El to Zod), reflecting different enhancement levels.

### Stat Tiers
The system offers stat tiers from 1 to 18. The tier your item lands on is determined by a unique three-dice roll mechanism.

## The Dice Roll Mechanism

### First Dice (Fixed Range)
This dice always rolls a number between 1 and 6, establishing a base for enhancement.

### Second Dice (Rune-Dependent)
Rolls a number from 0 to 6. The probability of rolling higher numbers increases with the tier of the rune, but it's not linear – even lower-tier runes can yield high rolls.

### Third Dice (Similar but Varied)
This dice also rolls between 0 and 6. It's akin to the second dice but has slightly varied probabilities, adding an extra layer of unpredictability.

### Sum Total
The numbers from these rolls are summed up to decide the potential stat tier for your item.

## Assigning Stats

### Tier Matching
Once the total is determined, the system matches it to available stat tiers for that item.

### Stat Allocation
The actual stats are then assigned, and while higher roll totals tend to give better stats, there's always a chance for exceptional enhancements, regardless of the rune's tier.

## Mechanics for Enthusiasts

### Rune Tier Influence
Higher-tier runes like Zod increase the chances of rolling high numbers on the second and third dice. However, the difference isn't overwhelming – lower-tier runes like El still have a significant chance to yield excellent stats.

### Stat Distribution Nuance
Stat distribution favors higher roll totals, but it's not strictly linear. This means that every tempering session holds a surprise, and players can expect a variety of outcomes.

## Conclusion

The tempering system in *Diablo 2 Spelunking* offers a nuanced balance between randomness and strategy, catering to different playstyles. Whether you’re experimenting casually or calculating for the best possible outcome, the system provides a unique and engaging experience with every attempt.



![Probability Comparison](https://github.com/SdxHex/D2Spelunking/assets/39488762/c9d1db67-da9c-4660-b81c-2a2e3062c6e8)

This image illustrates the probability of rolling a 12 or higher using both low-tier and high-tier runes (ranging from Ber to Zod). It also factors in the relative rarity of finding these runes. 

An interesting aspect of the tempering mechanics is the marginal difference in rolling an 18 between rune tiers. Using a Zod rune yields only about a 0.03% higher chance of rolling an 18 compared to an El rune. This subtly underscores the balanced nature of the system, where even lower-tier runes can be quite effective, making every tempering attempt a strategic decision.

### Simulation Results
The following table shows the results from simulated runs, comparing the chances of rolling an 18 and rolling 12 or higher with each rune:

| Rune  | Roll 18 (out of 15000) | Roll 12 or higher (out of 15000) |
|-------|------------------------|----------------------------------|
| El    | 1                      | 29                               |
| Eld   | 0                      | 38                               |
| Tir   | 0                      | 33                               |
| Nef   | 2                      | 49                               |
| Eth   | 1                      | 63                               |
| Ith   | 1                      | 43                               |
| Tal   | 2                      | 90                               |
| Ral   | 3                      | 80                               |
| Ort   | 2                      | 86                               |
| Thul  | 3                      | 100                              |
| Amn   | 0                      | 115                              |
| Sol   | 3                      | 134                              |
| Shael | 2                      | 150                              |
| Dol   | 2                      | 154                              |
| Hel   | 1                      | 175                              |
| Io    | 3                      | 171                              |
| Lum   | 6                      | 189                              |
| Ko    | 2                      | 229                              |
| Fal   | 4                      | 249                              |
| Lem   | 4                      | 262                              |
| Pul   | 2                      | 266                              |
| Um    | 7                      | 276                              |
| Mal   | 7                      | 307                              |
| Ist   | 7                      | 321                              |
| Gul   | 3                      | 326                              |
| Vex   | 4                      | 398                              |
| Ohm   | 6                      | 374                              |
| Lo    | 9                      | 408                              |
| Sur   | 9                      | 453                              |
| Ber   | 8                      | 441                              |
| Jah   | 15                     | 494                              |
| Cham  | 7                      | 486                              |
| Zod   | 5                      | 532                              |



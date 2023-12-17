# Tempering System in Diablo 2 Spelunking

## Overview
The Tempering System in *Diablo 2 Spelunking* enhances items using runes, blending strategy and chance for a unique enhancement experience.

![Tempering System Overview](https://github.com/SdxHex/D2Spelunking/assets/39488762/904b7399-c06b-4253-8812-0c1c0cbf4cb7)

## The Basics of Tempering
To temper an item, such as Battle Boots, you combine it with a rune in the cube. Runes range from 1 to 33, from El to Zod, each reflecting different enhancement levels.

## Understanding Stat Tiers
The system features stat tiers from 1 to 18. The tier an item lands on after tempering is determined by a unique three-dice roll mechanism.

## Dice Roll Mechanism
- **First Dice (Fixed Range):** Rolls a number between 1 and 6, setting a base for enhancement.
- **Second Dice (Rune-Dependent):** Rolls a number from 0 to 6. Higher-tier runes like Zod increase the probability of rolling higher numbers, but the increase is not linear – meaning lower-tier runes can still yield high rolls.
- **Third Dice (Varied Probabilities):** Also rolls between 0 and 6. Similar to the second dice, but with slightly different probabilities, adding an extra layer of unpredictability.
- **Sum Total:** The total of these three rolls determines the potential stat tier for the item.

## Assigning Stats
- **Tier Matching:** The total roll is matched to available stat tiers for the item.
- **Stat Allocation:** Stats are then assigned to the item. Higher roll totals generally give better stats, but the system allows for the possibility of exceptional enhancements at any rune tier.

## Mechanics for Enthusiasts
- **Rune Tier Influence:** Higher-tier runes like Zod slightly increase the chances of rolling high numbers. However, the difference isn't overwhelming – lower-tier runes like El still have a significant chance to yield excellent stats.
- **Stat Distribution Nuance:** The stat distribution favors higher roll totals, but it's not strictly linear. This non-linear distribution means that every tempering session holds potential surprises, with a variety of outcomes possible.

## Conclusion
The Tempering System in *Diablo 2 Spelunking* offers a nuanced balance between randomness and strategy, catering to various playstyles and strategies. Whether you’re experimenting casually or aiming for the best possible outcome, the system provides a unique and engaging experience with every attempt.

![Probability Comparison](https://github.com/SdxHex/D2Spelunking/assets/39488762/c9d1db67-da9c-4660-b81c-2a2e3062c6e8)

The image above illustrates the probability of rolling a 12 or higher using both low-tier and high-tier runes. It also shows the relative rarity of finding these runes. 

An interesting aspect of the tempering mechanics is the marginal difference in rolling an 18 between rune tiers. For example, using a Zod rune yields only about a 0.03% higher chance of rolling an 18 compared to an El rune, subtly emphasizing the balanced nature of the system.

### Simulation Results
The following table showcases results from simulated runs, comparing the chances of rolling an 18 and rolling 12 or higher with each rune:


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


*These results demonstrate that lower-tier runes like El can still be effective, making every tempering attempt a strategic decision.*



Scrum Master:
Emmett

Deconstruction of game details into actionable steps for purpose of code creation. Subject to multiple reiterations during the development purposes.

## Game Resources
Cards
- Cards are the player resource for the game, allowing immediate play from hand. However, future cards may involve a cost needing the use/discarding of a card in hand to play the selected card.
- One card is drawn from the deck each round start
  - Possible "mulligan" option to allow a full hand discard and redraw at round start
- Once used, a card is added to the Discard pile
- If the player's deck is empty, the discard pile is reshuffled into the deck,

Health
- Determining the combat result
- Each hit reduces health by the amount of damage done by the card/combo used
- Reaching 0hp immediately ends the fight
- Current plans allow for the option to heal outside of fights using a vendor, option for healing during fights being explored.

Block Meter
- Filled by playing Block cards
- Used for mitigating incoming damage from opponents
- Unknown if meter persists between combat rounds or is reset at each round start

Combo Meter
- Using combo's fill the Combo Meter
  - The bigger the combo, the faster it fills
- Chaining combo's increase the meter's value/multiplier
- Breaking a combo chain resets the Combo Meter

Spectacle Points (SP)
- A post-fight rating to determing the crowd's enjoyment
- Rating is calculated from combo's done in a fight (adding the used cards' SP value) and multiplying it with the combo meter
- Effects the player currency received after a fight

Currency
- Gained by completing fights
- Spectacle Points (SP) effect the payout, higher SP means higher payout
  - Current calculation is the square root of the fight's SP value, rounded to the nearest value of 5
  - sqrt(SP) -> Value rounded to nearest 5
- Used in Shop nodes to purchase cards/items/healing/etc.

## Game phases
- Game Start = Draw 4, health set to full, Combo and SP values set to 0
- Player Phase = Draw a card -> Play Card(s) -> Resolve Card(s) -> Discard Played Card(s) -> End Phase
	No limit on number of cards played (excluding cost and availability)
	Phase ends either when player has no cards left or they manually end the phase
- Enemy Phase = Determine Attack Sequence -> Attack Player
	Should the player see what the enemy is setting up before their phase?
	or Should the enemy "react" after the player's turns
- Fight/Combat Phase = Determine play order -> Check for Combos -> Resolve Combat 
- Repeat until one player reaches 0HP

## Combat Nuances

Blocking
- Split into 3 blocking zones for its respective attacking areas
  - Upper
  - Lower
  - All/Both (A stronger late-game card)
- Block > Attack (1 to 1 hit:block ratio) 
- Players can stack block cards to prevent/mitigate a chain of hit cards and/or damage
- Future cards might hit or block more than 1 time

"Positionals" 
- Characters/Cards can be in 3 states/target positions
  - 1 Neutral (Mid) - Standing normally - All Attack types can hit
  - 2 Prone (Lower) - On floor - High attacks miss, specific Low attacks gain bonus
  - 3 Airborne (Upper)- Knocked up in air - Low attacks miss, specific High attacks gain bonus
- Future cards may allow players change their own position

Combos
- Combo cards fill a "combo meter"
  - Chaining combo's increase the meter (reduced benefits after 4 combos)
  - Breaking a combo resets the meter
  - Need logic to check a card combo vs our set list, also to identify "best" or "selected" combo if multiple are flagged (i.e., sections of a combo chain could contain multiple smaller combo's either relevant or not relevant to the overall combo chain)

- **_Dev Question_** How should these work?
  - Should a player declare they are making a combo?
  - Does the player only play their card combos and the game checks if they created a combo chain
  - Should combo's happen on top of the standard card effects? 
    - e.g., Punch + Punch = Pummel, should the attack sequence do _"Punch, Punch, Pummel"_ or change the sequence into _"Pummel"_?

Status Effects
- Applied to characters via "card effects"
- Only 1 can be active at a time, applying new status overrides any existing status
- Currently aligns with changing character positionals, forcing the character into a specific positional stance for the round, or until the attacking player plays a card that changes the positional stance
  - Grapple, forced "Neutral" stance for both players
  - Juggled, forced "Airborne" stance for opponent
  - Grounded, forced "Prone" stance for opponent

Special Effecets
- Similar to "Status Effects" above, but extends to Player/NPC/Arena abilities that effect the combat
- Adds additional variables to the combat such as:
  - Card Burn
  - Buffs/Debuffs
  - Forced position changes
  - Custom combo/ Special attack
  - Environmental Hazzard(s)
- Currently unknown if the player will know of the specific effect until entering the combat
- Currently undecided if these are automatically applied or triggered by certain conditions

## Spectacle Points (SP) Generation
- A post-fight rating to determing the crowd's enjoyment
- Rating is calculated from combo's done in a fight (adding the use cards' SP value) and multiplying it with the combo meter
- Total SP = ComboSP * Combo Meter
- ComboSP = Sum total of each successful Combo's card SP value(s)

- **_Dev Note_** Current talks mentioned setting the combo meter to 0 on breaking a chain, resulting in the SP calculator defaulting to 0 after the game, we assume the intention is that the existing SP is still added as default and the more combo's chained together then multiplies the value. We advise keeping the Combo Meter at 1 so it can still produce a score.

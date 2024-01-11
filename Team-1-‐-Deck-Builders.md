Scrum Master:
Emmett

Deconstruction of game details into actionable steps for purpose of code creation. Subject to multiple reiterations during the development purposes.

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
Block > Attack (1 to 1 hit:block ratio) 
- Future cards might hit or block more than 1 time

"Positionals" - Characters/Cards can be in 3 states/target positions
- 1 Neutral (Mid) - Standing normally - All Attack types can hit
- 2 Prone (Lower) - On floor - High attacks miss, specific Low attacks gain bonus
- 3 Airborne (Upper)- Knocked up in air - Low attacks miss, specific High attacks gain bonus

Combo cards fill a "combo meter"
- Chaining combo's increase the meter (reduced benefits after 4 combos)
- Breaking a combo resets the meter
- Need logic to check a card combo vs our set list, also to identify "best" or "selected" combo if multiple are flagged (i.e., sections of a combo chain could contain multiple smaller combo's either relevant or not relevant to the overall combo chain)

## Spectacle Points (SP)
- A post-fight rating to determing the crowd's enjoyment
- Rating is calculated from combo's done in a fight (adding the use cards' SP value) and multiplying it with the combo meter
- Total SP = ComboSP * Combo Meter
- ComboSP = Sum total of each successful Combo's card SP value(s)
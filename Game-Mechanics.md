Mechanics for the Card Game element of the game

<details>
<summary> 

## List of resources 
</summary>

* Your HP: Amount of damage you take before you concede the fight
* Your opponent's HP: The amount of damage your opponent can take before they concede the fight
* Combo meter: number of combos you have played in succession. 
> * The combo meter increases by one when you successfully land a combo. 
> * When you land 3 of the same combo in a row, you get an extra 3 combo points added to your meter
> * When you land a 4th of the same combo in a row, your combo meter is halved, rounded down.
> * If a card is played outside of a combo. Your combo meter goes to 0. 

*SP (Spectacle Points): A point system to represent how ‘enjoyable’ a fight was to watch, used as the primary scoring system. 
> * Each card will have a number of SP associated with it. 
> * SP are calculated by adding up the SP on each card in a combo, and multiplying it by the combo meter and adding it to your current score. 

</summary>
</details>

***

<details>
<summary> 

## Card List

</summary>

Type of Card | Title | Position | Damage/Heal | Draw/Discard | Spectacle Points | Extra effect |
-- | -- | -- | -- | -- | -- | --|
Attack | Punch | Upper | 2 | 1 | 10 | -|
Attack | Kick | Lower | 5 | -1 | 10 | -|
Block | Upper Block | Upper | - | -1 | 0 | Ends turn |
Modifier | Throw | - | - | - | 10 | Puts enemy in air until the end of turn |
Modifier | Trip | - | - | - | 10 | Puts enemy in floor until the end of turn |
Attack | Headbutt | Upper | 10 | 1 | 30 | Deals 2 damage to yourself |
Block | Lower Block | Lower | - | -1 | 0 | Ends turn |
Block | Full Block | Upper/Lower | - | -2 | 0 | Ends turn |

</summary>
</details>

***

<details>
<summary> 

## Combo List

</summary>

Title | Card 1 | Card 2 | Card 3 | Card 4 | Effect - Damage | Effect - Draw | Effect - SPs | Effect - Other|
-- | -- | -- | -- | -- | -- | -- | -- | --
Pummel | Punch | Punch | - | - | - | 1 | 10 | -
Machine Gun Kicks | Kick | Kick | Kick | - | - | - | 20 | Combo x 2
Brain Cell Killer | Headbutt | Headbutt | Headbutt | - | 10 | - | 20 | Ends turn and all block cards discarded
... And stay there | Throw | Kick | Kick | - | - | - | 20 | Opponent doesn't land on there turn
Simple Combo | Punch | Punch | Block | - | - | -1 | 10 | Ends turn
Can't touch this | Block | Block | Block | - | - | - | 20 | Ends turn |

</summary>
</details>

***

<details>
<summary> 

## Flowchart Of Core Gameplay Loop

</summary>

![Untitled Diagram drawio](https://github.com/Teicsoft/SpectacleCardGame/assets/4244864/88cc63f6-93ea-48b9-99e8-c3324b097c6f)

A flowchart of the main gameplay loop
[Link to Original flowchart file, editable on drawio](https://drive.google.com/file/d/1vo9kHDXwtBaCDfIfbHLKpZxeRDveMFuT/view?usp=sharing)


</summary>
</details>
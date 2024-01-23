Mechanics for the Card Game element of the game

<details>
<summary> 

## List of Mechanics 
</summary>

# Resources

* Your HP: Amount of damage you take before you concede the fight

* Your opponent's HP: The amount of damage your opponent can take before they concede the fight

* Combo meter: number of combos you have played in succession. 
> * The combo meter increases by one when you successfully land a combo. 
> * When you land 3 of the same combo in a row, you get an extra 3 combo points added to your meter
> * When you land a 4th of the same combo in a row, your combo meter is halved, rounded down.
> * If a card is played outside of a combo, your combo meter decreases by 2^n, where n is the number of cards played since the last combo. 

* SP (Spectacle Points): A point system to represent how ‘enjoyable’ a fight was to watch, used as the primary scoring system. 
> * Each card will have a number of SP associated with it. 
> * SP are calculated by adding up the SP on each card in a combo, multiplying it by the combo meter and adding it to your current score.

* Block: Number of hits the player can block in the enemy phase

* Currency: Outside of battle, you can buy things in the shop using the currency you gained on the way. The currency is calculated by getting the sqrt(SP) at the end of the match, rounded to the nearest 5. 

# Game Phases
* Starting Phase:
> * Player draws 4 cards to their hand from the deck. Their HP meter is full. They have 0 combo and 0 SP

* Player Phase: This is when your character plays their cards.
> * At the beginning of the turn, you draw to 4 cards in hand from the deck.
> * When a card is played, it goes to the discard pile. 
> * The player phase ends when they cannot play any more cards or when they choose to.
> * There is no limit on how many cards to play in a turn, as long as they are in hand and the player has the cost.  

* Enemy Phase: This is the phase where the opponents attack
> * The opponent will randomly perform a move pulled from a list of moves specific to that enemy type.
> * This can be either: Attack, Block, Effect or Combo(High level) 
> * If the enemy blocks a move from a combo, the combo no longer takes effect. 

# Other Effects

* Status effects: Only one can be applied at one time. The new status effect overrides the previous effect. 
> * Grapple: An effect that, if applied by you or your opponent, both gain the effect of grappled.  
> * Juggled: Applied to the opponent. The opponent is in the air for the remainder of the round or if pulled back down by the player. 
> * Grounded: Applied to the opponent. The opponent is prone for the remainder of the round or if pulled back up by the player. 

* Blocking: Playing a block card increases your block number by the number denoted on the card. 
> * A card can block either upper attacks, lower attacks, or both (Stronger late-game cards).
> * During the enemy phase, while the block number is greater than 0, it negates 1 hit, and the block number decreases by 1. 

* Healing: Adds to HP
> * Healing between fights: Purchase wine from shops along the way, which act as health potions
> * Healing during fights

* Stunned
> * If an enemy has block, it removes all block
> * If an enemy doesn't have block, enemy loses next turn

</summary>
</details>

***

<details>
<summary> 

## Card List

</summary>

Type of Card | Title | Position | Damage/Heal | Draw/Discard | Spectacle Points | Extra effect |
-- | -- | -- | -- | -- | -- | --|
Attack | Punch | Upper | 2 | 1 | 10 | - |
Attack | Kick | Lower | 5 | -1 | 10 | - |
Attack | Gladius | Upper | 7 | -1 | 15 | - |
Attack | Headbutt | Upper | 10 | 1 | 30 | Deals 2 damage to yourself |
Attack | Reckless Open / _Plot Twist_ | Upper | 10 | -3 +3 | - | Stuns Enemy |
Attack | Judo Throw | Upper | 1 | 10 | - | 3x Damage and SP against Grappled opponent |
Attack | Grapple | Upper | - | - | 10 | - | Grapples opponent |
Attack | Gallic Suplex | Upper | 8 | -1 | 35 | Can Only Target Grappled Opponents |
Attack | Lariat / _Secretariat's Lariat_ | Upper | 3 | 1 | 20 | Grounds opponent. If target is blocking: Cancelled and target gets 2x damage buff |
Attack | Flying Cross Body | Upper/Lower | 3 | 15 | - | Hits up to 3 targets, SP multiplied by targets, damage divided by targets |
Attack | _Calling Card_ | Upper | 3 | 1 | 25 | If this attack kills an enemy, the card permanently gains +1 attack and +5SP. |
Attack | Dropkick | Lower | 3 | 0 | 10 | Grounds user |
Attack | _Leave It To Chance_| ?| ? | ? | ? | Discard a card and then draw a card. If it is an attack, play it automatically. |
Modifier | Throw | - | - | - | 10 | Puts enemy in air until the end of turn |
Modifier | Trip | - | - | - | 10 | Grounds until the end of turn |
Modifier | Spartackle| - | - | - | 10 | x2 Damage on Grounded Enemy |
Modifier | Kip Up /_Handspring_ | - | - | - | 15 | Removes Grounded on next attack |
Modifier | Showoff | - | 5 | -1 | - | Heal. Double SP on next combo |
Modifier | _Dramatic Tattoo Reveal_ | - | - | - | 15 | Reduce attack of all enemies by 25% next turn. | 
Modifier | _Shout Your Move Name_| - | - | - | 5 | All enemies gain 1 block. Gain 10 SP on subsequent cards played this turn. |
Modifier | _Swear Vengeance_| - | - | - | 10 | Pick an enemy. Deal 25% extra damage and gain 5 SP from attacks used on this enemy this turn. |
Block | Upper Block | Upper | - | -1 | 0 | Add 1 upper block |
Block | Lower Block | Lower | - | -1 | 0 | Add 1 lower block |
Block | Full Block | Upper/Lower | - | -2 | 0 | Add 1 upper and lower block |
Block | _Come Closer_ | Upper/Lower | - | - | 0 | If an enemy attacks you this turn, deal 5 damage and gain 10SP. |
Draw | Kiss the Ring | - | - | 4 | 0 | - |
Draw | Blood on the Sand | - | - | 6 | 20 | Deal 5 damage to yourself |
Draw | Please the Crowd | - | - | - | - | At end of turn: 20 SP + 2 Cards per enemy defeated |
Draw | _Ominous Choir Swell_ | - | - | - | ? | Draw a card for every airborne and grounded enemy |
Draw | _Desperate Struggle_ | - | - | 4 | 5 | Discard your hand and draw 4 cards. Deal damage to EVERYONE equal to number of cards discarded.|

CARA'S CRAZY KARD CONCEPTS KORNER

These are card concepts I am throwing out that vaguely match the flavour of the card name. Don't even know if they are combos or cards. I'm not adding specific values because they would probably be unbalanced anyway, so feel free to tinker with these or consign them to the Sewers.

_Spotlight_ - Remove (?) block. Gain (?) SP per block removed <br>
_Cartwheel_ - Draw (?) cards. Gain (?) SP. <br>
_Gratuitous Backflip_ - Can only be played if you took no damage last turn. Gain (?) SP and draw (?) cards. <br>
_Vogue_ - Gain (?) SP. If you played a combo this turn, play this card again. <br>
_Soliloquy_ - Ground an enemy. Gain (?) SP per card played this turn. <br>
_Theme Music_ - For the next (?) turns, draw (?) extra card(s) during draw phase. <br>
_Dramatic Pause_ - Your next combo this turn is (played twice?) (double SP value?) <br>
_Crying_ - Lose (?) SP. Gain (?) Block. <br>
_Double Down_ - Draw a card and immediately play it twice. <br>
_Recite Poetry_ - Draw (?) cards, Stun (?) enemy. Gain or lose SP randomly within a range (e.g., -5 to +5) <br>
_Come Closer...._ - Inflict Airborne on an enemy that attacked you last turn. Gain (?) SP. <br>
_Flashback_ - Choose a card you played last turn from your discard. Play it immediately. <br>
_Animal Companion_ - Gain (?) SP. Add the Heroic Sacrifice card to your hand next turn. <br>
_Heroic Sacrifice_ - Block (?) attacks this turn. Gain (?) SP. Both Animal Companion and this card are removed from your deck for the remainder of this battle. <br>
_Improvise_ - Add a random card to your hand. It's worth (x?) SP this turn. <br>
_Recurring Motif_ - Gain (?) SP. This card gains (+?) SP PERMANENTLY for the rest of the campaign. <br>
_Incite Riot_ - Lose (?) SP. Randomly ground or inflict airborne on (?) enemies. <br>
_Redemption Arc_ - Deal (?) damage to an enemy. Do (?) more damage if you lost SP this turn. <br>
_Blindfold_ - Your next (attack? combo?) does no damage but gains (x?) SP. <br>
_Shotcaller_ - Deal (?) damage to an enemy. Your next attack will inflict (Airborne/Grounded) on that enemy. <br>
_Ting!_ - Can only be played after a combo. Draw (?) cards. <br>
_Impromptu Musical Number_ - Gain (?) SP and draw (?) cards. You cannot play attacks for the remainder of the turn. <br>
_Exposition_ - Remove (?) block from yourself. Draw cards equal to block removed. <br>
_Mental Math_ - Deal damage to (?) enemies equal to the number of cards drawn + discarded this turn + number of enemies remaining. <br>
_Are You Not Entertained_ - Gain (?) SP per enemy grounded, stunned or made airborne this turn. <br>
_Play Possum_ - Gain (?) block. You cannot gain SP for ther emainder of the turn. <br>
_Previously Unrevealed Grappling Hook_ - Gain (?) SP, deal (?) damage to an enemy, (+?) if they are grounded or airborne. <br>
_Dervish_ - Deal (?) damage to all enemies. <br>
_Vexing Grin_ - Deal (?) damage to an enemy. (add? multiply) damage based on your current Block. <br>
_Reveal Demonic Heritage_ - Every attack plaed this turn deals (+?) damage. Every card played this turn reduces your SP by (?). <br>
_Double Down_ - Play only after playing the same card twice in a row this turn. Deal )?) damage to an enemy and gain (?) SP. <br>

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
Machine Gun Kicks / _All Roads Builder_ | Kick | Kick | Kick | - | - | - | 20 | Combo x 2
Brain Cell Killer / _The Antithinker_| Headbutt | Headbutt | Headbutt | - | 10 | - | 20 | Ends turn and all block cards discarded
... And stay there / _Per Aspera Ad Astra_ | Throw | Kick | Kick | - | - | - | 20 | Opponent doesn't land on their turn
Simple Combo / _Another Day Another Denari_| Punch | Punch | Block | - | - | -1 | 10 | | [this should be an illegal combo]
Can't touch this/ _Hadrian's Wall_ | Block | Block | Block | - | - | - | 20 | |
Ragdoll / _Overwhelm_ | Throw | [Attack] | Slam | [Attack] | - | - | 40 | Stuns Enemy |
Footwork / _Is It The Sandals?_| Trip | Kick | Slam | Kick | - | - | 100 | x4 Damage |
_Through Hardship, These Scars_ | Block | Block | Attack| - | - | - | 20 | Gain additional SP equal to damage taken this turn. Gain 1 block next turn. |
_Ides Of March_ | ?| ?| ?| - | - | - | ?| Pick an enemy. Deal all other enemies' combined attack damage to them. |


</summary>
</details>

***

<details>
<summary>

## Card Drafting

</summary>

When card drafting happens, the player will be given the option between 3 different "Packs"

Packs are a collection of 1 or more cards that are added to the players' deck

Packs are made of either 1 card multiple times, or 2 cards that work together plus 1 wildcard

* Packs List

>* Lariat 2-3
>* Dropkick 2-3 / Kip Up 1-2
>* Trip 1-2/ Slam 1-2
>* Grapple 1-2/ Gallic Suplex 2-3
>* Gladius 2-3
>* Headbutt 2-3
>* Reckless Open 1-2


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
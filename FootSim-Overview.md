# FootSim Overview

## Match
This is the meat of the game, and the only part that is currently implemented. It's the fun part where the players run around and try and score goals
(match.py)

### Match Mechanics
The nitty gritty of how the game is computed and player actions are determined.
(match.playMatchTurn())

#### Grand Observer
Analyzes the player and ball interactions, and sets flags on the player to instruct their behavior

#### Field Player
Chooses and action to take for this turn, depending on flags set by Grand Observer, the HomePosition of player, ball attributes, etc.

#### Ball
Finally, the ball position is computed an a few key details are stored.

## Other UI
I'll build this out if other people become interested in the game, otherwise I'd prefer to spend my time making the gameplay slicker



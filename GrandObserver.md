# GrandObserver
(Called in Match, FieldPlayers depends on it to make good decisions)
Requires the two playing teams and the ball.

## Analyze
1. Finds the closest defender to the ball and sets that player's chargeToBall attribute to True
1. Finds the closest defender who is behind the ball and sets that player's chargeToBall attribute to True
1. Identifies attackers who are not good passing targets, either are covered or blocked.
1. Identifies attackers who are offsides
1. If a player is not offsides, covered, or blocked, they are added to the openPlayers array
1. Sets defensive marking assignments
1. Identifies the closest attacker to the ball and sets that player's chargeToBall attribute to True


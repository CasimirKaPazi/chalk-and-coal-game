# Chalk & Coal

An abstract strategy board game for 2 players.

[Play](https://casimirkapazi.github.io/chalk-and-coal-game/)

Each player has 30 stones and moves by swapping them. The first player to have no move left looses. Exact rules below.

Two things make the game interesting:

1. Since some moves are available for both players, it isn't always clear whom a move benefits.
2. A token that allows the holder to move twice, called the *gemstone*, as a novel element to neutralize first mover advantage. Given to the second player, it allows them to move twice in a row, thereby gaining the first mover advantage. Afterwards the stone moves to the other player to be used again. However, either player can activate it. The consideration of when to use it is a major strategic element.

# Rules

- **Board** - 60 places in a hexagonal layout, 12 rows of 5. Every place holds a stone: 30 chalk (white) in the top half, 30 coal (black) in the bottom half. Chalk's side is the top edge, coal's side the bottom edge.
- **Active** - stones A stone is active if an unbroken chain of its own colour connects it to its side. Only active stones can move. Inactive stones are shown in grey.
- **Move** - Swap one of your active stones with an opponent's stone on a straight line from it, in any of the three directions and at any distance. Along the line the colour may change only once: first your stones, then the opponent's, up to the one you take. A move may not just swap back the two stones of the move before.
- **Turns** - Chalk begins. Coal begins with the gemstone.
- **Gemstone** - On your turn, before moving, you may play the gemstone. If you hold it, you move twice in a row, then it passes to your opponent. If you don't hold it, you skip your turn, your opponent moves again, and the gemstone comes to you. A turn cannot be skipped right after a skip.
- **End** - The game ends when a player is powerless. A player is powerless when they have no more legal move left, or when their active stones can no longer bridge the gap to any of their cut-off stones. A powerless player loses.
- **Draw** - If both become powerless with the same move, the player with more active stones wins; the gemstone counts −½, so an equal count goes to the player without it.
- **Round limit** - The game lasts at most 60 rounds of two moves each (120 moves; a skipped turn does not count, each move of a double move does). If no one is powerless by then, the game is decided by the draw rule.

# License and notes on copying

Code under AGPL v3 or later.

Game idea and rules without license (CC-BY if you need one for legal reasons). HTML has been written by AI (Claude) for the most part. The game itself (concept, ideas, rules, etc.) is 100% human made.

For the unlikely case that anyone wants to sell this game in any form, then please contact me beforehand and share some of the profits. Selling versions of this game out of plastic or printed cardboard is highly illegal and shall be punished by contempt and ridicule.

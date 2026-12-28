# PokéBomba 1.0

A 7×7 fictional energy-orb arena, two hearts each. One orthogonal move, charge orb, or wait per alternating action. Orb timer ticks after each action and reaches zero after four subsequent actions; a cross of game tiles lights up, crates vanish, orbs trigger in chain. Walls and crates block game effects. One active orb per player. Each ring closes after actions 18, 26, 34; unprotected players outside are eliminated. Tie when both lose hearts, or for double ring elimination compare pre-close hearts then closeness to center then crates destroyed. Rematches alternate starter, both avatars use identical rules.

AI: random legal (easy), occasional randomness and 2-ply evaluation (normal), 4-ply alpha-beta search (hard). Node tests for legality, countdown, duplicate prevention, chain, damage, obstruction, ring closure and termination. Seed 265132:
- 2,400 random mirror duels: side A 1,154 wins, B 1,157 wins, 89 draws; first mover 1,095 wins, second 1,216, 89 draws. Mean 16.51 actions.
- 300 Normal/Easy: 260/33/7.
- 400 Hard/Normal: 192/134/74. Moderate performance difference, not a human skill estimate.
Fan prototype, personal/noncommercial. Original Pokémon sprite artwork reused from user's PokeDuelo project. No music, paid services or dependencies.

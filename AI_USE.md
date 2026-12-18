# How AI was used to build Baron Steal Arena

Baron Steal Arena is a 2-minute browser mini-game for the Cloud9 x JetBrains: Sky's The Limit Hackathon 2026. Play it at https://sooncoca.github.io/baron-steal-arena/ and watch the demo at https://www.youtube.com/watch?v=VbtpuZONkFM

## The idea
The most electric moment in a League of Legends match is the Baron steal: one jungler, one Smite, a split second that flips the game. I used AI to explore how to turn that moment into a complete fan mini-game — five Baron fights, one Smite each, against an AI jungler with a hidden, randomized Smite threshold.

## Where AI helped
- **Game design:** balancing the risk/reward of the steal. If the enemy AI always Smites at the same HP, the game is solved in one round, so the threshold is randomized every fight and team DPS escalates across rounds.
- **Code generation:** the entire game is a single dependency-free HTML/CSS/JavaScript file with original SVG artwork, WebAudio sound effects, keyboard/touch controls, streaks, grades, a local leaderboard, and a captioned demo mode for recordings.
- **Playtesting logic:** simulating steal timings to tune scoring — closer steals earn more, a perfect steal (≤150 HP left) earns a bonus, and streaks build toward an S grade.
- **Demo production:** a canvas-based demo recorder page renders a captioned 38-second gameplay video from the same game logic.

## What I learned
Small timing games live or die on feedback. The striped Smite zone on the HP bar, the AI jungler's warning callout, and the perfect-steal flash all exist to make a single button press feel dramatic. AI was a genuine creative partner here: it proposed mechanics, wrote and debugged code, and helped verify the full game loop end to end.

Unofficial fan-made project. Original artwork and code; no game assets are used.

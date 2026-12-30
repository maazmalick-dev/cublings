# Cublings

[![Cublings, five 3D puzzles in one game](cublings.jpg)](https://cublings.online)

Cublings is a free 3D puzzle game with five different puzzles. It runs in the browser, without a download and without a sign in, in English and Urdu.

**Play it here: [cublings.online](https://cublings.online)**

This folder does not hold the source of the game. It holds what may be useful to others: some facts about it, and the numbers of our tests with water sort and screw puzzles.

## The five puzzles

| Puzzle | What you do |
| --- | --- |
| [Cube Flight](https://cublings.online/games/cube-flight) | Tap a cube and it flies off where its arrow points. Only a cube with a free way gets out, so the order counts. |
| [Bolt Shop](https://cublings.online/games/bolt-shop) | Turn out the bolts and sort them into boxes by color, until the last plate has fallen. |
| [Potion Pour](https://cublings.online/games/potion-pour) | Pour potions until every bottle holds a single color. |
| [Color Gates](https://cublings.online/games/color-gates) | Slide blocks across the board and out through the gate of their color. |
| [Pixel Parade](https://cublings.online/games/pixel-parade) | Send Cublings around a picture. Each of them clears the pixels of its own color. |

Two players can also [race each other](https://cublings.online/duels) on the same puzzle. All it takes is a link.

## Can every water sort puzzle be solved?

No. This table shows how many of 1,000 puzzles have a solution when chance mixes the colors, with four layers in each bottle.

| Colors | 1 empty bottle | 2 empty bottles | 3 empty bottles |
| --- | ---: | ---: | ---: |
| 4 | 489 | 1,000 | 1,000 |
| 6 | 130 | 1,000 | 1,000 |
| 8 | 20 | 1,000 | 1,000 |
| 10 | 2 | 1,000 | 1,000 |
| 12 | 0 | 995 | 1,000 |

For every field a program looked for a way through 1,000 puzzles. If it did not find one, it went on until it had seen every position that can be reached. So each answer is certain, and no puzzle was left open.

More about it: [Can every level be solved?](https://cublings.online/guides/can-every-level-be-solved)

## Which rule helps in water sort puzzles?

An invented player followed a single rule and left everything else to chance. It played 1,000 puzzles with eight colors and two empty bottles, each of them 20 times. All of these puzzles can be solved.

| Rule | Games won out of 100 |
| --- | ---: |
| The three best rules together | 80 |
| Empty bottle for the most common color | 67 |
| Think one pour ahead | 63 |
| Look at what comes up | 59 |
| Empty the lowest bottle first | 40 |
| Finish bottles first | 36 |
| Never split a color | 35 |
| Save the empty bottle | 35 |
| Any pour, by chance | 35 |

Two kinds of help, measured without any rule:

| Help | Games won out of 100 |
| --- | ---: |
| Without help | 35 |
| With taking back three pours, up to four times | 49 |
| With one more empty bottle | 96 |

More colors make a puzzle harder much faster than one would think:

| Puzzle | By chance | With three rules |
| --- | ---: | ---: |
| 5 colors, 2 empty | 92 | 99 |
| 8 colors, 2 empty | 35 | 80 |
| 12 colors, 3 empty | 51 | 97 |

The rules one by one, with pictures: [How to solve water sort puzzles](https://cublings.online/guides/how-to-solve-water-sort-puzzles)

## And in screw puzzles?

Levels 10 to 200 of Bolt Shop, each of them played 40 times for every way of playing. Two boxes are open, and five bolts can wait.

| Way of playing | Levels won out of 100 |
| --- | ---: |
| Boxes first, then the plate that hides the color | 99.9 |
| Boxes first, then the plate with the fewest bolts | 97 |
| Only the plate with the fewest bolts | 87 |
| Any bolt, by chance | 82 |
| Boxes first, then the color of the next box | 81 |
| Boxes first, then any bolt | 79 |

What an extra waiting place is worth, compared with a better habit:

| Waiting places | Levels won out of 100 |
| --- | ---: |
| 5 places, by chance | 82 |
| 6 places, by chance | 89 |
| 7 places, by chance | 92 |
| 5 places, one plate after the other | 97 |

More about it: [Screw puzzle tips](https://cublings.online/guides/screw-puzzle-tips)

## Files

All tables are in the folder [data](data) as CSV files.

You may use the numbers in articles, videos and lessons. Please name the source with a link to the guide they come from. Pictures, a film and texts about the game are on the page [Press kit](https://cublings.online/press).

## How the game is made

Cublings is made with Flutter. A small program written in Dart draws the 3D figures, there is no game engine behind it. All levels come out of a program that solves each of them once or builds it backwards, so there is always a way. Level 20 is the same for everybody.

Questions and mistakes you have found: the address stands on the page [About](https://cublings.online/about).

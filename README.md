# Color Tone

A fast-paced colour game programmed in Processing, based on the Stroop effect, and my first ever coding project!

Click **[here](https://josephpri.github.io/Color-Game/)** to play it in the browser (via GitHub Pages).

<p align="center">
  <img src="docs/screenshots/gameplay.gif" alt="Gameplay" width="400">
</p>

<p align="center">
  <img src="docs/screenshots/intro.png" alt="Title screen" width="32%">
  <img src="docs/screenshots/game.png" alt="A round in progress" width="32%">
  <img src="docs/screenshots/gameover.png" alt="Game over screen" width="32%">
</p>

## Features

- **Stroop-effect gameplay:** a colour word appears in a random colour, and you decide whether the word matches the colour it's written in.
- **Beat the clock:** each round gives you about a second, and one wrong answer ends the run.
- **Score tracking:** keeps your current score and your best run.
- **Mouse or keyboard:** click the top or bottom half of the screen, or use the arrow keys.

## Technical details

- **Balanced rounds:** each round flips a coin to decide whether the word and colour should match, then picks from parallel word and colour arrays. Without this, only 1 in 6 rounds would match.
- **Screen state machine:** the intro, game and game over screens are separate modes, and the main loop just runs whichever one is active.
- **Custom buttons:** the play and home buttons are built with PShape contours, so the icons are cut out of the button and it highlights on hover.
- **Animated background:** a 71-frame gradient animation loops behind every screen.
- **Sound:** background music and sound effects for correct answers and game over, using the Minim library.

> ## Web version
> Processing runs on Java, so it can't run in a browser. I used Claude to port it to [p5.js](https://p5js.org/), which is the JavaScript version of Processing, allowing it to be playable in a browser. Minim doesn't work in the browser, so the web version plays sound with the browser's built-in audio instead. The `.pde` files are the original source.

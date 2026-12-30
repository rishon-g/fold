# FOLD

An origami puzzle game. You get a sheet of paper and a target shape, and you fold one into the other.

**[Play it in your browser](https://foldwise-silk.vercel.app)**

It works on a phone or a computer, and there is nothing to install.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/rishon-g/fold@main/media/trailer.mp4"><img src="media/trailer.gif" width="640" alt="Clips from the FOLD trailer" /></a>
</p>

<p align="center"><a href="https://cdn.jsdelivr.net/gh/rishon-g/fold@main/media/trailer.mp4">Watch the full trailer with sound (49 seconds)</a></p>

## How it plays

Drag the paper across a crease to fold it. Each level has a small note showing the shape to make and a limited number of folds to get there. Every level also has a par, which is the fewest folds that can solve it.

<p align="center">
  <img src="media/fold.gif" width="300" alt="Solving level 20 in three folds" />
</p>

- 130 levels in 8 chapters, each with its own scenery
- a masterpiece at the end of every chapter, where the sheet turns into a real origami figure like a boat or a crane
- a new Daily Fold every day, with a leaderboard
- daily leagues, streaks, and a shop full of papers to fold with

## Screenshots

<p align="center">
  <img src="media/home.png" width="200" alt="Home screen with the Sakura paper" />
  <img src="media/level.png" width="200" alt="A level in the Lotus Pond chapter" />
  <img src="media/masterpiece.png" width="200" alt="Folding the crane masterpiece" />
  <img src="media/shop.png" width="200" alt="The paper shop" />
</p>

## How it's built

FOLD is plain JavaScript drawn on canvas and built with Vite. Most of the sound is made in code with the Web Audio API. The leaderboards run on Vercel functions with a Redis database, and the iPhone and iPad version wraps the same game with Capacitor. A solver checks every level to make sure it can be finished and that its par is right.

## Source code

The source is private. This repo only has the demo link, the trailer and screenshots.

© 2026 Rishon Ghosh. All rights reserved. The game, its art, sounds and levels may not be copied or reused without permission.

---
title: Wordle in Shell
section: projects
order: 2
excerpt: Play Wordle in your shell. No install, no gems, no dependencies.
image: /assets/images/projects/wordle/demo.gif
card_image: /assets/images/projects/wordle.jpg
alt: A game of Wordle played in a terminal
header:
  og_image: /assets/images/projects/wordle/ruby.jpg
links:
  - label: Play it
    url: https://deepakmahakale.com/wordle/
  - label: View on GitHub
    url: https://github.com/deepakmahakale/wordle
status: Live
built_with: [Ruby, Bash]
started: January 2022
gallery:
  - url: /assets/images/projects/wordle/ruby.jpg
    image_path: /assets/images/projects/wordle/ruby.jpg
    alt: A finished game in the Ruby version
    title: Ruby
  - url: /assets/images/projects/wordle/bash.jpg
    image_path: /assets/images/projects/wordle/bash.jpg
    alt: A finished game in the Bash version
    title: Bash
---

Wordle, right in the terminal. One line starts a game, with nothing to install:

```console
ruby <(curl -fsSL https://deepakmahakale.com/wordle/wordle.rb)
```

No Ruby? There's a pure Bash version too, which runs on Bash 3.2+ (stock macOS and Linux):

```console
bash <(curl -fsSL https://deepakmahakale.com/wordle/wordle.sh)
```

## Features

- **A daily puzzle** that counts towards your stats: games played, win %, current and max streak.
- **Practice mode** (`--practice`): a random word, as often as you like, with no stats.
- **A colour-coded keyboard** that shows which letters are in the word, in the right place or out.
- **A shareable result** with the emoji grid, ready to copy to the clipboard or tweet.

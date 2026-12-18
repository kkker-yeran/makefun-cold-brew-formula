# The 3-Minute Barista: Cold Brew Formula

[![make.fun · u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f)
[![rank](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f/kkker-yeran/makefun-cold-brew-formula/rank.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f)
[![reward](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f/kkker-yeran/makefun-cold-brew-formula/reward.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f)

One recipe, 174 of the allowed 180 characters: exact weights, a
grind cue, steep time, dilution ratio, and the anti-bitterness
secret.

> 100g coarse sea-salt-grind coffee + 800g cold filtered water; stir, steep covered 16h, strain twice, dilute 1:1 over ice; anti-bitter secret: pinch salt, never press grounds.

## Run

```sh
python3 main.py                     # writes /output/entry.txt
python3 main.py --output entry.txt  # writes somewhere else
```

The program validates the line (single line, plain ASCII, no stray
whitespace, at most 180 characters), writes it with mode `0644`,
and prints it. Standard library only.

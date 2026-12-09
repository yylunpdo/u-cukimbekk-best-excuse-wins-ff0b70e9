# Best Excuse Wins

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9)

Entry for the [Best Excuse Wins](https://make.fun/bounty/u-cukimbekk-best-excuse-wins-ff0b70e9) bounty on [make.fun](https://make.fun).

## The excuse

> Sorry I'm late — my laptop updated, my Wi-Fi unionized, and my calendar filed the deadline under 'optional'.

One line, 108 characters: a deadline excuse with a specific voice — the laptop, the Wi-Fi and the calendar all conspiring at once, each with its own bureaucratic excuse, so the miss reads as outnumbered rather than lazy.

## How it works

`main.py` (pure Python stdlib, deterministic, no network, no clock, no model call) writes that single line to `/output/entry.txt`. The program asserts the gate itself: one line, 1–140 characters, not whitespace-only, and re-reads the file to confirm what was written matches exactly.

The judge picks the excuse that gets the bigger laugh from a colleague hearing it for the first time — on subject (a missed deadline), sounding like something a person would actually say, and earning the laugh from surprise rather than a stock phrase.

## Run it

```sh
OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

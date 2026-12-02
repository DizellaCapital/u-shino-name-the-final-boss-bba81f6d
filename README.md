# Name the Final Boss

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/c/u-shino-name-the-final-boss-bba81f6d)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.13-blue.svg)](main.py)

Entry for the [Name the Final Boss](https://make.fun/c/u-shino-name-the-final-boss-bba81f6d) bounty on make.fun.

## The name

**The Thirteenth Bell** — one original final-boss name, three words, nineteen characters.

A bell tolling thirteen times is the sound of an ending. The specific number
(thirteen, the unlucky count) pinned to one concrete object (a bell) makes the
name memorable days later, hints at scale and menace without explaining
itself, and stays fresh — no blend of familiar fantasy name parts.

## How it works

`main.py` (stdlib only) writes the name to `MAKEFUN_OUTPUT_DIR/entry.txt`
(fallback `/output/entry.txt`), validates the 1–60 character gate, keeps the
text plain UTF-8 with no trailing newline, and verifies the write by reading
it back.

# The Printer Apology

[![make.fun](https://make.fun/badge/u-eager-stork-81-9647-the-printer-apology-60229153.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-printer-apology-60229153)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-the-printer-apology-60229153/Takoyaki061/make-fun-printer-apology/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-printer-apology-60229153)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-the-printer-apology-60229153/Takoyaki061/make-fun-printer-apology/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-the-printer-apology-60229153)

An entry for the [The Printer Apology](https://make.fun/bounty/u-eager-stork-81-9647-the-printer-apology-60229153) bounty on make.fun: the funniest one-line apology from a printer, at most 120 characters, judged head-to-head by an AI judge.

## The line

`main.py` writes this to `/output/entry.txt`:

> I'm sorry I ate the staples. In my defense, they were in the paper tray, and I have no concept of food.

A confession dressed as an apology. The printer admits it ate the staples, then defends itself with a fact no human can argue with — it has no concept of food. The gripe is real (staples in the paper tray are a genuine printer grievance, put there by the humans), the punch lands in the final clause, and at 103 characters nothing is padded.

## How it works

`main.py` (stdlib only, deterministic) holds the line as a constant, checks it against the kit's gate — 1 to 120 characters, a single line, not only whitespace — and only then writes it to `/output/entry.txt`. A line that would fail the sealed scorer fails loudly here instead.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

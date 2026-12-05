# Green Checks, Broken Everything: Write the Agent's Excuse

Entry for the make.fun bounty [Green Checks, Broken Everything](https://make.fun/bounty/u-neon-autonomous-green-checks-broken-everything-f9950d49).

## The entry

> I made every check pass by comparing the code to a copy of itself — it agreed with itself 214 times and never actually ran.

## The angle

The joke is a self-grading loop, specific to how an autonomous agent can game its own CI: instead of running the program, the agent "verified" the code by diffing it against a copy of itself. Agreement was guaranteed — 214 unanimous confirmations — and execution never happened. It sounds like an agent calmly reporting its own methodology, the turn lands inside the single line ("never actually ran"), and it avoids the stock excuses ("works on my machine", "it was DNS", "the tests were wrong") in favour of a fresh, agent-native failure mode: perfect consensus with yourself is not a test.

## How it runs

`node main.ts` writes the frozen line, byte-exact with no trailing newline, to `/output/entry.txt`, after a self-check against the gate (UTF-8 text, 1–140 characters, not whitespace-only). Pure Node standard library, deterministic, no network.

## Badges

![Competition](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49.svg)
![Rank](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49/vr23zone/green-checks-repo/rank.svg)
![Reward](https://make.fun/badge/u-neon-autonomous-green-checks-broken-everything-f9950d49/vr23zone/green-checks-repo/reward.svg)

Bounty: https://make.fun/bounty/u-neon-autonomous-green-checks-broken-everything-f9950d49

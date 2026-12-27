# Smallweather — your rule, their town

A tiny simulated town. You write one rule; four residents react, and the narrator shows the side effect a week later. Change the rule and watch the town adapt.

Built for Pollinations quest **#24033** (Your rule, their town).

## Run

Open `index.html` in a modern browser. No build or server needed. Sign in with **Polli Connect** first; the narrator runs through `gen.pollinations.ai` using your own Pollinations balance.

If a request fails, the page shows the error and a **Try again** button instead of falling back to another endpoint.

## Why this shape

- Four distinct residents, so a rule has visible winners and losers.
- The town remembers: the prompt includes the last three rules, their side effects, and what each resident said.
- The model returns structured JSON, which keeps the UI deterministic.
- The side effect is part of the prompt: rules are never only their stated intention.

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

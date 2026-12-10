<!-- Draft for the "Octopus Tariff Advisor" case study.
     Goes after "Approach", before the architecture diagram and "Outcome".
     Kept in sync with case-studies/utility-tariff-estimates.html. -->

## How I worked with Claude

### Delegated to Claude

- Building the engine, its three front ends and the 176 automated tests behind them.
- Adding Intelligent Octopus Go end to end, from its live product code to tests and docs.

### Kept with me

- The architecture: Claude laid out three options with trade-offs, I chose, and nothing was built until I approved the plan.
- Every account, key and spend limit, and the hosting tier: free Render over a paid plan.

### How I briefed it

- For the original build, two rules came first: the engine knows nothing about any interface, and every front end follows one "answer first, then refine" contract.
- For a new tariff, my brief is one line. A skill I built with Claude holds the rest: the six places in the code that must change together, and how to classify the tariff first.

### How I checked the output

- I tested the live chat and found two bugs (see Outcome). I asked for root causes, not guesses, and each fix got a test proven to fail without it.
- The skill requires a check against Octopus's live API. For Intelligent Octopus Go, it caught what the plan missed: its rates sit in a different part of the API.

### What I changed after reviewing

- The first plan only capped spend per visitor. I asked for a ceiling across all visitors and set it: 10,000 tokens a day.
- The keep-alive workflow I added ran too rarely to work, so I removed it rather than keep a safeguard in name only (see Outcome).

### Where I limited AI

- **My workflow:** changes reach the live site only through pull requests I merge.
- **The build:** spend limits live in server code, not prompt instructions (though not absolute on the free tier).
- **The product:** the tool gives estimates, not advice, states its assumptions, and sends people to octopus.energy before switching.

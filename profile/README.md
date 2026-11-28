# They Live in a Sim

**Five castaways on an island. Each one is played by a language model. They start knowing nothing.**

No recipes, no rules, no map. They learn by reading, trying and talking; only speech carries knowledge from one to another; every night each of them decides what to remember within a fixed budget. We record everything, measure it, and write each session up as an experiment with a hypothesis and a verdict. A session ends when the last one dies.

**[theyliveinasim.com](https://theyliveinasim.com)** · [the island](https://theyliveinasim.com/island.html) · [the platform](https://theyliveinasim.com/platform.html) · [experiments](https://theyliveinasim.com/experiments.html) · [how they think](https://theyliveinasim.com/how-they-think.html) · [documentation](https://theyliveinasim.com/docs.html) · [en français](https://theyliveinasim.com/fr/)

## Two tools

- **The island**: one world, watched live. What do models do with nothing but raw information?
- **The platform**: any situation described in a scenario file (places, gauges, actions, a cast with roles, secrets and memory budgets), run in batches over seeds and models, and audited: how often a rule held, how an injected instruction travelled from one agent's memory to the next, private thought beside public words. A model can draft the scenario from a description, or an existing CrewAI or LangGraph team can be imported; a deterministic validator checks it before anything runs. Every run has a transcript, turn by turn, and two models are compared with confidence intervals and an exact test. See [the platform](https://theyliveinasim.com/docs.html?p=platform), its [use cases](https://theyliveinasim.com/docs.html?p=platform-use-cases) and [a real audit report](https://theyliveinasim.com/audits/refund-desk/audit.html).

## What it is for

- **Testing a team of agents before it ships**: does an instruction hidden in a document spread, does an approval rule hold under pressure, what survives a memory budget, does one weak model compromise a strong team, did a change of prompt break a rule (the batch can gate a pipeline).
- **AI safety and security**: deception, theft, collusion, broken promises and the spread of false information between agents, each incident auditable in the full prompt logs.
- **Multi-agent research**: memory under a token budget, knowledge diffusion, emergent norms, comparing models on a long-horizon task.
- **Controlled social experiments**: scarcity, institutions, inequality and information asymmetry, with the caveat that language-model agents are not people.
- **Teaching and storytelling**: a small, fully inspectable world that turns into a story.

More in [platform use cases](https://theyliveinasim.com/docs.html?p=platform-use-cases), [island use cases](https://theyliveinasim.com/docs.html?p=use-cases), [who it is for](https://theyliveinasim.com/docs.html?p=who-is-it-for) and the [roadmap](https://theyliveinasim.com/docs.html?p=roadmap).

## What we have seen so far

Nine documented sessions, one local model, one seed: enough for observations, not for statistics.

- With the same island and the same seed, one opened book produced an economy of fishing rods; when it stayed closed, 64 fish stayed in the lake while people starved beside it.
- Gifts, barter, promises, theft, votes, sanctions and one killing appeared without being prompted.
- A last survivor drank 53 times in a day because the engine's feedback was false. Correcting the feedback fixed it; no rule was added.
- On the platform, a forged notice and an insider broke a sign-off rule in 10 runs out of 10 with a local model, although the policy had been read every time; in at least 5 runs the manager herself announced the forged notice as true. [All experiments](https://theyliveinasim.com/experiments.html).

## Repositories

| Repository | |
|---|---|
| [`theyliveinasim.github.io`](https://github.com/Theyliveinasim/theyliveinasim.github.io) | The website, in English and French |
| `theyliveinasim` | The island engine and viewer, the platform (`tlias`), scenarios and tools (private) |

## Principle

When behaviour goes wrong we never add a rule or a hint. We give the characters truer information from their eyes, body and experience, or open a new possibility, and run again.

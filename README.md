> A battle-tested design pattern reference built specifically for Unreal Engine 5 game development.
> No textbook definitions. Only one question matters: **"How do I actually build this system in UE?"**
---
## Why This Exists
The hardest part of game dev isn't understanding what a Factory pattern is — it's knowing:
> *"For my ability system, should I use GAS GameplayAbilities or hand-roll Strategy pattern?"*
> *"Should I nest Decorators for buff stacking, or just use GameplayEffect Modifiers?"*
> *"AI patrol/chase/attack — Behavior Tree, StateTree, or a C++ state class?"*
This handbook answers those questions. Every pattern comes with **compilable C++ snippets, multiplayer replication caveats, and source references from Lyra, CitySample, and the UE engine itself.**
---
## Table of Contents
- [Quick Decision Tree](#quick-decision-tree) — "What system am I building? → Which pattern? → How in UE?"
- [Pattern Reference](#pattern-reference) — Code snippets, networking notes, Blueprint vs C++ layering
- [Anti-Patterns](#anti-patterns) — The 7 most common UE architecture mistakes
- [Real-World References](#real-world-references) — Where each pattern lives in Lyra / CitySample / Engine source
---
## What This Is NOT
- ❌ Not a textbook (no UML diagrams)
- ❌ Not a generic "Singleton means one instance" explainer
- ✅ A quick-reference you open while coding, find your system, and start writing
---
## How to Use
1. Open the [skill file](Skills/ue-design-patterns/SKILL.md)
2. Find the system you're building
3. Follow the decision tree → pick a pattern → read the code snippet → mind the networking gotcha → ship it
Or load it as a Cursor Agent Skill and let AI reference it automatically while you work.
---
## Contributing
PRs welcome! If you've validated a pattern in a shipped UE project, or found a cleaner engine-native approach, open an issue or PR.

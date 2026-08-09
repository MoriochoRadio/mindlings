# Mindlings

🇰🇷 [한국어](README.md) · 🇬🇧 English

**A god-view artificial life sandbox.** A game where you become a god, watching over and caring for a small number (capped at 12) of 2D 'little people' with NEAT-style neural network brains as they eat, drink, reproduce, and evolve. When a crisis strikes (drought, cold snap), you save them with god tools — and when you click a creature, you can see what its brain is thinking right now. **Godot 4 + GDScript.**

> This is a **personal project** — a solo hobby/experiment, with no plans for commercial release or distribution.

## What You Can Watch

- **Every creature has a different brain**: a neural network with 24 sensors (direction of food/water/kin/predators, wall feelers, safe zones, danger alarms from kin, energy/thirst/age, etc.) → 3 outputs (move x/y, eat). Children inherit their parent's network via copy + mutation.
- **The brain's structure itself evolves**: founders start with 0 hidden neurons (inputs wired straight to outputs), and each reproduction has a chance of adding hidden nodes, connections, and recurrent (memory) connections. You can watch brains grow across generations in the stats.
- **Within-lifetime learning**: a creature isn't stuck with the brain it was born with — as it lives, it strengthens/weakens recently active connections using "did I just get food/water, did I get closer to a threat" as reward (reward-modulated plasticity + eligibility traces).
- **Emergent behavior**: predator avoidance, wall navigation, hiding in safe zones — none of it is taught to the founders. They only get sensors; the behaviors are designed to surface on their own over generations. There's also social propagation: when a creature that spots a threat emits an alarm, creatures that never saw it flee too.
- **Crisis → intervention → relief loop**: droughts (water holes evaporate) and cold snaps (metabolism spikes outside safe zones) strike periodically, and the player intervenes with god tools like scattering food and life, placing water holes, safe zones, and walls, or releasing predators.
- **Legibility tools**: click a creature to open the brain panel (active connections, connections recently strengthened by learning highlighted), name tags, bond indicators, HUD crisis alerts.

## Why It's Built This Way — Tech Choice Q&A

**Q. Why Godot 4 + GDScript?**
It's free and open source (MIT), so there's no license burden for solo hobby development, and it's lightweight for 2D many-agent simulations. Exposing every tuning parameter (food amounts, mutation rate, metabolism, etc.) via `@export` and tweaking them live in the editor to balance the ecosystem proved an especially effective workflow. There's also an escape hatch: if performance becomes a bottleneck, it can move to C#/GDExtension.

**Q. Why implement NEAT from scratch instead of using a library?**
Existing GDScript NEAT libraries (Godot-AI-Kit, NEAT_GDScript, neat4godot) come with a built-in batch-style genetic algorithm loop: "fixed population → fitness evaluation → next generation". But this game uses **continuous (no generation barrier) evolution** — a creature lives, and once its energy fills up, it reproduces on the spot — so the structures clash. So only NEAT's representation (node genes + connection genes, topology mutation) was borrowed and implemented directly in `addons/mindlings_neat/`. Zero external dependencies, easy to debug.

**Q. Why topology evolution instead of a fixed-architecture neural network?**
In [Garden of Evolution](https://github.com/MoriochoRadio/evolution-garden), by the same author, a fixed architecture of 137 weights was enough for behavior to emerge. Here we go a step further: the brain's 'size and wiring itself' is what evolves. It starts from a minimal topology and only grows as complex as it needs to, and when a recurrent connection (1-tick delay) gets added, 'memory' appears.

**Q. Why layer within-lifetime learning on top of evolution?**
Because the population is capped small (at 12). Without a large population, generational evolution alone progresses slowly. Instead, each creature learns on its own as it lives, and the learned weights elastically decay back toward the genetic baseline (base) to prevent long-term drift and saturation.

**Q. If the goal is emergence, why plant 'instincts'?**
Starting from completely random brains has a cold-start problem: generation 1 goes extinct. So only the founders (generation 0) get weak prior weights (head toward food, etc.). These are not hard rules but initial values evolution is free to overwrite, and if you turn the strength down to 0 you can watch pure blank-slate evolution. Predator-avoidance and hiding instincts were deliberately not planted.

**Q. Why a small elite cast instead of a large swarm?**
Rather than the statistical evolution of hundreds of creatures (already covered in [Garden of Evolution](https://github.com/MoriochoRadio/evolution-garden)), this aims for an **intimate character society** (adjacent to RimWorld and Tamagotchi) where you know each creature by name and rescue it in a crisis. The differentiator is "AI that really learns + legibility that lets you see its whole mind".

## Structure

```
project.godot
docs/       Design documents (GAME_DESIGN / TECH_STACK / ROADMAP, etc.)
scenes/     .tscn scenes
scripts/    World (ecosystem, reproduction, crises) / Creature (senses, learning, survival) / BrainBuilder (founder wiring)
            GodTools (god interventions) / BrainPanel (brain visualization) / HUD, Toolbar, etc.
addons/mindlings_neat/   NEAT-style neural network (node/connection genes, topology mutation, recurrent connections)
assets/     Images, sounds, fonts
```

## Running

1. Install [Godot 4.6+](https://godotengine.org/download) (the project uses 4.6 feature flags).
2. Clone the repository and open `project.godot` in the Godot editor.
3. Run with F5 — the main scene is `scenes/Main.tscn`.

## Documentation (Source of Truth)

- Game design: [docs/GAME_DESIGN.md](docs/GAME_DESIGN.md)
- Tech stack: [docs/TECH_STACK.md](docs/TECH_STACK.md)
- Roadmap: [docs/ROADMAP.md](docs/ROADMAP.md)

## Related Project

There's also **[Garden of Evolution](https://github.com/MoriochoRadio/evolution-garden)**, which explores the same question ("what emerges from neural networks nobody trained?") as a single HTML file in the browser — the fixed-topology + pure-natural-selection + hundreds-of-creatures version.

## License

Personal project — no license specified. Feel free to browse for learning and reference.

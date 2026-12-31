<img src="docs/readme/banner_en.png" width="100%" alt="Mindlings — an artificial-life sandbox of little people with neural-network brains. Solo personal project, 2026.06 ~ 07, Godot 4 + GDScript, built with Claude Code. 24 sensors to 3 outputs with each creature's own network and a cap of 12, 8 god tools for 2 crises (drought · cold), 16 of 18 runs died out in a 120-second check with instincts off (3 seeds × 2 runs) while 18 of 18 lived with them on. On the right, a real screen with the brain panel of a clicked creature">

<div align="center">

![Godot](https://img.shields.io/badge/Godot-4.6-478CBF?logo=godotengine&logoColor=white) ![GDScript](https://img.shields.io/badge/GDScript-355570?logo=godotengine&logoColor=white) ![NEAT](https://img.shields.io/badge/NEAT--style_network-no_library-615CED) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white)

[한국어](README.md) | **English**

</div>

> [!IMPORTANT]
> A solo personal project (hobby · experiment) with no plan for a commercial release or distribution. The design and code were made by AI tools (Claude Code · Cowork); what I did and what AI did are listed [below](#work-split-with-ai). This repository does not show "an AI that learns by itself": measured with the repo's own diagnosis, 16 of 18 runs with the instinct weights put in at the start switched off died out within 120 seconds.

## At a glance

<table>
<tr><th width="130" align="left">Intent</th><td>Give every creature its own neural-network brain, and build an artificial-life world where you can look into why each one moves the way it does and take care of it</td></tr>
<tr><th align="left">Period · Team</th><td>Jun – Jul 2026 · solo · personal project (code commits fall on 4 days between Jun 13 and Jul 2; later commits only edit documents)</td></tr>
<tr><th align="left">Stack</th><td>Godot 4 (project setting 4.6) · GDScript · a neural network whose structure also mutates (NEAT-style, written without a library) · lifetime learning that adjusts weights by reward</td></tr>
<tr><th align="left">My role</th><td><b>Set the direction and chose what to build · reset the direction after playtest feedback · left design, implementation, testing and commits to AI tools</b></td></tr>
<tr><th align="left">Key results</th><td>A <b>24-sensor → 3-output</b> network per creature (starting with no middle layer), population capped at 12<br><b>8 god tools</b> and 2 crises (drought · cold), plus a brain panel that opens when a creature is clicked<br>A 120-second check of what keeps creatures alive: <b>18 of 18 runs survived</b> with instincts (weights pre-set in the first creatures' networks) on, <b>16 of 18 died out</b> with them off (seeds 1 ~ 3 twice each, survived = at least 1 alive after 120 seconds, re-run on 2026-12-24)</td></tr>
</table>

<p align="center">
<a href="#1-why-i-built-it">Why I built it</a> ·
<a href="#2-what-it-does">What it does</a> ·
<a href="#3-how-i-built-it">How I built it</a> ·
<a href="#4-results-and-limits">Results and limits</a> ·
<a href="#5-review">Review</a> ·
<a href="#code-and-running-it">Code and running it</a>
</p>

## 1. Why I built it

In artificial-life simulators, creatures that all follow one rule did not feel alive to me, and when hundreds of them move as dots I could not follow a single one with my eyes. What I wanted to see was not the average but "why is that one going over there".

| Problem | Today | This project |
|---|---|---|
| **Identical&nbsp;movement** | With one rule, every creature moves the same way | Each creature has its own network, and weights and structure mutate at reproduction |
| **Cannot&nbsp;follow&nbsp;one** | With hundreds of dots, only the average is visible | The population is capped at 12 with name tags, so each one can be clicked and looked into |
| **Hidden&nbsp;reasons** | From outside, there is no way to tell why it heads that way | The brain panel draws sensors · connections · outputs and a "one-line thought" |

## 2. What it does

When it starts, 8 little people begin living on a meadow with food patches · water pools · refuges. The player watches, steps in with tools, and clicks a creature to see its network and a one-line thought of what it is doing now.

<img src="docs/readme/screens_en.png" width="100%" alt="Three real screens; the game UI is in Korean. Screen 1 is the brain panel that opens when a creature is clicked: on the left the name Rana, a one-line thought (there is food to the left, let's go), bars for needs · experience and relations (names of close creatures), and a drawing of the network from 24 sensors to 3 outputs (move x · move y · eat); at the top population 12 · generation 1 · average brain 28.0 nodes and 88.0 connections; at the bottom the tool bar with observe · food · eraser · predator · terrain · life · refuge · water pool. Screen 2 is the drought crisis: the ground turns brown and an alert asks the player to make water. Screen 3 is the cold-snap crisis with 2 predators: the screen turns blue and an alert asks the player to protect them with refuges, with 5 sheltered (42%) shown">

<p align="center"><sub>Screens saved on 2026-12-24 by running the repository on Godot 4.7.1 and using the screenshot feature built into the game. In screen 1 the brain panel partly overlapping the top display is also how the game draws it.</sub></p>

| User | What they can do |
|---|---|
| **Watching** | Control the flow with pause · 1x · 2x · 5x and see population · generation · average lifespan · average brain size. Clicking a creature opens its one-line thought · needs · relations · network |
| **Stepping&nbsp;in** | Pick a tool with number keys 1 ~ 8 to place or erase food · life · water pools · refuges · walls · predators. When a drought or cold snap comes, save them with water and refuges |
| **Measuring** | Turn instincts · safety net · learning on and off with environment variables, run 120 seconds without a window, and log population · generation · food eaten |

## 3. How I built it

At every computation step (tick) a creature reads 24 sensors and its network decides the move direction and whether to eat; when its energy is full it has a child on the spot and passes on a copied, mutated network. The network borrows only the representation of NEAT (a method that mutates the structure as well as the weights) and is implemented without a library (by Claude Code) — the three libraries that were reviewed all assume "fixed population → evaluation → next generation", which does not fit reproduction without generation breaks.

```mermaid
flowchart LR
    G[Direction · scope<br/>what to build] --> C[Design docs · code<br/>Claude Code · Cowork]
    C --> W[World · 8 god tools<br/>Godot 4 · GDScript]
    C --> B[Neural-network brain<br/>24 sensors → 3 outputs]
    W --> P[Playtest<br/>feedback on record]
    B --> X[Contribution check<br/>120 s, no window]
    P --> J[Direction reset<br/>few creatures · net off]
    X --> J
    classDef mine fill:#FFFFFF,stroke:#C8322B,stroke-width:3px,color:#C8322B
    classDef plain fill:#FFFFFF,stroke:#9AA0A8,stroke-width:1px,color:#2B3038
    class G,J mine
    class C,W,B,P,X plain
```

<p align="center"><sub>Thick red border = steps I judged and decided · gray = steps designed, built and run by AI tools, and the playtest record left in the design documents</sub></p>

### Work split with AI

| | Work |
|---|---|
| **AI&nbsp;coding&nbsp;tools** | Claude Code did design · implementation · running · testing · commits (`docs/ROADMAP.md`), and Cowork was used for large design decisions and review (`docs/TECH_STACK.md`). The 20 GDScript files (4,292 lines) and 10 design documents came out this way, and all 63 commits carry a Claude co-author line. The AI checked screens by itself only after the screenshot feature came in on 2026-07-02 (earlier commits leave the screen check to the user), and checked behavior with runs without a window |
| **Me** | Set the direction and chose what to build (working method in `docs/ROADMAP.md`). Commit messages from 2026-06 leave the check of the running screen (F5) to the user (`89fe8d1` · `b18344c`), and a design document says "order adjusted by user feedback" (`docs/DEPTH_ROADMAP.md`). The design documents also record the play feedback "it gets boring to watch" and the playtest finding that the creatures were dots that were hard to see; after that the setup of many creatures seen from afar changed to a few seen up close. The instructions (`CLAUDE.md`) say the AI must bring options instead of settling large decisions on its own |

<img src="docs/readme/diagnosis_en.png" width="100%" alt="Food eaten in 120 seconds by condition, mean of 6 runs re-run on 2026-12-24 (seeds 1 ~ 3, twice each, no predators; survived = at least 1 alive after 120 s). Instincts + safety net + learning (old default) 251, all 6 survived. Instincts + learning (current default) 548, all 6 survived. Instincts only (learning off) 462, all 6 survived. Learning only (no instincts) 22, all 6 died out (35 ~ 94 s). Blank (no instincts, no learning) 56, 4 died out and 2 survived. Blank + 20x learning rate 11, all 6 died out (34 ~ 51 s)">

<p align="center"><sub>All 18 runs of the three conditions with instincts on survived (at least 1 alive after 120 seconds), and 16 of 18 runs of the three conditions with them off died out. These are 3 seeds run twice each; the current default, with the safety net off, ate the most.</sub></p>

<table>
<tr><th width="90" align="left">Situation</th><td>The pitch said "the characters really learn and think", but it was unclear whether the implementation backed it (background section of <code>docs/AI_DIAGNOSIS.md</code>).</td></tr>
<tr><th align="left">Action</th><td>Added a diagnostic mode that turns instincts (weights pre-set in the networks of the founders, the first creatures) · the safety net (survival rules applied at every step) · learning on and off separately, and ran each condition for 120 seconds without a window, logging population · generation · food eaten (2026-07-02; built and run by Claude Code).</td></tr>
<tr><th align="left">Result</th><td>In the 2026-07 record, with instincts they lived, without them they died out at about 50 seconds, and a 20x learning rate changed nothing. They ate more with the safety net off. Following this, the safety net's <b>default was switched to off</b>, and the design document got a note that the earlier pitch <b>was an overstatement</b>. In the 2026-12-24 re-run (3 seeds × 2 runs), 16 of the 18 runs with instincts off again died out, at 34 ~ 94 seconds.</td></tr>
</table>

## 4. Results and limits

| Item | Result |
|---|---|
| Brain | A **24-sensor → 3-output** network per creature. Founders start with 0 middle neurons · 88 connections (13 of them instincts), and at each reproduction a connection (5%) · a middle neuron (2.5%) · a recurrent connection that reads the value of one step earlier (4%) is added with that chance |
| Intervention | **8 god tools** (number keys 1 ~ 8), 2 crises (drought · cold), pause · 1x · 2x · 5x |
| Looking&nbsp;inside | Brain panel (one-line thought · needs · experience · relations · network drawing), name tags, favorites |
| Diagnosis | 120 seconds without predators × 6 conditions × 6 runs (seeds 1 ~ 3 twice each, re-run on 2026-12-24): **18 of 18 survived** with instincts on (the bar is at least 1 alive after 120 seconds; in fact 11 ~ 12 were), **16 of 18 died out** with them off (at 34 ~ 94 s) |
| Size | 20 GDScript files, 4,292 lines · 12 scenes · 10 design documents · 63 commits (as of 2026-12-24) |

> [!WARNING]
> **Limits** — The diagnosis only covers 3 seeds and 120 seconds (2 ~ 3 generations in the instincts-on conditions) in the default world without predators, so it makes no judgment on long-term evolution that grows the brain structure or on the effect of lifetime learning. The same seed gives different values from run to run (264 and 318 for the old default, seed 1), so both runs of each seed are used, and running the command below again can give different numbers. In 30 more runs with seeds 4 ~ 9, once each (the 5 conditions other than the old default), one run with instincts on ended with 1 creature left and one run with instincts off ended with 12. The condition with 2 predators raised script errors (alarm handling in `scripts/World.gd`) in 5 of 6 re-runs, so it is not used as a result. Save · load, time-series graphs and challenges exist only in the design documents, not in the code; there are no automated tests and no packaged build, and running was confirmed only on Godot 4.7.1.

## 5. Review

The pitch "it really learns" had no basis until it was measured, and **only after a measuring tool was built** that turns features on and off one at a time was the pitch in the design document corrected to match the facts (the public README kept the earlier pitch after that, until this document replaced it in 2026-12). The 2026-07 diagnosis report says that holding unstable learning down by pulling weights back left learning with almost no contribution; in the 2026-12 re-run, with instincts on the learning-on side ate more on average (548 vs 462) and with instincts off it ate less (22 vs 56), but these are means of 6 runs and no judgment is made.

**If I did it again**, I would build the diagnostic tool before adding features such as instincts · learning · the safety net, and measure on versus off each time one goes in.

## Code and running it

| Location | Contents |
|---|---|
| [`scripts/World.gd`](scripts/World.gd) | World · reproduction · crises · diagnostic runs (1,333 lines) |
| [`scripts/Creature.gd`](scripts/Creature.gd) · [`scripts/brain_builder.gd`](scripts/brain_builder.gd) | A creature's senses · behavior · learning, and the founders' network with instinct weights |
| [`addons/mindlings_neat/`](addons/mindlings_neat/) | The network whose structure mutates (318 lines) and why no library was used |
| [`scripts/GodTools.gd`](scripts/GodTools.gd) · [`scripts/BrainPanel.gd`](scripts/BrainPanel.gd) | The 8 god tools · the brain panel |
| [`docs/`](docs/) | 10 design documents (game design · roadmap · diagnosis report and more, in Korean) |

```bash
git clone https://github.com/MoriochoRadio/mindlings.git && cd mindlings
godot --headless --path . --import    # once: register script classes
godot --path .                        # run. In the editor, open project.godot and press F5
MINDLINGS_DIAG=1 MINDLINGS_SEED=1 MINDLINGS_INSTINCT=0 MINDLINGS_TS=8 godot --headless --path .   # 120 s check with instincts off
```

`godot` is a Godot 4 executable (the project is set to 4.6; the commands above were run and confirmed on 4.7.1 on 2026-12-24). The check prints one `[DIAG] result …` line and exits by itself.

## More

| Document | Contents |
|---|---|
| [Full&nbsp;project&nbsp;notes](docs/프로젝트_기록.md) | The entire previous README (why it was built · technical choices Q&A · structure; its account of instincts and learning reflects neither the diagnosis findings nor the current code: avoidance and hiding instincts are now in the founders; in Korean) |
| [AI&nbsp;contribution&nbsp;diagnosis](docs/AI_DIAGNOSIS.md) | Method · results · conclusions · limits of the 2026-07-02 diagnosis (in Korean) |
| [Game&nbsp;design](docs/GAME_DESIGN.md) · [Roadmap](docs/ROADMAP.md) | Records of direction changes and per-milestone work specs, including plans that were not built (in Korean) |
| [Network&nbsp;implementation&nbsp;decision](addons/mindlings_neat/README.md) | Why the network was implemented without a library after reviewing three NEAT libraries (a record from the M2 stage in 2026-06, so it still gives the sensor count of that time, 8; in Korean) |
| [Agent&nbsp;instructions](CLAUDE.md) | Working rules Claude Code reads every session (engine version · library · pitch are as first written; in Korean) |
| [Evolution&nbsp;Garden](https://github.com/MoriochoRadio/evolution-garden) | Another repository on the same theme, built as a single HTML file for the browser |

<sub>Personal project · code under the [MIT License](LICENSE) · no image or sound files, the screen is drawn in code · engine: [Godot](https://godotengine.org) (MIT)</sub>

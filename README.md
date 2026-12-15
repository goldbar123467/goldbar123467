# Clark Kitchen

**Computer Science & Robotics teacher · CS master's student at Ball State University · ML systems builder**

[Resume](https://github.com/goldbar123467/Resume)

## About me

Hello! I am a Computer Science and Robotics teacher at an elementary/middle school in the United States. My main goal as a teacher is to instill in my students the love and passion for computer science that I have. Outside of the classroom, I am working on my Master's in Computer Science at Ball State University. In my free time I enjoy competing in Kaggle competitions and working on independent machine learning projects. Below you will find some of my research papers and projects, along with my other work.

## Featured work

### [PPO Checkers](https://github.com/goldbar123467/PPO-Checkers)

An end-to-end PPO self-play system for American checkers, covering the rules engine, vectorized training, checkpoint evaluation, model export, and a deployed neural opponent. It is the trained agent behind the [checkers research paper](research/training-time-search-vs-self-play-ppo-checkers-paper.pdf) below.

- **470,410-parameter** residual policy/value network, trained from self-play alone with no expert games
- **50,331,648** training transitions on an RTX 5070
- Selected checkpoint: **354 wins, 70 draws, 8 losses** against the project's Minimax-2 baseline across 432 color-balanced games (score 0.9005, approximate 95% interval 0.869–0.925)
- Minimax-2 is a deterministic depth-two search with a material-count evaluation (`men + 2 × kings`). It is a shallow internal baseline, so this result shows training progress and is not a rating of playing strength.
- [Play the trained policy](https://ppo-checkers.vercel.app/)

### [NeuroGolf Lab](https://github.com/goldbar123467/GolfWebGUI)

A browser-based ARC task viewer and visual ONNX graph editor, built for The 2026 NeuroGolf Championship on Kaggle. Human solvers and headless agents submit graphs through the same backend, which compiles each graph and validates it with ONNX Runtime against the task's training examples before anything is exported.

### IMSAcraft

A blocky, isometric action RPG that runs in the browser, with a server-authoritative online mode. Players fight through twelve dungeon missions, collect loot across five rarities, raise dragons, build one of nine subclasses on a skill tree, and play together on shared realms. The source repository is private, but the game is live and playable.

- **TypeScript, Three.js and Vite** client; a **Node realm server** runs shared zones on the same simulation code as the browser and decides every drop, purchase and unlock, while **Supabase** holds accounts and saves
- About **150,000 lines of TypeScript** and **200+ test files**; GitHub Actions builds, tests and deploys every push to a VPS behind a Cloudflare Tunnel
- Online play on five realms of up to 10 players, co-op Endless Rift runs, and a 5v5 PvP Arena
- No asset files: every texture, model, icon and sound is generated in code
- Built for school Chromebooks, phones and tablets, with keyboard, gamepad and touch controls
- [Play IMSAcraft](https://upsidedownatlas.com/)

### IMSA West Chess

A school-only chess website I built and run for the students at my school (grades 1–8), made for school Chromebooks. Students sign up with a code from their teacher, with no email and no real names, so only the school can join. The source repository is private.

- In one week in December 2026: **1,029 games** played by **105 players**, including **491 online games** between players and **426 rated games**
- **2,975 puzzles** solved by 45 players that same week, including 75 puzzles of the day, plus 122 lessons and endgame drills finished
- **106 new accounts** that week, for **155** in all, and **131 players** signed in
- Play the computer at six Stockfish levels, rated online games, puzzles and Puzzle Rush, lessons, and teacher-run tournaments with a projector view
- **TypeScript and React** client with **Stockfish** running in the browser, a **Node game server** that runs every online game and its clocks, and **Supabase** for accounts; deployed with Docker behind a Cloudflare Tunnel
- Teacher tools: an admin page for the roster and fair play, and club and puzzle stats over 7, 30 and 90 days

## Research

Papers from my graduate coursework in computer science at Ball State University.

### [Training Time? Search versus Self-Play PPO Agent in Checkers](research/training-time-search-vs-self-play-ppo-checkers-paper.pdf)

**Research paper | December 2026** · [Research proposal | October 2026](research/training-time-search-vs-self-play-ppo-checkers.pdf)

Is it cheaper to train a neural network once, or to search deeper on every move? This paper measures the exchange rate between training compute and search compute in checkers. Five seeded self-play PPO runs each produced nine log-spaced checkpoints (0.2M to 50.3M self-play transitions). Each checkpoint's value head replaced the material-count evaluation inside alpha-beta search, and the checkpoint played a fixed search opponent, mat6, at increasing depth to find the smallest search budget that ties it. Fitting `log10 n_S*(C) = α − β log10 C` gives the exchange rate `β`, with uncertainty from 1,000 bootstrap resamples of the openings.

- **Training replaced search at a steady rate.** The mean exchange rate across the five seeds was **β = 0.845** (95% interval 0.765–0.926): about **7× less search for every 10× more training**. Every seed's β was positive (0.77–0.92), so the hypothesis passed both of its tests.
- On seed 681 the fit was **β = 0.90, R² = 0.98**. The first checkpoint needed about 1,387 positions per move to tie mat6, update 3,072 needed 17, and the final network tied it with no search at all.
- The trend follows the same straight line Jones found in Hex, with a smaller trade (Jones: about 15× less search per 10× training).
- **Fewer positions did not save time.** On one machine, the trained policy took about 0.021 s per game against 0.01 s for plain material search at equal strength, after 15 hours of training. With six-move search, though, the trained network scored 0.97–0.99 against mat6, where plain search topped out at 0.73.

### [From Static Prompts to Agentic Ranges: A Taxonomy of LLM Cybersecurity Benchmarks](research/from-static-prompts-to-agentic-ranges.pdf)

**Literature review | July 2026**

This paper develops a three-dimensional taxonomy for comparing LLM cybersecurity benchmarks: **construct and model role**, **elicitation system**, and **validity controls**. It examines how scaffolding turns some benchmarks into system-level tests, and how contamination, judge choice, and task design limit direct score comparisons.

### [Math Door to Door: The Traveling Salesperson Problem](research/math-door-to-door-traveling-salesperson-problem.pdf)

**Expository paper | September 2026**

This paper traces how approaches to the NP-hard Traveling Salesperson Problem have evolved: from brute-force enumeration of all `(n − 1)!/2` symmetric tours, to pruning and heuristics that shrink the search space, to a 2026 quantum iterative approach built on Quantum Phase Estimation and Grover-style amplitude amplification.

### [Subsequences, Universality, and the Arch Factorization](research/subsequences-universality-arch-factorization.pdf)

**Reflective essay**

This essay builds from strings and subsequences to arch factorization and the universality index `ι(w)`: a word that factors into `k` arches contains every length-`k` word over its alphabet as a subsequence. Worked examples show `SHSSOOHS` factoring as `SHSSO | OHS` with `ι(w) = 2`, and show that `osso` and `osos` are equivalent up to length 2 but separated at length 3 by the witness `sso`.

## Kaggle

Best finish: **110 / 3,531 (top 3.1%)** in Predicting Smartphone Addiction (Playground Series S6E8).

Final leaderboard placements from 17 Kaggle competitions:

### Research, featured, and simulation competitions

| Competition | Type | Rank | Top % |
| --- | --- | ---: | ---: |
| Orbit Wars | Featured · Simulation | 998 / 4,729 | 21.1% |
| The 2026 NeuroGolf Championship | Research | 692 / 2,963 | 23.4% |
| Enveda CASMI 2026 - Molecule ID From Mass Spectra | Featured · Code | 1,999 / 7,425 | 26.9% |
| BirdCLEF+ 2026 | Research · Code | 1,133 / 4,094 | 27.7% |
| Biohub - Cell Tracking During Development | Research · Code | 1,411 / 3,947 | 35.7% |
| The Pokémon Company - PTCG AI Battle Challenge Simulation | Featured · Simulation | 2,779 / 6,807 | 40.8% |
| Kaggriculture | Featured · Simulation | 4,277 / 10,148 | 42.1% |
| ROGII - Wellbore Geology Prediction | Featured · Code | 3,351 / 6,125 | 54.7% |

### Playground competitions

| Competition | Type | Rank | Top % |
| --- | --- | ---: | ---: |
| Predicting Smartphone Addiction | Playground Series S6E8 | **110 / 3,531** | **3.1%** |
| Predicting Electric Vehicle Purchases | Playground Series S6E9 | 565 / 3,575 | 15.8% |
| Maze Crawler | Playground · Simulation | 117 / 459 | 25.5% |
| Predicting Airline Satisfaction | Playground Series S6E10 | 1,128 / 3,734 | 30.2% |
| Predicting Student Test Scores | Playground Series S6E1 | 1,360 / 4,317 | 31.5% |
| Predicting Student Health Risk | Playground Series S6E7 | 1,343 / 3,355 | 40.0% |
| Predicting F1 Pit Stops | Playground Series S6E5 | 1,324 / 3,022 | 43.8% |
| Predicting Stellar Class | Playground Series S6E6 | 1,251 / 2,816 | 44.4% |
| Predicting Credit Card Fraud | Playground Series S6E11 | 1,867 / 3,769 | 49.5% |

## Elsewhere

- [Resume](https://github.com/goldbar123467/Resume)
- [Hugging Face](https://huggingface.co/clarkkitchen22)
- [LinkedIn](https://www.linkedin.com/in/clark-kitchen-37540219b/)

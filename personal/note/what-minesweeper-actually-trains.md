---
tags: [games, cognition, transfer-of-training, learning-science, minesweeper, chess, deliberate-practice, personal]
---

# What 1,228 Hours of Minesweeper Actually Buys You

> **Created:** 2026-11-29
> **Why this note exists:** After 1,228 hours and 141,112 games, the question is no longer whether Minesweeper is fun (it clearly is). The question is what it is doing for me, and whether chess would do something better with the next 1,000 hours. This note separates the three kinds of benefit, checks each against the research on transfer, and ends with a practice plan.
> **Sources:** My minesweeper.online profile (player 5265646, pulled 2026-11-29) plus the cognitive-training literature from 1973 to 2019; references at the bottom.

## TL;DR

Minesweeper genuinely trains four things: constraint propagation, domain-specific pattern recognition, decision-making under uncertainty, and impulse control. All four improve with practice, and the improvement is measurable inside the game.

What it does not do is the thing the "brain game" story promises: it does not raise general intelligence, working memory, or academic performance. The best evidence says far transfer from any game or brain-training program is approximately zero once placebo effects and publication bias are controlled (Sala et al., 2019). Chess is not the upgrade. It fails the same tests, and its math advantage disappears against an active control group (Sala & Gobet, 2017).

The real difference between the two games is legibility, not cognitive horsepower. Chess hands you a portable rating, a study literature, coaches, clubs, and opponents at every level. Minesweeper hands you a number on one website.

So the honest benefit of my 1,228 hours is hedonic and attentional: a reliable flow state, a 30-second reset, and a real sense of competence. That is worth something. It is just not IQ. And my own stats say the highest-yield change is not a new game: it is moving play from beginner speed runs (46.6% of my wins) to no-guess deduction (6.0%), where the reasoning that could transfer actually lives.

## 1. "Benefit" is three different questions

| Kind of benefit | What it means | How to test it | Verdict for Minesweeper |
|---|---|---|---|
| Hedonic | Fun, flow (Csikszentmihalyi, 1990), stress relief, a sense of competence | Do I still want to play when I am tired? | Strong |
| Domain skill | Getting better at the game itself | Times, 3BV/s, win rate, rank | Strong, and measurable |
| Transfer | Getting better at something outside the game | Transfer experiments with active controls | Near zero |

Most of the confusion in this debate comes from sliding between rows 2 and 3. A faster expert time proves row 2 and says nothing about row 3. Keep them separate for the rest of this note.

## 2. What my own numbers say

### 2.1 The raw profile

| Metric | Value |
|---|---|
| Games played | 141,112 |
| Wins | 33,567 (23.79%) |
| Total time | 1,228 hours |
| 3BV resolved | 5,936,615 |
| Experience | 20,657,465 |
| Rank | Lieutenant General, 917 trophies (rank #2997 on the trophy leaderboard) |
| PvP league | Grandmaster, 659 points (rank #607) |
| Best times (beginner / intermediate / expert) | 2.481 s / 21.294 s / 65.388 s |
| Best no-guess times (easy / medium / hard / evil) | 2.436 s / 28.049 s / 81.732 s / 112.939 s |
| Win streak (beginner / intermediate / expert) | 50 / 16 / 4 |
| Mastery (beginner / intermediate / expert) | 95 / 71 / 24 |

### 2.2 What those numbers imply

| Derived metric | Value | Reading |
|---|---|---|
| Seconds per game | 31.3 | The typical game ends before the board is read |
| Seconds per win | 131.7 (2 min 12 s) | Most of the clock goes into losses and restarts |
| Games per hour | 114.9 | Almost two games a minute |
| 3BV per game | 42.1 | Average amount of board cleared before dying |
| 3BV per win | 176.9 | Too high for my win mix, so the counter almost certainly includes lost games |

Note on 3BV: Bechtel's Board Benchmark Value is the minimum number of left-clicks needed to clear a board without flags (Bechtel, n.d.). It measures the board, not the player; 3BV/s combines the two.

### 2.3 Wins by mode

| Mode | Wins | Share of wins |
|---|---|---|
| Beginner | 15,627 | 46.6% |
| Intermediate | 5,816 | 17.3% |
| Expert | 4,392 | 13.1% |
| Custom | 4,332 | 12.9% |
| No-guess (all four sizes) | 2,025 | 6.0% |
| PvP | 1,375 | 4.1% |
| **Total** | **33,567** | **100%** |

```mermaid
pie showData
    title Wins by mode (33,567 total)
    "Beginner" : 15627
    "Intermediate" : 5816
    "Expert" : 4392
    "Custom" : 4332
    "No-guess" : 2025
    "PvP" : 1375
```

### 2.4 Four readings

**1. This is speed-run volume, not solve volume.** At 31 seconds per game, the average game is a restart, not a solve. The loop is: open, read two or three clues, click something, die or restart. That is a reflex loop, and 1,228 hours of it makes the reflex excellent.

**2. Half my wins are the tutorial board.** 15,627 beginner wins is 46.6% of all wins, on a 9x9 board with 10 mines where my mastery reads 95. Those wins earn trophies, quests, and experience points. They do not teach me anything I do not already know.

**3. The deduction mode is my least-played mode.** No-guess is 2,025 wins, 6.0% of the total. This is the mode where luck is removed and the game becomes pure constraint satisfaction: the closest thing Minesweeper has to a transferable reasoning workout. I have barely touched it.

**4. Expert is the honest signal.** 4,392 expert wins (13.1%) and a 65.4 s best is a solid club-level result, but expert is a minority of my play. The 23.8% win rate is a poor skill measure here: it mixes board sizes, and a large share of games are restarts rather than solves. Completion rate and 3BV/s are the real numbers.

**Conclusion:** I have not spent 1,228 hours solving logic puzzles. I have spent them mostly on a fast, low-difficulty reflex loop. That is fine for fun. It is a poor input for transfer, and it explains why the hours do not feel like they added up to anything.

## 3. What the game actually trains

### 3.1 Constraint propagation

Every revealed number is a constraint: "exactly n of my eight neighbours are mines". Playing well means propagating those constraints until the board is forced.

| Situation | What the constraint says | Deduction |
|---|---|---|
| A "1" has exactly one unknown neighbour | That neighbour is the mine | Flag it |
| A "2" already touches two known mines | Constraint is saturated | Every other neighbour is safe |
| Constraint A is a subset of constraint B, with the same mine count | A accounts for all of B's mines | Everything in B outside A is safe |
| A constraint needs all of its cells to be mines | A is fully determined | Those cells are mines |

This is a constraint satisfaction problem in the technical sense: variables (cells), domains (mine / safe), and constraints (the numbers). Deciding whether an arbitrary Minesweeper position is consistent is NP-complete (Kaye, 2000). The general problem is hard, which is exactly why the game feels like thinking: every board is a small instance of a hard problem, and the fun is that most instances are easy enough to crack.

The same machinery shows up in Sudoku, type narrowing in a compiler, configuration validation, scheduling, and query planning. That similarity is real. Whether it transfers is a separate question, answered in section 4.

### 3.2 Pattern recognition, the actual expertise mechanism

The classic result: chess masters reconstruct real game positions almost perfectly after a five-second look, while weaker players manage only a handful of pieces. Give them a random position instead, and the masters fall to novice level. The advantage is not a bigger memory; it is a library of chunks (Chase & Simon, 1973). Expertise is recognition, not calculation.

Minesweeper runs on the same mechanism with a smaller vocabulary:

| Pattern (numbers in a row against a wall) | Mines | Safe |
|---|---|---|
| 1-2-1 | Under the two 1s | Under the 2 |
| 1-2-2-1 | Under the two 2s | Under the two 1s |
| Any number equal to its remaining unknown neighbours | All of them | None of them |

Both patterns assume the cells just outside the run are already known safe: a wall, a board edge, or a revealed square. Without that condition the pattern is a heuristic, not a deduction.

Once the patterns are chunked, a player stops computing and starts seeing. That is why 1,000 hours produces speed: the chunks fire faster. It is also why the skill is narrow: chunks are indexed by the vocabulary of one domain, and a chess chunk does not fire on a Minesweeper board.

### 3.3 Decision under uncertainty, the underrated one

Minesweeper is one of the few pure games with genuine hidden information and no adversary. Chess has no hidden information at all. Poker has hidden information but also opponents. Minesweeper gives you uncertainty with no one to bluff, which makes it a clean gym for decision theory.

When logic runs out, the correct question is not "which cell feels safe". It is:

$$P(\text{mine in cell } c) = \frac{\#\{\text{consistent layouts with a mine in } c\}}{\#\{\text{consistent layouts}\}}$$

A layout here is a placement of all remaining mines that satisfies every revealed number, so the denominator counts the worlds still consistent with what you have seen.

Three ideas the game teaches if you pay attention:

- **The mine counter is a global constraint.** Local neighbourhoods do not determine probability on their own; the remaining mine count does. Most players ignore this, which is why their endgame guesses are worse than they need to be.
- **Information has value.** A guess that opens a large region is worth more than a guess that reveals one cell, even at the same mine probability. Guess late when you can: every reveal adds constraints, and the same guess gets better with more information.
- **Judge the decision, not the result.** A 1-in-3 guess that loses was a good decision. A 1-in-3 guess that wins was still a good decision. This is the single most transferable idea in the game, and the hardest to hold onto when the board explodes (Duke, 2018, calls the opposite habit "resulting").

### 3.4 Impulse control and calibration

The discipline of Minesweeper is mostly inhibition: do not click, do not flag, count the remaining mines, stop when tired. In a 30-second loop the temptation to act is constant and the punishment is immediate. That is response inhibition with a very fast feedback signal.

It is also a calibration gym. You have a feeling of "this is safe", and the game gives you a hard yes or no. If you log the feeling, you can learn where your confidence is miscalibrated. Most players never log it, so the feeling stays a feeling.

### 3.5 Speed and motor fluency

3BV/s measures how much board you clear per second, which blends recognition, decision, and mouse work. This is the athletic part of the game: chording, flag placement, and the hand learning patterns the eye already knows. It is real skill and it is the least transferable part of the package.

### 3.6 What it does not train

Working memory capacity, general intelligence, mathematical ability, verbal ability, memory in general, and "brain age". Not because the game is bad, but because those are the things that decades of training studies have failed to move with any game (section 4).

## 4. The transfer ceiling

### 4.1 The evidence

| Study | Design | Result |
|---|---|---|
| Owen et al. (2010), *Nature* | 11,430 adults, six weeks of online brain training | Improved on every trained task; no transfer to untrained tasks, even closely related ones |
| Simons et al. (2016), *PSPI* | Review of the brain-training industry | Little evidence of broad improvement; near transfer is the realistic expectation |
| Sala, Tatlidil & Gobet (2018), *Psychological Bulletin* | Meta-analysis, k = 359, video game training | Small or null effects on cognitive ability |
| Sala et al. (2019), *Collabra* | Second-order meta-analysis, k = 233, including chess, video games, music, exergames | Far transfer small or null; after controlling placebo and publication bias, the effect size was exactly zero |
| Sala & Gobet (2016), *Educational Research Review* | Meta-analysis of 24 chess studies (40 effect sizes) | g = 0.338 overall, but no study had both a passive and an active control group |
| Sala & Gobet (2017), *Learning & Behavior* | Two experiments, chess vs checkers vs Go vs nothing, N = 233 and N = 52 | No significant difference in math problem solving or metacognition |
| Bilalić, McLeod & Gobet (2007), *Intelligence* | 57 young chess players, WISC-III, practice, experience | Practice explained most of chess skill; in the elite subsample, intelligence was not a significant factor |

The pattern is consistent: training makes you better at the thing you train. The moment you ask for a gain somewhere else, the effect shrinks, and once you control for the placebo of believing you are training your brain, it disappears.

### 4.2 Why transfer fails

Three mechanisms, all boring and all well established:

1. **Transfer-appropriate processing.** What transfers is the processing operation, not the content (Morris, Bransford & Franks, 1977). Minesweeper practice is fast, visual, and local. A statistics exam is slow, symbolic, and global. Different operations, no transfer.
2. **The abstraction gap.** The game never asks you to name the principle. You can play 1,000 hours without ever saying "this is subset elimination on a constraint graph". Unnamed knowledge stays tacit, and tacit knowledge does not travel.
3. **Expectancy and placebo.** People who believe they are training their brain report improvement and try harder on the post-test. Active control groups are the only way to separate that from real gain, and most game studies do not have one.

### 4.3 The transfer funnel

```mermaid
flowchart TD
    A["1,228 hours of practice"] -->|"strong evidence"| B["Better at Minesweeper<br/>times, 3BV/s, NG completion"]
    B -->|"modest, task-specific"| C["Near transfer<br/>similar visual and constraint tasks"]
    C -->|"near zero after bias correction"| D["Far transfer<br/>IQ, memory, grades, work performance"]
```

### 4.4 What actually produces transfer

Transfer is not delivered by an activity. It is manufactured by the learner, and the recipe is known:

- **Abstract the principle out loud.** Name what you are doing ("this is subset elimination", "this is expected value under a global constraint").
- **Practice it in the target domain.** Solving constraint problems in code, not just on a 30x16 grid.
- **Get feedback in the target domain.** A merged pull request, a correct estimate, a debugging session that ends faster.
- **Teach it.** Explaining forces the abstraction step that the game never demands (Salomon & Perkins, 1989).

> **On Minesweeper-specific research:** it is thin. There is an action-research pilot claiming gains in inference-making (SSRN 2168017), plus a large number of blog posts citing unnamed "studies". I could not retrieve the pilot's full text, and a pilot without an active control is exactly the design the meta-analyses above show to be unreliable. Treat it as a hypothesis, not evidence.

## 5. Minesweeper vs chess

### 5.1 The honest comparison

| Dimension | Minesweeper | Chess |
|---|---|---|
| Information | Hidden, no adversary | Perfect information, adversarial |
| Core reasoning | Constraint propagation | Search, evaluation, planning |
| Uncertainty | Genuine probability and risk | Almost none (no hidden information) |
| Speed component | Large (3BV/s, mouse fluency) | Small (blitz and bullet only) |
| Rating | Platform rank, not portable | Elo, portable and calibrated |
| Theory ecosystem | Small: patterns, 3BV, no-guess | Enormous: openings, endgames, tactics, databases |
| Study culture | Weak: few books, no coaches | Strong: books, coaches, schools, clubs |
| Social scene | Niche forums and PvP | Clubs, tournaments, online ladders |
| Transfer evidence | None specific | 24-study meta (g = 0.338), null against active controls |
| Cost to improve | Pattern drills and speed work | Memorization, study, coaching |
| What gates your ceiling | Board randomness | Opponent strength |
| Legibility | "I play Minesweeper" | "I am 1600" means something to other people |

### 5.2 What chess actually gives you

1. **A legible rating.** Elo is a number other humans can interpret. It is comparable across clubs, countries, and decades. Minesweeper rank is meaningful inside one platform.
2. **Institutionalized deliberate practice.** Tactics trainers with their own rating, endgame courses, opening databases, coaches, annotated games. The infrastructure for getting better already exists; in Minesweeper you have to invent it.
3. **Adversarial reasoning.** Chess trains you to model another mind: what does my opponent want, what is he afraid of, what is he trying to make me believe. That is a different and arguably more social skill than constraint propagation.
4. **A longer horizon.** A chess game is 40+ moves of planning and evaluation. Minesweeper is a 30-second loop. If you want to practice patience, chess is the better gym.

### 5.3 What Minesweeper gives you that chess does not

1. **Zero setup, 30-second loop.** Flow on demand. You can play three games between meetings and be done. Chess needs an opponent and 20+ minutes.
2. **True decision under uncertainty.** Chess has no hidden information. If you want to practice probabilistic reasoning, Minesweeper is the cleaner instrument.
3. **A speed channel.** 3BV/s is a genuine psychomotor skill. Chess at classical time controls has almost no speed component.
4. **Zero cost of entry.** No opponent, no club, no subscription.

### 5.4 Which one to pick, by goal

| Goal | Better choice | Why |
|---|---|---|
| Relax, reset attention, have fun | Minesweeper | Cheap, fast, reliable flow |
| A legible skill that other people recognize | Chess | Elo, clubs, tournaments |
| Competitive ladder with opponents at every level | Chess | Deeper pool and better matchmaking |
| Deliberate practice habits | Chess | The study infrastructure exists |
| Probabilistic and constraint reasoning | Minesweeper, especially no-guess | Clean uncertainty, pure deduction mode |
| Transferable reasoning for work | Neither | Do math, competitive programming, or build a solver |
| Maximum transferable skill per hour | Neither | Choose the domain you actually want to be good at |

**The uncomfortable conclusion:** if the question is "which game makes me smarter", the answer is neither, and the research is not ambiguous about it. If the question is "which game gives me something I value", the answer depends on whether you value flow (Minesweeper) or legibility and competition (chess).

## 6. How to make the hours pay

### 6.1 If you keep playing Minesweeper

Change the mix, not the game. A 65-minute session:

| Block | Time | Purpose |
|---|---|---|
| Beginner warm-up | 5 min | Hand speed only |
| Pattern drills | 10 min | One pattern at a time, accuracy before speed |
| No-guess hard or evil | 30 min | The deduction gym |
| Expert speed runs | 15 min | 3BV/s and mouse fluency |
| Error log | 5 min | Calibration |

Rules that matter more than the schedule:

1. **No beginner games outside the warm-up.** They are the cigarette of this hobby: instantly rewarding, and they teach nothing once the board is mastered.
2. **Classify every loss.** (a) logic error: missed a deduction; (b) counting error: ignored the global mine count; (c) forced guess: unavoidable; (d) misclick. Only (a) and (b) are fixable. Track their rate weekly.
3. **Write the probability before every guess.** Then check it against a solver afterwards. Ten guesses a session is enough to build calibration.
4. **Build a solver.** Constraint propagation plus enumeration plus a small UI. This is the project that converts the hours into code: CSP, backtracking, probability, and performance work, all directly relevant to engineering. It is also the honest answer to "what did 1,228 hours produce".
5. **Teach it.** Write the pattern guide you wish you had at hour 100. Teaching is the abstraction step the game never forces on you.
6. **Bridge to work explicitly.** Three mappings worth writing on a card: debugging is constraint elimination; incident triage is Bayesian updating under time pressure; estimation is expected value with a known mine count. The mapping is the transfer.

### 6.2 If you switch to chess in 2027

Run it as a 12-week experiment, not a vibe shift:

| Weeks | Focus | Metric |
|---|---|---|
| 1-2 | Rules, basic mates, tactical motifs | 200 puzzles, accuracy |
| 3-6 | 100 rated games, one opening for each colour | Rating after 100 games |
| 7-10 | Endgames: K+P vs K, Lucena, Philidor | Conversion rate in won endgames |
| 11-12 | Review 20 losses with an engine | Blunder rate per game |

Success criteria: rating delta against the baseline, blunder rate down, and enjoyment rating at week 12. If the honest answer at the end is "I liked Minesweeper more", that is a valid result and it cost you 12 weeks instead of a year.

Cost warning: chess improvement is not mostly playing. At higher levels it is opening memorization, endgame study, and coached analysis. If you do not enjoy studying chess, you will plateau at the level your pattern recognition carries you to, which is fine but is not the "benefit" you were shopping for.

## 7. The arithmetic of 1,228 hours

- 1,228 hours is 51.2 days of continuous play. At one hour a day, that is 3.4 years. At two hours a day, 20 months.
- The same time buys roughly 30 university courses at 40 hours each, a language to B2 at 600 to 800 hours, or three to six shipped side projects at 200 to 400 hours.
- Hobbies do not need a return on investment. The mistake is not playing; the mistake is claiming a return you do not have. If the goal was flow, 1,228 hours of flow is a good purchase. If the goal was "become smarter", it was a bad purchase at any price.
- Sunk cost is irrelevant to the next hour. The only question is what the next 1,000 hours should buy.

## 8. What I am actually going to do

1. **Keep Minesweeper, change the mix.** Beginner only as a warm-up; no-guess hard and evil as the main course; expert as the speed channel.
2. **Run the chess pilot in early 2027** with the 12-week plan and the three metrics above. Decide with data, not with the feeling that chess is more respectable.
3. **Build the Minesweeper solver.** This is the extraction project: the one artifact that turns 1,228 hours of tacit pattern recognition into explicit, transferable, employable knowledge.
4. **Re-read this note in three months** and check whether the play changed or only the intention changed.

## Knowledge Connections

- [[01_how-to-read-a-research-paper]]: the transfer literature is a good exercise in reading effect sizes, control groups, and publication bias.
- [[02_root-of-all-knowledge]]: "what is worth knowing" is the same question as "what is worth practicing", and a game is a very narrow domain.
- [[03_knowledge-communication]]: teaching is the abstraction step; if you cannot explain the principle, it will not transfer.
- [[04_logical-fallacies]]: "I play X, therefore I am smarter at Y" is a post hoc fallacy with a confound.
- [[05_dunning-kruger-effect]]: fluency in a game feels like general competence. That feeling is the trap.
- [[07_kinds-of-knowledge]]: Minesweeper skill is procedural and tacit, which is exactly why it is hard to verbalize and hard to transfer.
- [[09_computing-and-ict]]: constraint satisfaction, NP-completeness, and the solver project.

## Key Takeaways

- "Benefit" is three questions: fun, domain skill, transfer. Minesweeper scores high on the first two and near zero on the third.
- The game trains constraint propagation, pattern recognition, decision under uncertainty, and impulse control. All real, all narrow.
- Far transfer from brain training and games is approximately zero after bias correction. Chess is not exempt: its math effect vanishes against an active control group.
- Chess's real advantage is legibility: a portable rating, a study culture, coaches, and a social scene. That is a social advantage, not a cognitive one.
- My stats show the fix is mode mix, not a new game: 46.6% of wins are beginner, 6.0% are no-guess.
- Transfer has to be built: name the principle, practice it in the target domain, get feedback there, teach it.
- The highest-value artifact from 1,228 hours is a solver and a written guide, not another 1,000 hours.

## References (APA)

- Bechtel, S. (n.d.). *Minesweeper information page: What is 3BV?* http://www.stephan-bechtel.de/3bv.htm
- Bilalić, M., McLeod, P., & Gobet, F. (2007). Does chess need intelligence? A study with young chess players. *Intelligence, 35*(5), 457-470. https://doi.org/10.1016/j.intell.2006.09.005
- Chase, W. G., & Simon, H. A. (1973). Perception in chess. *Cognitive Psychology, 4*(1), 55-81. https://doi.org/10.1016/0010-0285(73)90004-2
- Csikszentmihalyi, M. (1990). *Flow: The psychology of optimal experience*. Harper & Row.
- Duke, A. (2018). *Thinking in bets: Making smarter decisions when you do not have all the facts*. Portfolio.
- Kaye, R. (2000). Minesweeper is NP-complete. *The Mathematical Intelligencer, 22*(2), 9-15. https://doi.org/10.1007/BF03025367
- Minesweeper.online. (2026). *Coffee bean: Player profile 5265646* [Data set]. https://minesweeper.online/player/5265646 (retrieved 2026-11-29)
- Minesweeper.now. (n.d.). *Does Minesweeper improve your brain?* https://minesweeper.now/minesweeper-brain-benefits
- Morris, C. D., Bransford, J. D., & Franks, J. J. (1977). Levels of processing versus transfer appropriate processing. *Journal of Verbal Learning and Verbal Behavior, 16*(5), 519-533. https://doi.org/10.1016/S0022-5371(77)80016-9
- Owen, A. M., Hampshire, A., Grahn, J. A., Stenton, R., Dajani, S., Burns, A. S., Howard, R. J., & Ballard, C. G. (2010). Putting brain training to the test. *Nature, 465*(7299), 775-778. https://doi.org/10.1038/nature09042
- Sala, G., Aksayli, N. D., Tatlidil, K. S., Tatsumi, T., Gondo, Y., & Gobet, F. (2019). Near and far transfer in cognitive training: A second-order meta-analysis. *Collabra: Psychology, 5*(1). https://doi.org/10.1525/collabra.203
- Sala, G., & Gobet, F. (2016). Do the benefits of chess instruction transfer to academic and cognitive skills? A meta-analysis. *Educational Research Review, 18*, 46-57. https://doi.org/10.1016/j.edurev.2016.02.002
- Sala, G., & Gobet, F. (2017). Does chess instruction improve mathematical problem-solving ability? Two experimental studies with an active control group. *Learning & Behavior, 45*(4), 414-421. https://doi.org/10.3758/s13420-017-0280-3
- Sala, G., Tatlidil, K. S., & Gobet, F. (2018). Video game training does not enhance cognitive ability: A comprehensive meta-analytic investigation. *Psychological Bulletin, 144*(2), 111-139. https://doi.org/10.1037/bul0000139
- Salomon, G., & Perkins, D. N. (1989). Rocky roads to transfer: Rethinking mechanisms of a neglected phenomenon. *Educational Psychologist, 24*(2), 113-142. https://doi.org/10.1207/s15326985ep2402_1
- Simons, D. J., Boot, W. R., Charness, N., Gathercole, S. E., Chabris, C. F., Hambrick, D. Z., & Stine-Morrow, E. A. L. (2016). Do "brain-training" programs work? *Psychological Science in the Public Interest, 17*(3), 103-186. https://doi.org/10.1177/1529100616661983

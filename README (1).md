---
description: >-
  A Windows desktop application that solves the Travelling Salesman Problem with
  a genetic algorithm.
hidden: true
noIndex: true
noRobotsIndex: true
---

# MetaheuristicOptimizationNTP

> _Scatter a handful of towns across a blank canvas, and ask a simple question: what is the shortest road that visits every one of them and brings you home? Then step back and let evolution answer._

**MetaheuristicOptimizationNTP** is a Windows desktop application that solves the **Travelling Salesman Problem (TSP)** with a **genetic algorithm**. It is written in C# with WPF and the MVVM pattern, and it treats optimisation as something you can _watch_: tangled, chaotic routes untie themselves generation by generation until a clean, near-optimal tour emerges on the canvas.

It is also a small laboratory. Every evolution step (which parents were chosen, which crossover and mutation were applied, whether the child was any good) can be recorded, stored in SQLite and picked over afterwards, so you can ask not only _"did it work?"_ but _"which operators did the work?"_

## The problem

The Travelling Salesman Problem is one of the most famous puzzles in computer science, and its rules fit in a sentence: given a set of towns, find the shortest closed tour that visits each town exactly once.

The trouble is the size of the search space. For `n` towns with symmetric distances there are `(n − 1)! / 2` distinct tours, and that number explodes:

| Towns |         Distinct tours |
| ----: | ---------------------: |
|     5 |                     12 |
|     8 |                  2,520 |
|    10 |                181,440 |
|    15 |         43,589,145,600 |
|    20 | 60,822,550,204,416,000 |
|    30 |           ≈ 4.4 × 10³⁰ |
|    50 |           ≈ 3.0 × 10⁶² |

Checking every tour (brute force) is hopeless beyond a dozen or so towns, and no known algorithm solves the general problem exactly in polynomial time. This is where **metaheuristics** earn their keep. They do not promise the perfect answer; they promise a _very good_ answer, quickly, by searching intelligently instead of exhaustively.

A **genetic algorithm** does this by borrowing from biology. It keeps a _population_ of candidate tours, lets the fitter ones _reproduce_ (mixing their route fragments through **crossover**), occasionally introduces random changes (**mutation**), and lets the weakest die off. Over many generations the population as a whole drifts towards shorter and shorter tours, with no one ever having told it what a good route looks like.

## Features

* **Interactive problem editor**: click to place towns, drag to move them, right-click to remove them. Every change is persisted immediately.
* **A full genetic-algorithm toolkit**: tournament selection, **three crossover operators** (Partially Mapped, Cycle, Order) and **four mutation operators** (Swap, Insert, Inversion, Scramble), each of which can be switched on or off.
* **Live evolution**: run continuously, stop and resume, or advance one step at a time. The best route is drawn on the canvas while the whole population is listed beside it, sorted by fitness.
* **Inspect any solution**: click any individual in the population list to see its route drawn on the canvas.
* **Experiment tracking**: save a run with a complete step-by-step evolution log, a snapshot of the towns, and a PNG preview of the best route.
* **Run history**: browse, sort, filter, rename, annotate and delete your saved runs.
* **User accounts**: register, log in, change your username or password, or delete your account.
* **Safe upgrades**: EF Core migrations with an automatic one-time backup of older databases.

## Tech stack

| Area               | Technology                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------ |
| Language / runtime | C# (`LangVersion` preview), .NET 10 (`net10.0-windows`)                                                |
| UI                 | WPF, MVVM via [CommunityToolkit.Mvvm](https://learn.microsoft.com/dotnet/communitytoolkit/mvvm/) 8.4.2 |
| Persistence        | Entity Framework Core 10 with SQLite, code-first migrations                                            |
| Other packages     | WPF-UI 4.3.0, Microsoft.AspNetCore.Identity.EntityFrameworkCore, SQLitePCLRaw                          |
| Tooling            | `dotnet-ef` 10.0.10 (local tool, see `dotnet-tools.json`)                                              |

## Getting started

### Requirements

* Windows (the project targets `net10.0-windows` and uses WPF)
* [.NET 10 SDK](https://dotnet.microsoft.com/download)
* Visual Studio or JetBrains Rider (optional)

### Build and run

```powershell
git clone https://github.com/LeviAckerman69/MetaheuristicOptimizationNTP.git
cd MetaheuristicOptimizationNTP
dotnet run --project MetaheuristicOptimizationNTP.csproj
```

You can also open `MetaheuristicOptimizationNTP.slnx` in Visual Studio and press **F5**.

On first launch the application creates its database and applies all migrations automatically. The database lives at:

```
%LOCALAPPDATA%\MetaheuristicOptimizationNTP\tsp.db
```

## A tour of the application

{% stepper %}
{% step %}
## Draw the world

| Action                     | Result                                       |
| -------------------------- | -------------------------------------------- |
| Left-click on empty canvas | Adds a town named `Town N`                   |
| Left-click and drag a town | Moves it (it stays inside the canvas)        |
| Right-click a town         | Removes it                                   |
| **Towns → Manage towns…**  | Edit a town's name and exact X/Y coordinates |
| **Towns → Clear towns…**   | Deletes all towns (asks for confirmation)    |

At least **three towns** are needed before evolution can start. Adding, removing or moving a town clears the current population and experiment, because the old routes no longer describe the problem. While a drag is in progress the town moves only as a preview, and the coordinates are committed to the database when you release the mouse.
{% endstep %}

{% step %}
## Configure and seed a population

1. Click **Configure…** and tick the crossover and mutation operators you want in play (at least one of each). Cancel discards your changes; Confirm applies them.
2. Enter the population **Size** (minimum 5, default 100).
3. Click **Create population**. Random routes are generated and listed from best (shortest) to worst. Select any one to draw it on the canvas.
{% endstep %}

{% step %}
## Let it evolve

* **Step** performs a single evolution step, which is ideal for seeing exactly what one crossover and one mutation do.
* **Evolve** runs continuously, and the button becomes **Stop**. Stopping and resuming continues the same experiment.

While evolution is running, the problem, the size field and the configuration are locked so that nothing can change underneath the algorithm.
{% endstep %}

{% step %}
## Keep what you find

Log in, stop evolution, then use **Runs → Save current run…**, and revisit it later through **Runs → Run history…** (see [Experiment runs](<README (1).md#experiment-runs>)).
{% endstep %}
{% endstepper %}

***

## The algorithm in depth

This is the heart of the project. Everything below describes what the code in `Structures/`, `Helper/` and `ViewModel/MainViewModel/Optimisation.cs` actually does.

### 1. Representation and fitness

A candidate solution is a **permutation of town indices**. With eight towns, `[0, 5, 2, 3, 4, 1, 6, 7]` means: start at town 0, go to town 5, then 2, 3, 4, 1, 6, 7, and finally return to town 0.

This **path (permutation) encoding** is a natural fit for TSP because it makes invalid tours impossible to represent: every town appears exactly once by construction. The price is that the classic textbook operators (single-point crossover, flipping a bit) would immediately break that guarantee. Cutting two permutations and gluing the halves together produces duplicated and missing towns. That is why this project uses **permutation-aware operators** that are designed to always return a valid tour.

The **fitness** of a solution is the **total length of the closed tour**:

```
fitness = Σ distance(town[perm[i]], town[perm[(i + 1) mod n]])    for i = 0 … n − 1
```

Distances are Euclidean, measured in canvas coordinates. The modulo closes the loop by connecting the last town back to the first. Because we want short tours, **lower fitness is better**, and "best" always means "smallest".

One subtlety worth knowing: a tour is a _cycle_, so the same route has many equivalent permutations. Rotating the permutation (starting somewhere else) or reversing it describes exactly the same tour, giving `2n` representations of every tour. The algorithm does not normalise these away, so two very different-looking permutations can be the same route. Positional operators such as PMX and Cycle crossover are sensitive to this, which is part of why they behave differently from Order crossover.

### 2. The initial population

`Population.Populate` creates `Size` random permutations (a shuffled `0 … n − 1`), evaluates each one, and stores them **sorted by ascending fitness**. Solutions are numbered from 1 in creation order, and the counter is reset whenever a new population is created. The sorted order is an invariant that the whole algorithm leans on: **index 0 is always the champion, and the last index is always the weakest.**

A random tour is usually terrible, a chaotic scribble crossing itself again and again. This is the "primordial soup" from which the evolutionary process starts, and the dramatic untangling you see in the first few hundred steps is the algorithm doing its easiest work.

### 3. Parent selection: tournaments

Selection decides who gets to reproduce. This project uses **tournament selection** (`Helper/ParentSelectionHelper.cs`):

{% stepper %}
{% step %}
## Draw candidates

Draw `k` distinct random individuals from the population.
{% endstep %}

{% step %}
## Choose the parent

The one with the lowest fitness (the shortest tour) wins the tournament and becomes a parent.
{% endstep %}
{% endstepper %}

Parent A is chosen from a tournament of size `min(5, population)`. Parent B is chosen from a tournament of size `min(5, population − 1)` that **excludes parent A**, so an individual is never crossed with itself.

Tournament size is the dial that controls **selection pressure**. With `k = 1` it would be pure random choice, with no evolutionary pressure at all. As `k` grows the best individuals dominate reproduction and the population converges faster, at the risk of losing diversity too early. A tournament of 5 is a common, moderate compromise. A pleasant property of tournaments is that they depend only on _rank_, not on the raw fitness values, so the algorithm behaves the same whether your tours are 300 pixels long or 30,000.

### 4. Crossover operators

Crossover takes two parents and produces a child that inherits from both. For permutations the challenge is doing so **without ever creating a duplicate or dropping a town**. Three classic solutions are implemented (`Structures/Solution/Crossover.cs`).

All the worked examples below use the same two parents (positions 0 to 7):

```
Parent A:  0  1  2  3  4  5  6  7
Parent B:  3  7  4  0  6  1  5  2
```

In the code, two of the three operators choose a random cut segment `[start, end)` that **wraps around the end of the array**, so a segment may cross the boundary. The examples use `start = 2`, `end = 5`, which selects positions 2, 3 and 4. Because `start ≠ end` is enforced, the segment is never empty, and it is never the whole tour either.

#### Partially Mapped Crossover (PMX)

PMX hands a block of parent A to the child untouched, then fills the rest from parent B, repairing any conflicts through a _mapping_ built from the swapped block.

**How it works**

{% stepper %}
{% step %}
## Copy A's segment

Copy A's segment into the child at the same positions.
{% endstep %}

{% step %}
## Record the mapping

While copying, record a mapping `A[i] → B[i]` for every position in the segment.
{% endstep %}

{% step %}
## Fill remaining positions

For each remaining position, take parent B's value. If that value is already in the child (it lies in A's segment), follow the mapping repeatedly until you reach a value that is not, and use that instead.
{% endstep %}
{% endstepper %}

**Worked example**

```
Segment (positions 2-4) copied from A:      _  _  2  3  4  _  _  _
Mapping:                                    2→4,  3→0,  4→6

Position 5: B has 1 – free            →  1
Position 6: B has 5 – free            →  5
Position 7: B has 2 – taken; 2→4, 4→6 →  6   (6 is free)
Position 0: B has 3 – taken; 3→0      →  0   (0 is free)
Position 1: B has 7 – free            →  7

Child:  0  7  2  3  4  1  5  6
```

**Character.** PMX preserves the _absolute position_ of a whole block from A and, where it can, the positions from B as well. It tends to keep a good deal of positional structure from both parents. It runs in roughly linear time.

#### Cycle Crossover (CX)

Cycle crossover takes a radically different view: every position in the child must get its value from _one parent or the other, at that same position_. No town is ever moved to a new index.

**How it works**

{% stepper %}
{% step %}
## Start a cycle

Pick a random starting position. Copy A's value there.
{% endstep %}

{% step %}
## Jump through A

Look at B's value at that position, find where _that value_ sits in A, and jump to that position. Copy A's value there.
{% endstep %}

{% step %}
## Close the cycle

Repeat until the jump leads back to a position already filled. This closed loop of positions is a _cycle_.
{% endstep %}

{% step %}
## Fill remaining positions

Fill every remaining position from parent B.
{% endstep %}
{% endstepper %}

**Worked example** (start position 1)

```
pos 1: take A[1]=1.   B[1]=7 sits at A-position 7  → jump to 7
pos 7: take A[7]=7.   B[7]=2 sits at A-position 2  → jump to 2
pos 2: take A[2]=2.   B[2]=4 sits at A-position 4  → jump to 4
pos 4: take A[4]=4.   B[4]=6 sits at A-position 6  → jump to 6
pos 6: take A[6]=6.   B[6]=5 sits at A-position 5  → jump to 5
pos 5: take A[5]=5.   B[5]=1 sits at A-position 1  → already filled: cycle closed

Cycle positions {1,2,4,5,6,7} come from A; the rest {0,3} come from B:

Child:  3  1  2  0  4  5  6  7
```

**Character.** CX is beautifully simple and makes valid permutations by construction, but it is _conservative_. If the two parents form one big cycle, the child is simply a copy of A, and if the parents are identical the child is identical too. It is also the operator most affected by the rotation/reflection redundancy described earlier. Cost is `O(n²)` in the worst case because of the repeated index lookups.

#### Order Crossover (OX)

Order crossover cares about **the order in which towns are visited** rather than the exact index they occupy, which is arguably what matters most for a route.

**How it works**

{% stepper %}
{% step %}
## Copy A's segment

Copy A's segment into the child at the same positions.
{% endstep %}

{% step %}
## Read B

Read parent B from its start, skipping any town already in the child.
{% endstep %}

{% step %}
## Fill empty slots

Drop those towns into the child's empty slots from left to right.
{% endstep %}
{% endstepper %}

**Worked example**

```
Segment (positions 2-4) copied from A:   _  _  2  3  4  _  _  _

B read in order: 3 (taken), 7, 4 (taken), 0, 6, 1, 5, 2 (unused)
Empty slots, left to right: positions 0, 1, 5, 6, 7

Fill: 7 → pos 0,  0 → pos 1,  6 → pos 5,  1 → pos 6,  5 → pos 7

Child:  7  0  2  3  4  6  1  5
```

The relative order of the filled towns (7, 0, 6, 1, 5) is exactly their relative order in B. That is the "order" in Order crossover.

**Character.** OX transmits a contiguous block of A and the _relative ordering_ of the remainder from B. For a problem where the sequence of visits is what counts, that is a well-matched inheritance. Cost is `O(n²)` because each placement checks the child for duplicates.

{% hint style="info" %}
**A note on variants.** Textbook OX often starts filling _after_ the second cut point and wraps around. This implementation fills from the left edge of the array instead. Both are valid order-preserving schemes, so this is a simpler variant rather than a mistake.
{% endhint %}

#### Crossover at a glance

| Operator | What it inherits from A | What it inherits from B                   | Preserves          | Worst-case cost |
| -------- | ----------------------- | ----------------------------------------- | ------------------ | --------------- |
| **PMX**  | One block, in place     | Remaining towns, repaired via the mapping | Absolute positions | `O(n)` typical  |
| **CX**   | One cycle of positions  | All positions outside the cycle           | Positions, exactly | `O(n²)`         |
| **OX**   | One block, in place     | Relative order of the remaining towns     | Relative order     | `O(n²)`         |

### 5. Mutation operators

Crossover recombines what the population already knows. **Mutation injects what it does not**: small random changes that rescue lost genetic material and keep the search from stagnating. In this project **every child is mutated** after crossover, using one operator chosen uniformly at random from those enabled. Mutations live in `Structures/Solution/Mutation.cs`.

The most useful way to think about a mutation on a tour is by **how many edges (road segments) it changes**. A small mutation tweaks a few roads and keeps the rest of a good tour intact; a large one reshuffles a whole region. The examples below all mutate the same starting tour, `[0 1 2 3 4 5 6 7]`.

#### Swap Mutation

Pick two different positions at random and exchange the towns there.

```
Before:  0  1  2  3  4  5  6  7
Swap positions 1 and 5
After:   0  5  2  3  4  1  6  7
```

Edges removed: `0–1, 1–2, 4–5, 5–6`. Edges added: `0–5, 5–2, 4–1, 1–6`. A swap alters **up to four edges** (three, if the two towns are neighbours). It is a small, local, easy-to-reason-about change.

#### Insert Mutation

Pick a town, pluck it out of the tour, and re-insert it at a different position.

```
Before:  0  1  2  3  4  5  6  7
Move the town at position 1 to position 5
After:   0  2  3  4  5  1  6  7
```

Edges removed: `0–1, 1–2, 5–6`. Edges added: `0–2, 5–1, 1–6`. Insert changes **three edges**. It is the natural way to "re-home" one town that is sitting in the wrong part of the route, and the neighbours it leaves behind simply close ranks.

#### Inversion Mutation

Choose a segment of the tour and **reverse** it. The segment length is `⌈0.2 × n⌉` (20% of the towns), with a **minimum of 3**:

| Towns (n)      |  5 | 10 | 15 | 16 | 20 | 50 | 100 |
| -------------- | -: | -: | -: | -: | -: | -: | --: |
| Segment length |  3 |  3 |  3 |  4 |  4 | 10 |  20 |

```
Before:  0  1  2  3  4  5  6  7
Reverse the 3 towns starting at position 2
After:   0  1  4  3  2  5  6  7
```

The segment is allowed to **wrap around the end of the array**. Starting at position 6 with length 3 covers positions 6, 7 and 0:

```
Before:  0  1  2  3  4  5  6  7
After:   6  1  2  3  4  5  0  7
```

Edges removed: `1–2, 4–5`. Edges added: `1–4, 2–5`. Only **two edges change**, and this is no accident: reversing a section of a tour is precisely the classic **2-opt move**, the most famous local-improvement step in TSP. It is the operator that most directly _uncrosses_ a route, because two crossing roads are exactly the situation a segment reversal repairs. (When the segment happens to be the entire tour, which can occur only for the smallest problems, reversing it describes the same cycle backwards and changes nothing.)

#### Scramble Mutation

Choose a segment (same length rule as inversion) and **shuffle** it into a random order.

```
Before:  0  1  2  3  4  5  6  7
Shuffle the 3 towns starting at position 2   (one possible outcome)
After:   0  1  4  2  3  5  6  7
```

Scramble can alter up to `L + 1` edges for a segment of length `L`, which makes it the **most disruptive** operator on offer, and the one best suited to shaking a stalled population loose. On small segments it can occasionally leave a few edges intact, as `2–3` survives in the example above.

#### A safety net

After every swap, insert, inversion or scramble the code verifies that the result still contains every town exactly once, and throws if it does not. The operators are designed never to trip it; the check exists so that a future bug is caught loudly instead of silently corrupting a population.

#### Mutation at a glance

| Operator      | Edges changed | Flavour            | Typical role                             |
| ------------- | ------------: | ------------------ | ---------------------------------------- |
| **Swap**      |       up to 4 | Local, small       | Fine-tuning                              |
| **Insert**    |             3 | Local, small       | Relocating a single misplaced town       |
| **Inversion** |             2 | Structured (2-opt) | Removing crossings and untangling        |
| **Scramble**  | up to `L + 1` | Disruptive         | Restoring diversity, escaping stagnation |

### 6. Replacement: the survival rule

This GA is **steady-state**. Rather than building an entire new generation and discarding the old one, each step produces **one** offspring and lets it compete for a place in the existing population.

The mutated child is evaluated, inserted at its correct sorted position, and then the **last (worst) individual is removed**. The consequence is a clean rule:

{% hint style="info" %}
**The child survives unless it is strictly worse than every member of the population.**

(A child that ties the worst member survives.)
{% endhint %}

Two properties follow directly:

* **The best tour can never be lost.** Because only the worst individual is ever removed, the champion is immune. The best fitness in the population is therefore monotonically non-increasing, so it can only improve or stay the same.
* **Most children do not survive**, particularly late in a run, once the population is full of good tours that are hard to beat. That is normal. It also makes the _survival flag_ in the step log a meaningful measure of progress.

### 7. The whole step, and what it costs

```mermaid
flowchart TD
    P["Population<br/>(sorted, best first)"] --> SA["Tournament selection<br/>parent A"]
    P --> SB["Tournament selection<br/>parent B (excluding A)"]
    SA --> X["Pick a random enabled crossover"]
    SB --> X
    X --> EC["Evaluate child"]
    EC --> M["Pick a random enabled mutation"]
    M --> EM["Evaluate mutated child"]
    EM --> Q{"Strictly worse than<br/>every member?"}
    Q -- "No" --> I["Insert at sorted position<br/>remove the worst"]
    Q -- "Yes" --> D["Discard the child"]
    I --> L["Append step to the evolution log"]
    D --> L
```

Before evolution is allowed to start, the application checks that there are at least three towns, that a population of the right size for the current towns exists, and that at least one crossover and one mutation are enabled.

Roughly speaking, with `P` the population size and `n` the number of towns:

| Part of a step                               | Cost                                  |
| -------------------------------------------- | ------------------------------------- |
| Tournament selection (twice)                 | small, bounded by the tournament size |
| Crossover                                    | `O(n)` for PMX, `O(n²)` for CX and OX |
| Mutation (including the validity check)      | `O(n)`                                |
| Fitness evaluation (twice: child and mutant) | `O(n)` each                           |
| Sorted insertion and removal                 | `O(P)`                                |

For typical classroom-sized problems (tens of towns, populations of a hundred or so) a single step takes a tiny fraction of a millisecond, which is why continuous evolution can run thousands of steps per second.

**Running continuously.** _Evolve_ repeatedly executes steps in small batches of about 8 ms, publishes the current best solution to the UI, then yields for 16 ms before the next batch. This keeps the window responsive and the canvas animation smooth, and the **Stop** button cancels cleanly between batches.

### 8. Choosing operators

The configuration dialog is there to be played with, and the step log exists so you can test your hunches. As a starting framework (these are the common expectations from the TSP literature, not guarantees; your own runs are the real evidence):

* **Start with everything on.** A mix of operators is robust, and the log will tell you which ones are pulling their weight.
* **For TSP, order and adjacency matter more than absolute position**, so **OX** is often a strong performer, while **CX** is the most conservative and can stall on populations that have become similar.
* **Inversion is the problem-aware mutation**: it is a 2-opt move, so it is directly aimed at the crossing roads that make a tour long.
* **Scramble is a diversity tool.** Too much of it can undo good work; too little and the population may settle into a rut.
* **Compare fairly.** Run each configuration several times from fresh populations, because random starts vary a lot, and use the saved step logs to compare observed gains rather than judging by a single lucky run.

## Experiment runs

### Saving a run

Create a population, evolve it, then stop evolution. While logged in, choose **Runs → Save current run…** and enter a name and optional notes. The saved summary includes the owner, the population creation time, the initial best distance and the current best distance.

* Creating a new population starts a new experiment.
* Stopping and resuming evolution continues the same experiment.
* Changing town coordinates, or adding or removing towns, clears the current population and experiment.
* Saving again creates an independent snapshot; earlier saved runs are never modified.

### What a run contains

Each saved run includes **all completed evolution steps** since the population was created, whether performed manually or during continuous evolution. Steps stay in memory until you save the run, at which point the run and its complete log are written together.

Each step records:

* both parent IDs, their permutations and fitness values
* the crossover name, resulting permutation and fitness
* the mutation name, resulting permutation and fitness
* the population's best fitness before and after the step
* whether the offspring survived replacement

Permutations are stored as comma-separated, zero-based town indices. A JSON text column on the run (`TownSnapshot`) keeps the town IDs, names and coordinates those indices refer to, so later edits or deletions of towns do not change historical data. This is database storage, not a separate JSON file.

New saves also include a **PNG of the best route**, with town labels, in the `ExperimentRuns.RoutePreview` BLOB column. Runs saved before this feature was added show a "No route preview was saved" message.

{% hint style="warning" %}
Runs saved before step logging and town snapshots were introduced have neither, and their history cannot be reconstructed.
{% endhint %}

### Run history

Open **Runs → Run history…** while logged in.

* **Sort** by newest, oldest, name (A–Z / Z–A) or final distance (ascending / descending).
* **Filter** by name, inclusive start and end dates, and maximum final distance, then choose **Apply / Refresh**. **Clear filters** shows all your runs again.
* Select a run to **edit its name and notes**, **inspect its evolution steps**, view its **route preview**, or **delete** it (with confirmation). Recorded distances and steps do not change when you edit the description. Closing the window or selecting another run discards unsaved edits.
* **Improvement (%)** is `(initial − final) / initial × 100`, or _N/A_ when the initial distance is zero. It is calculated on the fly and not stored.
* The **Owner** column is looked up from `Users` through the run's `UserId`, so a username change shows up after refreshing.

Deleting a run deletes its steps. Deleting an account deletes all of its runs and their steps.

## Analysing your results

Smaller fitness (route distance) is better. Three measures fall straight out of each logged step:

| Measure                                        | Formula                                                  |
| ---------------------------------------------- | -------------------------------------------------------- |
| Crossover improvement versus the better parent | `min(ParentAFitness, ParentBFitness) − CrossoverFitness` |
| Mutation improvement                           | `CrossoverFitness − MutationFitness`                     |
| Actual best-route improvement for the pair     | `BestFitnessBefore − BestFitnessAfter`                   |

Keep negative crossover and mutation differences, since they represent _worse_ results. Include unsuccessful steps when calculating attempt counts and success rates. These measures describe observed outcomes; they do not prove that an algorithm is inherently superior across different problems or run conditions.

Because the log lives in an ordinary SQLite file, you can interrogate it with any SQLite tool (for example _DB Browser for SQLite_) once you have copied `tsp.db` somewhere safe. For instance, to compare crossover operators by how often their children survived and how much they gained on the better parent:

```sql
SELECT CrossoverAlgorithm,
       COUNT(*)                                              AS Attempts,
       AVG(OffspringSurvived)                                AS SurvivalRate,
       AVG(MIN(ParentAFitness, ParentBFitness) - CrossoverFitness) AS AvgGainVsBetterParent
FROM   EvolutionSteps
GROUP  BY CrossoverAlgorithm
ORDER  BY SurvivalRate DESC;
```

and the same idea for mutations:

```sql
SELECT MutationAlgorithm,
       COUNT(*)                                  AS Attempts,
       AVG(CrossoverFitness - MutationFitness)   AS AvgMutationGain,
       SUM(BestFitnessBefore - BestFitnessAfter) AS TotalBestRouteImprovement
FROM   EvolutionSteps
GROUP  BY MutationAlgorithm
ORDER  BY AvgMutationGain DESC;
```

A negative average gain is not a bug. It is the honest signal that, on average, that operator made the child worse, and it is often the _correct_ behaviour for a disruptive operator that pays off only occasionally.

## Accounts

* **User → Register…** creates an account. Usernames are stored in lower case and must be 5–60 characters long.
* **User → Login / Logout** toggles the session, and the status bar shows who is logged in.
* **User → My account…** lets you change your username or password, or permanently delete your account and all of its saved runs.
* Saving and browsing runs require a logged-in user, and run history only ever shows the current user's runs.

Passwords are stored as SHA-256 hashes combined with a per-user salt (derived from the user's ID) and a random numeric pepper that is not stored and is recovered by trying every value at login. See [Known limitations](<README (1).md#known-limitations>).

## Database and migrations

The application applies EF Core migrations on startup instead of using `EnsureCreated`. Existing towns and accounts are preserved. Before upgrading a database created by an older version, the application makes a one-time SQLite backup beside it: `tsp.db.before-migrations.bak`. The initial migration accepts the existing `Towns` and `Users` tables without recreating them.

### Schema

```mermaid
erDiagram
    Users ||--o{ ExperimentRuns : owns
    ExperimentRuns ||--o{ EvolutionSteps : logs

    Towns {
        guid Id
        string Name
        double X
        double Y
    }
    Users {
        guid Id
        string Name
        string PasswordHash
    }
    ExperimentRuns {
        guid Id
        guid UserId
        string Name
        datetime StartedAt
        double InitialBestDistance
        double FinalBestDistance
        string Notes
        string TownSnapshot
        blob RoutePreview
    }
    EvolutionSteps {
        guid Id
        guid ExperimentRunId
        int StepNumber
        string CrossoverAlgorithm
        string MutationAlgorithm
        double BestFitnessBefore
        double BestFitnessAfter
        bool OffspringSurvived
    }
```

For readability, the diagram omits the per-step parent and child permutation and fitness columns. Migrations so far: `InitialDatabase`, `AddExperimentRuns`, `AddEvolutionSteps`, `AddRunRoutePreview`.

### Adding a schema change

From the repository folder:

```powershell
dotnet tool restore
dotnet ef migrations add DescribeYourChange --project MetaheuristicOptimizationNTP.csproj --output-dir Database/Migrations
```

Restart the application to apply the migration. Do not use `EnsureCreated` alongside migrations.

## Architecture

### Project structure

```
MetaheuristicOptimizationNTP/
├── App.xaml / App.xaml.cs         Application entry point
├── Components/
│   └── TownDisplay.cs             Custom canvas: draws towns and routes, handles mouse input
├── Database/
│   ├── DatabaseConfig.cs          SQLite path in %LOCALAPPDATA%
│   ├── TspDbContext.cs            EF Core context, backup-and-migrate on startup
│   └── Migrations/                EF Core migrations
├── Helper/
│   ├── ParentSelectionHelper.cs   Tournament selection
│   ├── RoutePreviewHelper.cs      Renders the best route to a PNG
│   └── AlgorithmOptionHelper.cs   Copies operator settings between option lists
├── Services/
│   └── AuthenticationService.cs   Register, authenticate, update and delete accounts
├── Structures/
│   ├── Solution/                  Solution (permutation + fitness), Crossover.cs, Mutation.cs
│   ├── Population.cs              Sorted collection of solutions
│   ├── Town.cs, User.cs           Entities
│   ├── ExperimentRun.cs           Saved run entity
│   └── EvolutionStep.cs           Logged step entity
├── View/                          XAML windows and dialogs
└── ViewModel/
    ├── MainViewModel/             Partial class split by concern (optimisation, towns,
    │                              runs, authentication, configuration, canvas editing)
    ├── ConfigurationDialogViewModel.cs, AlgorithmOption.cs
    └── Login / Register / MyAccount / RunHistory / SaveExperimentRun / TownManagement
```

### Design notes

* **MVVM throughout.** Views are XAML with minimal code-behind. View models use `ObservableObject` / `ObservableValidator` and `[RelayCommand]` from CommunityToolkit.Mvvm, so commands enable and disable themselves as state changes (for example, you cannot save a run while evolution is running).
* **One view model, many files.** `MainViewModel` is a partial class split by responsibility (optimisation, towns, authentication, configuration, runs, canvas editing). The window's logic stays navigable without fragmenting it into artificial layers.
* **Operators as data.** Crossovers and mutations are wrapped in `AlgorithmOption<T>` objects holding a name, an enabled flag and a delegate. Adding a new operator means writing one method on `Solution` and registering one line in `ConfigurationDialogViewModel`; the UI, the random picker and the step log pick it up automatically.
* **Edit-on-a-copy configuration.** The configuration dialog works on a copy of the settings and writes them back only on _Confirm_, so _Cancel_ really does cancel.
* **A custom-drawn canvas.** `TownDisplay` is a lightweight `FrameworkElement` that renders towns and the selected route directly, and handles add, drag and remove with the mouse. Dragging is a preview that is committed (and rolled back on failure) only when the mouse is released.
* **Defensive persistence.** Database writes that can fail roll back the in-memory change and tell the user, rather than leaving the screen and the database disagreeing.
* **Reproducible history.** Because each saved run snapshots its towns and stores raw permutations, historical runs stay interpretable even after the live problem has changed.

## Known limitations

* **Distances are measured in canvas pixels.** Fitness is Euclidean distance between town coordinates, so the numbers have no real-world unit.
* **Fixed GA parameters.** Tournament size (5) and the 20% segment length for inversion and scramble are constants. Every child is mutated, and the replacement strategy always removes the worst solution. The population may contain duplicate routes, and nothing actively preserves diversity.
* **Operators are chosen uniformly.** Enabled operators are picked with equal chance; there is no per-operator weighting or adaptation.
* **Evolution runs on the UI thread** in short batches. This keeps things simple but means very large populations or town counts will reduce responsiveness.
* **Step logs grow quickly.** Every step stores four permutations as text, and the log is held in memory until saved. Very long runs produce large databases.
* **Password hashing is not a standard password-hashing scheme.** It uses a single SHA-256 pass with a salt and a small brute-forced pepper. For anything beyond a coursework project, use a dedicated algorithm such as PBKDF2 or Argon2 (for example through ASP.NET Core Identity's `PasswordHasher`).
* **Windows only**, because of WPF.

## Ideas for future work

* **More operators**: Edge Recombination crossover (which preserves adjacency directly), Or-opt and 3-opt style moves, and tournament-size or segment-length settings in the configuration dialog.
* **A hybrid (memetic) approach**: apply a short 2-opt local search to each child before replacement.
* **Adaptive operator selection**: use the logged success rates to weight operators during a run.
* **Diversity management**: reject duplicate tours, or normalise rotations and reflections so equivalent routes are recognised.
* **Background evolution**: move the algorithm off the UI thread for larger problems.
* **Convergence charts and CSV export** straight from the run history window.
* **Known-optimum benchmarks**: load standard TSP instances so results can be compared with published optima.

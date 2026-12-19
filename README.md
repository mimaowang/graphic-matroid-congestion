# The price of anarchy in spanning-tree congestion games

**For every fixed number of players $N \ge 5$, the worst-case ratio of equilibrium cost to minimum total cost is**

$$
\frac{5N-2}{2N+1}.
$$

Each player chooses a spanning tree of the same undirected network. An edge used by $k$ players costs each user $a_e k+b_e$, with both coefficients nonnegative. The ratio compares a pure Nash equilibrium with a coordinated choice of trees. For five players the sharp bound is $23/11$, so individual choices can more than double total cost.

The value is a supremum. For any smaller number, the proof gives a finite network whose ratio exceeds that number. The examples work with $b_e=0$ on every edge.

[Christodoulou and Koutsoupias](https://doi.org/10.1145/1060590.1060600) proved the upper bound for symmetric congestion games. [Fokkema, Hoeksma and Uetz](https://doi.org/10.1007/978-3-031-71033-9_21) showed that spanning trees can approach the bound for two, three and four players. They also obtained the limiting value $5/2$ as the number of players grows. Section 5 asks how to get a sharp construction for each remaining *fixed* player count. This repository supplies that construction.

## How the construction works

Start with a root and one other vertex. At each step take $N-1$ copies, identify their roots and attach new stars. A star has one edge to the root and one spoke to each copy. In a coordinated profile, the players split the star's $N$ edges among themselves. In the equilibrium, one or two players use the whole star.

Why would a player keep such a tree? Give each nonroot vertex a charge that depends on the player. Every edge in a possible replacement tree costs at least the charge at either nonroot endpoint once that player switches. Growing the replacement tree from the root charges each new vertex to a different edge. The proposed tree costs exactly the sum of the charges, so no switch saves money.

The difficulty is the last layer, where some players still need a connection to the root. Connecting them directly can be expensive. The proof switches between one-player and two-player stars to control the cost of these unfinished connections. If a smaller ratio bounded every finite network, each expansion would tighten the implied bound on the preceding layer by a fixed amount. Eventually even the initial vertex would violate it.

## Lean verification

[GraphicPoA.lean](GraphicPoA.lean) imports the [LoopGT challenge](https://github.com/vectorsss/LoopGT/blob/ddff0027f39a52855e337d24bdabab2ecf7109d5/lean/LoopGT/Domains/AffineCongestion/Challenges/GraphicMatroidSymmetricNPlayers.lean) and its library of upper bounds. The Lake manifest pins the dependencies. With Git and [elan](https://github.com/leanprover/elan) installed, run these commands from the repository root.

```sh
lake exe cache get
lake build
```

- `GraphicPoA.solution` proves LoopGT's original `stmt`, including existence, the upper bound and sharpness.
- `GraphicPoA.sharpWithOptimum` gives a linear-cost game with a strictly positive optimal cost and a ratio above any proposed smaller bound.

To check the target and the axioms, save the following as `Check.lean` and run `lake env lean Check.lean`.

```lean
import GraphicPoA

example : LoopGT.AffineCongestion.Challenges.GraphicMatroidSymmetricNPlayers.stmt :=
  GraphicPoA.solution

#print axioms GraphicPoA.solution
#print axioms GraphicPoA.sharpWithOptimum
```

Both proofs use only `propext`, `Classical.choice` and `Quot.sound`.

## Authorship

Han Wu. I worked with OpenAI Codex to develop the mathematical proof and formalize it in Lean.

The code is licensed under [Apache 2.0](LICENSE).

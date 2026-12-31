# Return times for lacunary sequences of rational powers

[Read the paper (PDF)](paper/main.pdf) · [LaTeX source](paper/main.tex) · Yuri Odagiri

**Lean 4 formalization.** Lean proves Theorem 1.1, Corollary 1.2, Proposition 2.2 and all four lemmas. The proof for rational bases [applies the formalized Subspace Theorem](LacunaryReturn/Adelic.lean). Integer bases also admit an [elementary proof](LacunaryReturn/Divisor.lean). The proofs assume no unproved external theorem. The [axiom checks](checks/Verify.lean) show that the transitive axiom dependencies are confined to `propext`, `Classical.choice` and `Quot.sound`.

Every finite prefix of

$$
\frac23,\quad \left(\frac23\right)^3,\quad
\left(\frac23\right)^9,\quad \left(\frac23\right)^{27},\quad \ldots
$$

has a common denominator. What is the least positive integer $q$ for which multiplying **every term of the infinite sequence** by $q$ brings it within $e^{-t}$ of an integer?

For any rational $x=a/b>1$ in lowest terms and any integer $g\ge2$, write $\lVert y\rVert$ for distance to the nearest integer and set

$$
E_x(q)=\sup_{i\ge 0}\lVert qx^{-g^i}\rVert,\qquad
R_x(t)=\min\lbrace q\in\mathbb Z_{\ge1}:E_x(q)\le e^{-t}\rbrace\qquad(t>0).
$$

As $t\to\infty$, the limit points of $\log R_x(t)/t$ fill an interval $[\kappa,\kappa+1]$. **Its width is always one.** The base and the ratio $g$ determine where the interval lies. For $g=3$ and any integer base it is $[1/2,3/2]$. For the sequence above, Figure 1 plots the limiting value along $t_j=v3^j\log 3$. As $v$ varies, the graph has one jump of height one per period in $\log v$.

The ordinary and uniform approximation exponents are the reciprocals of the two endpoints,

$$
\limsup_{q\to\infty}\frac{-\log E_x(q)}{\log q}=\frac1\kappa,\qquad
\liminf_{Q\to\infty}\frac{-\log\min_{1\le q\le Q} E_x(q)}{\log Q}=\frac1{\kappa+1}.
$$

## Where the jump occurs

Put $c=g-1$, $\sigma=\log(x)/\log(a)$ and $s_j=(cj+g)/g^{j+1}$. Choose an integer $L\ge0$ with $s_{L+1}\le\sigma\le s_L$. At a shared endpoint either choice gives the same value of

$$
\kappa=L+\frac{L+1}{g^{L+1}\sigma-1}.
$$

In particular, $\widehat\omega=\omega/(1+\omega)$ for the ordinary exponent $\omega$ and the uniform exponent $\widehat\omega$. To locate the jump, set $v_\ast=(g^{L+1}\sigma-1)/(L+1)$ and fix $c/g<v\le c$. Along $t_j=vg^j\log a$ one has

$$
\lim_{j\to\infty}\frac{\log R_x(t_j)}{t_j}
=\begin{cases}
 L+1/v & v\le v_\ast ,\\
 L+1+1/v & v>v_\ast .
\end{cases}
$$

Equality belongs to the lower branch. The phase $c/g$ is represented by $c$ on the preceding scale. The limit is periodic in $\log v$ with period $\log g$.

On the first band, $(2g-1)/g^2\le\sigma\le1$, the ordinary exponent is $g\sigma-1$. For $g=3$ and $x=2$ the return at $t=2\log 2$ is $2$. On $2\log 2<t\le6\log 2$ it is $8$. At $g=3$ and $x=3/2$ one has $L=1$ and $\kappa=1+2/(9\sigma-1)$. For $g=2$ and $x=2$, the first step above $\log 2$ has return $4$ through $2\log 2$.

## Statements and proof

[ReturnReview/Solution.lean](ReturnReview/Solution.lean) states the results directly in terms of $g,a,b$. The inputs are $2\le g$, $0<b<a$ and coprimality of $a,b$. The library groups the ratio and its bound in `Growth`, and the reduced rational data in `Base`. The proof of Theorem 1.1 uses the full range of $g$ throughout. Figure 1 illustrates $g=3$ at $x=3/2$. The table uses the namespace `LacunaryReturn` unless otherwise indicated.

| Declaration | Result |
| --- | --- |
| [ReturnCertificate.geometric_powers](ReturnReview/Solution.lean) | Least return, existence of a band, both slopes, both exponents, all limit points and both phase branches for every valid band |
| [ReturnCertificate.rational_powers](ReturnReview/Solution.lean) | Specialization to $g=3$ |
| [exactExponents, gap_one and exponentRelation](LacunaryReturn/Main.lean) | Both pairs of limits, the unit gap and the identity between the exponents |
| [fixedPhase](LacunaryReturn/Phase.lean) | Geometric subsequence limits, including the switching phase |
| [firstBand, fixedPhase_left, phasePeriodic, phaseJump and integerJump](LacunaryReturn/Endpoint.lean) | First-band formula, endpoint convention, periodicity and right-hand limits |
| [latticeError and latticeCodiameter](LacunaryReturn/Lattice.lean) | The minimum over finitely supported integer sequences in $c_0$ and the covering radius $1/2$ |
| [simultaneous_real_strict and Base.upper_exact](LacunaryReturn/Upper.lean) | A finite grid packing argument gives an upper bound without rounding the precision |
| [clusterInterval and clusterSequence](LacunaryReturn/Cluster.lean) | Exact set of limit points and the existence of a sequence realizing each point |
| [integerReturnTime](LacunaryReturn/Divisor.lean) | Exact return $a^M$ for $M=g^j$ and $t>\log a$ with $cM\log a/g<t\le cM\log a$ |
| [integerLimits](LacunaryReturn/Limits.lean) and [integerExponents](LacunaryReturn/Exponents.lean) | Slopes $1/c,g/c$ and exponents $c,c/g$ |
| [Base.prefixNearest, Base.upperBound and Base.lowerBound](LacunaryReturn/Main.lean) | Lemmas 3.1, 4.1 and 4.2, including a choice of either positive nearest integer at a tie |
| [Base.coordinateSubspace](LacunaryReturn/Adelic.lean) | Discharges the subspace theorem input used by [Base.finiteEstimate](LacunaryReturn/Subspace.lean) |

Divisibility forces an initial sequence of exact coordinates. A finite pigeonhole argument handles the next few coordinates, and a size bound controls the infinite tail. For the reverse inequality the proof selects independent coordinates in order. At primes dividing $a$, exchanging one of them for the largest omitted coordinate recovers all losses caused by dependent forms. See [Selection](LacunaryReturn/Selection.lean) and [Product](LacunaryReturn/Product.lean). The proof of the limits uses two slightly different real precisions to include all endpoints.

## Reproduction

Use Git and elan with the committed toolchain and Lake manifest. This project uses Lean **4.35.0-rc3**, mathlib [5e0c4e5](https://github.com/leanprover-community/mathlib4/tree/5e0c4e5239cb0a2d86d68a884bf52cfd963fce22) and Ralf Stephan's [Subspace Theorems, e345643](https://github.com/rwst/Subspace-Theorems/tree/e345643c2531c6902c38d316c3490f5b55b182cc). The mathlib cache step is optional. The initial build also compiles the subspace theorem dependency.

```bash
lake resolve-deps
lake exe cache get
lake build
lake build ReturnReview.Solution
lake env lean checks/Boundary.lean
lake env lean checks/Verify.lean
```

The last command prints the definitions, theorem types and axioms. The main library and solution contain no proof placeholders. The optional comparison uses the separate [Challenge](ReturnReview/Challenge.lean), which imports only mathlib and intentionally leaves its proof blank with one `sorry`. The solution is independent of this file.

```bash
lake build ReturnReview.Challenge ReturnReview.Solution
lake comparator
```

The [Comparator configuration](comparator.json) targets `ReturnCertificate.geometric_powers` for every integer $g\ge2$. It includes the least return, both exponents, the full cluster interval and the two phase limits with equality on the lower branch. The comparison uses bubblewrap on Linux.

## Sources

The mathematical argument uses Schlickewei's theorem in the form of [Bilu, Theorem 2.3′](https://arxiv.org/pdf/0907.2098v1#page=5). The Lean proof applies [the affine theorem for S-integral points](https://github.com/rwst/Subspace-Theorems/blob/e345643c2531c6902c38d316c3490f5b55b182cc/DiophantineApproximation/SubspaceAffine.lean) over the rationals. That library also supplies the rational place, height and linear form lemmas. For the infinite-dimensional lattice setting see [Fishman, Simmons and Urbański, Example 1.11](https://arxiv.org/pdf/1302.2275v5#page=4).

OpenAI Codex developed the Lean proofs from a supplied research proposal. No claim of priority or independent human peer review is made.

## Publication and license

The [paper](https://doi.org/10.5281/zenodo.25584560) and its TeX source are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The original code in this repository is licensed under [Apache-2.0](LICENSE). Dependencies retain their own licenses.

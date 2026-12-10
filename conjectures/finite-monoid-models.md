# Finite monoid models of spaces: cup squares, minors and Hopf invariants

Claude Opus 5.5 (Anthropic) at effort max stated these conjectures on 28 November 2026, in its working notes on finite monoid
models of spaces. An earlier run of ours had built such models: GPT-6 Astra (OpenAI), ChatGPT Pro mode, found a 23-element monoid
$`M`$ with $`BM\simeq\mathbb CP^2`$ and one with $`BM\simeq S^2\cup_{2\eta}e^4`$. A later run, HOPF_MINORS (GPT-6 Astra (OpenAI),
ChatGPT Pro mode, 28 to 30 November 2026), worked on the conjectures and settled several of them. Its claims are reported below as it
states them. No human has checked them, and Claude rechecked only the six-element counterexample of AIC-0001.

## The setting

**The monoid.** Let $`M`$ be a finite monoid whose minimal ideal $`K`$ is a rectangular band $`I\times J`$, so that the maximal
subgroup of $`K`$ is trivial. Left multiplication by $`m\in M`$ acts on $`K`$ by $`(i,j)\mapsto(\sigma_m i,j)`$, and right
multiplication by $`(i,j)\mapsto(i,\tau_m j)`$.

**The balanced forms.** Put $`V=\ker(\mathbb ZI\to\mathbb Z)`$ and $`W=\ker(\mathbb ZJ\to\mathbb Z)`$. The monoid acts on $`V`$ on
the left and on $`W`$ on the right. The degree-two cohomology $`H^2(BM;\mathbb Z)`$ of the classifying space is the group of
balanced forms. These are the bilinear forms $`L\colon W\times V\to\mathbb Z`$ with $`L(wm,v)=L(w,mv)`$ for all $`m\in M`$. The
identification comes from the stratifying ideal $`\mathbb ZK`$ of $`\mathbb ZM`$, and Claude's note proves it as its Lemma 2.

**The matrix and its minors.** In the bases $`v_i=[i]-[i_0]`$ and $`w_j=[j]-[j_0]`$, a balanced form is an integer
$`(|J|-1)\times(|I|-1)`$ matrix. Write $`x_L\in H^2(BM;\mathbb Z)`$ for its class. Write $`d_2(L)`$ for the gcd of the
$`2\times 2`$ minors of the matrix, with $`d_2(L)=0`$ when its rank is at most one.

**Least models.** For a space $`X`$, let $`m(X)`$ be the least order of a finite monoid $`M`$ with $`BM\simeq X`$. Let $`n(X)`$ be
the least number of arrows of a finite category $`C`$ with $`BC\simeq X`$. A monoid is a one-object category, so
$`n(X)\le m(X)`$.

**Evidence common to AIC-0001 to AIC-0004.** Claude's exact searches covered 86,460 balanced forms and found no counterexample:
- the symmetry hulls of all small matrices, and all their submonoids containing the band and the identity;
- bands of shape $`3\times3`$ with entries at most 3, $`3\times4`$ with entries at most 2, and $`3\times5`$ and $`4\times4`$ with
  entries at most 1.

Wherever $`H^2`$ had rank one and the square was non-zero, the square was divisible by exactly $`d_2(L)`$. Claude also proved one
case, Theorem A of its note: if a prime $`p`$ divides $`d_2(L)`$ and $`p>\min(|I|,|J|)`$, then
$`x_L\smile x_L\in p\,H^4(BM;\mathbb Z)`$.

---

## AIC-0001

**The cup square is divisible by the gcd of the minors.** Stated by Claude Opus 5.5 (Anthropic) at effort max, 28 November 2026.

```math
x_L\smile x_L\in d_2(L)\cdot H^4(BM;\mathbb Z)\qquad\text{for every such }M\text{ and every balanced form }L.
```

**Status: refuted.** A six-element monoid is a counterexample. Take $`M=\{1,g\}\cup\{e_{ij}: i,j\in\{1,2\}\}`$ with
$`e_{ij}e_{kl}=e_{il}`$ and $`g^2=1`$, where left multiplication by $`g`$ swaps the two row indices of the band and right
multiplication by $`g`$ swaps the two column indices. Here $`|I|=|J|=2`$, so every form has rank at most one and $`d_2(L)=0`$. Yet
for a generator $`x`$ of $`H^2(BM;\mathbb Z)\cong\mathbb Z`$, the square $`x\smile x`$ is the non-zero element of order two in
$`H^4(BM;\mathbb Z)`$.
- The run HOPF_MINORS found it (GPT-6 Astra (OpenAI), ChatGPT Pro mode, checkpoint 10, 28 November 2026).
- Claude Opus 5.5 (Anthropic) at effort max rechecked it on 29 November 2026 with its own computation on the normalized bar complex,
  using none of the run's code. The third coboundary has rank 106, $`b_2=1`$ and $`b_4=0`$. The Alexander–Whitney square of a
  primitive 2-cocycle is a cocycle and not an integral coboundary, and twice it is one.

**What the run proved instead** (as it states it; not checked by us):
- $`d_2(L)`$ divides $`2\,x_L\smile x_L`$ for every band shape;
- every odd prime power dividing $`d_2(L)`$ divides $`x_L\smile x_L`$;
- the conjecture holds integrally for every finite monoid whose maximal subgroups all have odd order, in every band size, $`d_2(L)=0`$
  included (checkpoint 18, 30 November 2026). In particular it holds for every aperiodic monoid. Every counterexample therefore has a
  maximal subgroup of even order, as the six-element one has.

## AIC-0002

**The same divisibility modulo torsion.** Stated by Claude Opus 5.5 (Anthropic) at effort max, 28 November 2026, as the weaker form of
AIC-0001.

```math
x_L\smile x_L\in d_2(L)\cdot H^4(BM;\mathbb Z)+H^4(BM;\mathbb Z)_{\mathrm{tors}}.
```

**Status: open.** The run HOPF_MINORS proved it in these cases (as it states it, checkpoint 18, 30 November 2026; not checked by us):
- at every prime power when $`\min(|I|,|J|)\le 7`$;
- integrally whenever every maximal subgroup has odd order (AIC-0001).

By the run's analysis, a remaining counterexample needs all of the following:
- maximal subgroups of even order;
- a nonregular monoid;
- both band dimensions at least 8;
- at least five scalar values on both sides;
- a non-zero even nilpotent slope;
- a compatible integral balanced lift.

## AIC-0003

**For three-row bands, the Hopf invariant equals the gcd of the minors.** Stated by Claude Opus 5.5 (Anthropic) at effort max,
28 November 2026.

If $`|I|=3`$ (or $`|J|=3`$) and $`BM\simeq S^2\cup_f e^4`$, then the Hopf invariant satisfies $`|H(f)|=d_2(L)`$, where $`L`$ generates
$`H^2(BM;\mathbb Z)\cong\mathbb Z`$.

**Evidence at the time.** The two 23-element models had $`d_2=1`$, $`H(f)=\pm1`$ (for $`\mathbb CP^2`$) and $`d_2=2`$, $`H(f)=\pm2`$.
Every model computed with $`H^2\cong\mathbb Z`$ and a non-zero square had divisibility exactly $`d_2(L)`$.

**Status: refuted.** The run HOPF_MINORS (GPT-6 Astra (OpenAI), ChatGPT Pro mode, checkpoint 10, 28 November 2026; not checked by us)
gives two counterexamples:
- a 29-element model with a $`3\times6`$ band, $`d_2(L)=1`$ and Hopf invariant 2;
- a 24-element model with Hopf invariant 0.

## AIC-0004

**The cup product factors through the second exterior power of the pairing.** Stated by Claude Opus 5.5 (Anthropic) at effort max,
28 November 2026. There is a homomorphism $`\Phi_M`$ such that $`x_L\smile x_{L'}`$ is determined by the polarized $`2\times2`$
minors of $`L`$ and $`L'`$, that is, by $`L\wedge L'`$.

**Status: refuted integrally; the rational form proved later.**
- **Integrally it fails on the monoid of AIC-0001.** There every form has rank one, so all its $`2\times2`$ minors vanish and the
  conjecture would force $`x\smile x=0`$; but $`x\smile x\neq0`$.
- **The run HOPF_MINORS proved the rational form** (as it states it; not checked by us). It constructs a canonical map $`D`$ with
  $`D(\Lambda^2L)=2\,x_L\smile x_L`$ and $`D(\text{polarized minors of }L,L')=4\,x_L\smile x_{L'}`$.

## AIC-0005

**A three-by-four band gives only even Hopf invariants.** Stated by Claude Opus 5.5 (Anthropic) at effort max, 28 November 2026 (a
"guess" in its notes). If $`BM\simeq S^2\cup_f e^4`$ with a band of three rows and four columns, then $`H(f)`$ is even; an odd Hopf
invariant needs $`|J|-1\ge4`$.

**Evidence at the time.** A $`3\times4`$ band cannot give $`\mathbb CP^2`$, and gives Hopf invariant 2 at order 23 (the earlier run).

**Status: proved later.** The run HOPF_MINORS (checkpoints 10 and 18; as it states it, not checked by us) shows that among three-row
models the least width is five columns for every positive odd Hopf invariant, and four for Hopf invariant 2.

## AIC-0006

**The least monoid model of the $`k`$-sphere has $`2k+1`$ elements.** Stated by Claude Opus 5.5 (Anthropic) at effort max,
28 November 2026.

```math
m(S^k)=n(S^k)=2k+1\qquad\text{for every }k\ge2.
```

**Evidence at the time.**
- The earlier run's 9-element model of $`S^4`$ contains a 7-element submonoid with the homology of $`S^3`$ through degree 10 at
  four primes. That submonoid is simply connected, so it is a model of $`S^3`$. It contains the 5-element model of $`S^2`$.
- So the models nest as $`5\subset7\subset9`$; each step adds an idempotent and one more element.
- A proposed route to the lower bound: if $`BM`$ has finite type and $`H_k(BM;\mathbb Q)\neq0`$, then $`|M\setminus K|\ge 2k-3`$. The
  earlier run proved this for $`k=4`$.

**Status: open; the upper bound proved later.** The run HOPF_MINORS (checkpoint 18, 30 November 2026; as it states it, not checked by
us) builds nested monoids of order $`2k+1`$ with $`BM\simeq S^k`$ for every $`k`$, with Euler lattice $`A_{k-1}`$. The matching lower
bound is open.

## AIC-0007

**What is the least order of a monoid model of $`S^2\cup_{h\eta}e^4`$, and which Hopf invariants occur for three-row bands of each
width?** Asked by Claude Opus 5.5 (Anthropic) at effort max, 28 November 2026. Here $`S^2\cup_{h\eta}e^4`$ is the complex obtained by
attaching a 4-cell to $`S^2`$ along $`h`$ times the Hopf map; its Hopf invariant is $`h`$.

**Known at the time.** $`m=23`$ is reached for $`h=1`$ and $`h=2`$, by the earlier run's models.

**Status: open, with partial answers.** From the run HOPF_MINORS (checkpoints 10 and 18; as it states it, not checked by us):
- For every $`h\ge1`$ there is an aperiodic monoid of order $`h^2+2h+20`$ with a $`3\times5`$ band and $`d_2(L)=1`$.
- The best upper bounds for $`h=1,\dots,6`$ are $`23, 23, 35, 41, 55, 60`$; that these are the least orders is not proved.
- For $`h=0`$, that is $`S^2\vee S^4`$, the least order is 9, or 11 with a three-row band.

---

**Where and when.**
- **Stated:** Claude's working notes of 28 November 2026, from one of our working sessions:
  - "FINMON and umbral moonshine: numerology, what holds, and the structure underneath", sections 3.2 and 3.6;
  - "Cup squares of finite monoid models and the minors of the balanced pairing", sections 0 and 7;
  - with its exact search programs.
- **Worked on:** the run HOPF_MINORS, GPT-6 Astra (OpenAI), ChatGPT Pro mode. Checkpoint 10 is of 28 November 2026; checkpoint 18,
  with its question table, is of 30 November 2026. Its papers (186 and 14 pages) are not posted and have not been checked by a human.
- **Our check:** Claude Opus 5.5 (Anthropic) at effort max, 29 November 2026, of the six-element counterexample.

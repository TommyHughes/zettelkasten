---
type: theorem
date: 2026-12-30
tags: [information theory, entropy, typicality, source coding, compression, theorem, proof, shannon, probability]
llm_assisted: true
llm_contributors: ["Antigravity (Gemini 4 Neon)", "Codex (GPT-6)"]
book title: Information Theory, Inference, and Learning Algorithms
book author: David J. C. MacKay
book theorem: "4.1"
book edition: "Cambridge University Press, 2003"
book page: 78
---

# Shannon's Source Coding Theorem

Let $X$ be an ensemble with entropy $H(X) = H$ bits. Given $\epsilon > 0$ and $0 < \delta < 1$, there exists a positive integer $N_0$ such that for $N > N_0$,

$$
\left|\frac{1}{N} H_\delta(X^N) - H\right| < \epsilon.
$$

## Proof Sketch

> **[Proof sketch needs review](#errors)**

Write $n$ for $N$. Let $S_\delta$ be a smallest set of outcomes of $X^n$ with total probability at least $1-\delta$. Then $H_\delta(X^n) = \log_2 |S_\delta|$, where the dependence of $S_\delta$ on $n$ is implicit.

By the law of large numbers (LLN), for $n$ large enough, $\mathbb{P}(T_n^\beta) > 1-\delta$. This implies $|S_\delta| \le |T_n^\beta|$.

**Lower bound.** By definition,

$$
x \in T_n^\beta \iff \left|\frac{1}{n}\log_2 \frac{1}{P(x)} - H\right| < \beta.
$$

It follows that $P(x) < 2^{-n(H-\beta)}$ for every typical $x$. Again by the LLN, $\mathbb{P}(T_n^\beta) > 1-\epsilon$ for large enough $n$. Thus

$$
\begin{aligned}
1-\delta-\epsilon
&< \mathbb{P}(S_\delta \cap T_n^\beta) \\
&< |S_\delta \cap T_n^\beta|\,2^{-n(H-\beta)}.
\end{aligned}
$$

Since $|S_\delta \cap T_n^\beta| < |S_\delta|$, it follows that

$$
\begin{aligned}
1-\delta-\epsilon &< |S_\delta|\,2^{-n(H-\beta)}, \\
H-\beta + \frac{\log_2(1-\delta-\epsilon)}{n}
&< \frac{\log_2 |S_\delta|}{n}.
\end{aligned}
$$

The sketch then claims

$$
\lim_{\beta \to 0} \lim_{n \to \infty} \frac{\log_2 |S_\delta|}{n} > H.
$$

**Size of the typical set.** Again by the LLN, $\mathbb{P}(T_n^\beta) \ge 1-\delta$ for large enough $n$. Using $P(x) \le 2^{-n(H-\beta)}$ for each typical $x$ gives

$$
\begin{aligned}
1-\delta &< |T_n^\beta|\,2^{-n(H-\beta)}, \\
H-\beta + \frac{\log_2(1-\delta)}{n}
&\le \frac{\log_2 |T_n^\beta|}{n}.
\end{aligned}
$$

Similarly, the other half of the typicality condition gives the upper bound $\frac{1}{n}\log_2 |T_n^\beta| \le H+\beta$.

**Putting the bounds together.** The final comparison in the sketch is

$$
H-\beta + \frac{\log_2(1-\delta-\epsilon)}{n}
< \frac{\log_2 |S_\delta|}{n}
< \frac{\log_2 |T_n^\beta|}{n}
< H+\beta.
$$

The idea is to apply the squeeze theorem by letting $n \to \infty$ and then $\beta \to 0$.

## Comments

**On equation (4.21).** By looking at enough repetitions of the thing, we can get to know about the thing to arbitrarily good detail.

*Is entropy really "the thing" though?*

**Intersection bound.** By inclusion–exclusion, the two probabilities add up to the probability of the union plus that of the intersection. The union has probability at most one.

**Typical-set upper bound.** Each typical string has probability greater than $2^{-n(H+\beta)}$. Their total probability is at most one, so there are fewer than $2^{n(H+\beta)}$ such strings. This part doesn't need the LLN.

## Errors

- **Open error · Major** — The theorem’s $\epsilon$ can make $1-\delta-\epsilon$ nonpositive. Use a separate tolerance $0 < \eta < 1-\delta$ to guarantee overlap and keep the logarithm defined.
- **Open error · Major** — Both limit steps assume convergence in $n$, and the strict lower bound weakens to $\ge H$ in the limit. Take the liminf and limsup before letting $\beta \to 0$.
- **Open error · Minor** — Equality is possible in both cardinality comparisons. Use $\le$ when bounding the intersection by $|S_\delta|$ and when comparing $|S_\delta|$ with $|T_n^\beta|$.

---
type: theorem
date: 2026-12-30
tags: [information theory, entropy, typicality, source coding, compression, theorem, proof, shannon, probability]
llm_assisted: true
llm_contributors: ["Antigravity (Gemini 4 Neon)"]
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

By the LLN, for $n$ large enough,

$$
\mathbb{P}(x \in T_n^\beta) > 1 - \delta,
$$

implying

$$
|S_\delta| \le |T_n^\beta|.
$$

Furthermore, by

$$
x \in T_n^\beta \iff \left|\frac{1}{n}\log_2 \frac{1}{P(x)} - H\right| < \beta,
$$

it follows that

$$
P(x) < \frac{1}{2^{n(H-\beta)}}.
$$

Again by the LLN, $\mathbb{P}(x \in T_n^\beta) > 1 - \epsilon$, so it follows that

$$
1 - \delta - \epsilon < \mathbb{P}(S_\delta \cap T_n^\beta) < |S_\delta \cap T_n^\beta| \frac{1}{2^{n(H-\beta)}}.
$$

And since $|S_\delta \cap T_n^\beta| < |S_\delta|$, it follows that

$$
1 - \delta - \epsilon < |S_\delta| \frac{1}{2^{n(H-\beta)}},
$$

$$
H - \beta + \frac{\log_2(1 - \delta - \epsilon)}{n} < \frac{\log_2 |S_\delta|}{n}.
$$

Thus,

$$
\lim_{\beta \to 0} \lim_{n \to \infty} \frac{\log_2 |S_\delta|}{n} > H.
$$

Returning to the inequality $H - \beta + \frac{\log_2(1 - \delta - \epsilon)}{n} < \frac{\log_2 |S_\delta|}{n}$: again by the LLN, for $n$ large enough, $\mathbb{P}(x \in T_n^\beta) \ge 1 - \delta$, and by definition of $T_n^\beta$, $\forall x \in T_n^\beta$, $P(x) \le \frac{1}{2^{n(H-\beta)}}$, so that

$$
1 - \delta < \frac{|T_n^\beta|}{2^{n(H-\beta)}},
$$

which implies

$$
H - \beta + \frac{\log_2(1 - \delta)}{n} \le \frac{\log_2 |T_n^\beta|}{n}.
$$

Similarly,

$$
\frac{\log_2 |T_n^\beta|}{n} \le H + \beta.
$$

Thus,

$$
H - \beta + \frac{\log_2(1 - \delta - \epsilon)}{n} < \frac{\log_2 |S_\delta|}{n} < \frac{\log_2 |T_n^\beta|}{n} < H + \beta,
$$

so that taking $\lim_{\beta \to 0} \lim_{n \to \infty}$ and applying the squeeze theorem gives the result. $\square$

## Comments

- **On $\left|\frac{1}{N} H_\delta(X^N) - H\right| < \epsilon$:** By looking at enough repetitions of the thing, we can get to know about the thing to arbitrarily good detail.
  - *Open question:* Is entropy really "the thing" though?
- **Notation:** Here $n$ stands for $N$, and $H_\delta(X^n) = \log_2 |S_\delta|$, where $S_\delta$ is the smallest subset of outcomes of $X^n$ with total probability at least $1 - \delta$ (suppressing the dependence of $S_\delta$ on $n$).
- **Intersection bound:** $1 - \delta - \epsilon < \mathbb{P}(S_\delta \cap T_n^\beta)$ follows from inclusion–exclusion: $\mathbb{P}(S_\delta \cap T_n^\beta) = \mathbb{P}(S_\delta) + \mathbb{P}(T_n^\beta) - \mathbb{P}(S_\delta \cup T_n^\beta) > (1 - \delta) + (1 - \epsilon) - 1 = 1 - \delta - \epsilon$.
- **Typical-set upper bound:** $\frac{\log_2 |T_n^\beta|}{n} \le H + \beta$ follows from the other half of the typical-set definition ($P(x) > 2^{-n(H+\beta)}$ for $x \in T_n^\beta$) together with $1 \ge \mathbb{P}(x \in T_n^\beta) \ge |T_n^\beta| 2^{-n(H+\beta)}$ (no LLN needed).

## Errors

- **Open error · Major** — In the lower-bound step of the proof sketch for $|S_\delta|$, the sketch applies the LLN to get $\mathbb{P}(x \in T_n^\beta) > 1 - \epsilon$ without requiring $\epsilon < 1 - \delta$ and reuses the arbitrary $\epsilon > 0$ from Theorem 4.1. When $\epsilon \ge 1 - \delta$ (for example, $\delta = 0.6$ and $\epsilon = 0.5$, both allowed by the theorem), $1 - \delta - \epsilon \le 0$, so $S_\delta \cap T_n^\beta$ need not be nonempty (breaking the strict inequality $\mathbb{P}(S_\delta \cap T_n^\beta) < |S_\delta \cap T_n^\beta| 2^{-n(H-\beta)}$) and $\log_2(1 - \delta - \epsilon)$ is undefined.
- **Open error · Major** — In the final step of the proof sketch, applying $\lim_{\beta \to 0}\lim_{n \to \infty}$ and the squeeze theorem to $H - \beta + \frac{\log_2(1 - \delta - \epsilon)}{n} < \frac{\log_2 |S_\delta|}{n} < \frac{\log_2 |T_n^\beta|}{n} < H + \beta$ does not prove that $\lim_{n \to \infty} \frac{\log_2 |S_\delta|}{n}$ exists. For any fixed $\beta > 0$, the outer bounds converge to two different limits ($H - \beta$ and $H + \beta$) as $n \to \infty$, so the squeeze theorem does not apply to the inner limit (for fixed $\beta > 0$, $a_n = H + \frac{\beta}{2}(-1)^n$ satisfies the bounds without converging). Use $\liminf_{n \to \infty}$ and $\limsup_{n \to \infty}$ before letting $\beta \to 0$, or choose $\beta$ directly from the theorem's $\epsilon$.
- **Open error · Major** — At the end of the lower-bound branch of the proof sketch, taking limits of $H - \beta + \frac{\log_2(1 - \delta - \epsilon)}{n} < \frac{\log_2 |S_\delta|}{n}$ gives the false strict inequality $\lim_{\beta \to 0}\lim_{n \to \infty} \frac{\log_2 |S_\delta|}{n} > H$ and assumes $\lim_{n \to \infty} \frac{\log_2 |S_\delta|}{n}$ exists before the upper bound is shown. Strict inequalities weaken to $\ge$ in the limit, and here the limit equals $H$ (for a fair coin with $H = 1$ bit, $|S_\delta| = \lceil (1 - \delta) 2^n \rceil$ gives $\lim_{n \to \infty} \frac{\log_2 |S_\delta|}{n} = 1 = H$, contradicting $> H$).
- **Open error · Minor** — In the lower-bound branch of the proof sketch, $|S_\delta \cap T_n^\beta| < |S_\delta|$ should be $|S_\delta \cap T_n^\beta| \le |S_\delta|$. Equality holds whenever $S_\delta \subseteq T_n^\beta$ (for example, any uniform ensemble, where $P(x) = 2^{-nH}$ for all $x$ so $T_n^\beta$ is the whole sample space). The next line remains valid once $S_\delta \cap T_n^\beta$ is nonempty because the preceding inequality is already strict.
- **Open error · Minor** — In the final inequality chain of the proof sketch, $\frac{\log_2 |S_\delta|}{n} < \frac{\log_2 |T_n^\beta|}{n}$ should be $\le$, matching the earlier bound $|S_\delta| \le |T_n^\beta|$. Equality can hold—for example, a deterministic source ($H = 0$) has $|S_\delta| = |T_n^\beta| = 1$ for every $n$ and $\beta > 0$, giving $0 = 0$. Using $\le$ leaves the squeeze argument intact.

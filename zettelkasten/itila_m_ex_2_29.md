---
type: exercise
date: 2026-12-30
tags: [math, geometry, volume, high-dimensional, concentration]
llm_assisted: true
llm_contributors: ["Codex (GPT-6)"]
book title: Information Theory, Inference, and Learning Algorithms
book author: David J. C. MacKay
book exercise: "2.29"
book version: "Draft 2.3.5, February 19, 2002"
book page: 43
---

# Exercise 2.29 — Volume near the surface of a high-dimensional ball

## Exercise

What fraction $f$ of the volume of an $N$-ball of radius $r$ lies in the shell between radii $r-\epsilon$ and $r$, where $0<\epsilon<r$?

## Solution

Assume we know that the volume of an $N$-ball of radius $R$ is proportional to $R^N$. Write

$$
V_N(R)=C_N\pi R^N.
$$

The shell is what's left after we remove the ball of radius $r-\epsilon$ from the ball of radius $r$. The constant $C_N\pi$ is the same for both balls, so it cancels.

$$
\begin{aligned}
f
&= \frac{V_N(r)-V_N(r-\epsilon)}{V_N(r)} \\
&= \frac{C_N\pi r^N-C_N\pi(r-\epsilon)^N}{C_N\pi r^N} \\
&= \frac{r^N-(r-\epsilon)^N}{r^N} \\
&= 1-\left(1-\frac{\epsilon}{r}\right)^N.
\end{aligned}
$$

## Comments

Notice how little volume is left in the inner ball. Even if we take a very thin shell, as long as we hold $\epsilon/r$ fixed and positive,

$$
\left(1-\frac{\epsilon}{r}\right)^N \longrightarrow 0
\quad\text{as } N\longrightarrow\infty.
$$

So for $N$ sufficiently large, that thin shell near the surface accounts for almost all the volume of the ball.

The numerical part of the exercise was intentionally omitted.

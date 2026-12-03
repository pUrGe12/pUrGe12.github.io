+++
title = "hard-machines identification and macro rules for small Turing Machines"
date = 2026-11-30
draft = false

[taxonomies]
categories = ["Puzzles", "Math"]
tags = ["blog"]

[extra]
lang = "en"
math = true
+++

If you haven't seen the previous ones, do so. This is a countinuation.

1. Exploratory analysis of Busy Beaver's machines using Basin. [Link](purge12.github.io/blog/busy-beaver-exploration/)
2. Growth class analysis of small Turing Machines. [Link](purge12.github.io/blog/busy-beaver-exploration-2/)
3. Small Turing Machines almost count in base Pisot. [Link](purge12.github.io/blog/busy-beaver-exploration-3/)

---

## Roughness

Remember during **growth class** analysis we talked about the roughness that Basin gives out? It was a relative MSE that we get across different holdout sets. A low error means that the formula describes this machine's span very well. High means "no formula in basin's vocabulary fits well"

At that time we only talked about `BB(5)` and lower machines. What happens when we run this on `BB(6)` holdouts? Holdouts, btw, are those machines that the bbchallenge's automated prover couldn't prove. The automated prover looks for obvious false cases, like halt state not attached to anything kinda stuff (or a **constant span**, or **repetitive behaviour**).

There are 608 such holdouts for `BB(6)`, and by definition, proving them halting or not-halting is NOT easy.

Another important nomenclaure is that of `cryptids`. These are those holdouts machines that are equivalent to an **open Collatz like problem**. Remember, we talked about this! One of the more famous ones is called the `Antihydra`! Check this beast out [here](https://bbchallenge.org/antihydra).

So, anyway, I made the same fits of these 608 holdouts:

| class | random 6-state machines (5,000) | the 608 holdouts |
|---|---|---|
| linear | 86.9% | 0.3% |
| bounded / nearly flat | 11.9% | 3.1% |
| √t | 1.0% | 32.4% |
| log t | 0.2% | 16.9% |
| t^(1/3) | – | 8.6% |
| t^(2/3) | – | 1.5% |
| **other ("no simple law")** | – | **37.2%** |


And there is a real difference in the kind of machines they are. Because look, most of them DO NOT FIT a simple law like MOST OF THE RANDOM 6-state non-halting machines fit! The random 6-state machines look just like `BB(3)` - `BB(5)`. They follow the same distribution, but the holdouts are obviously much tougher.

You'd be like DUH! We already said that automated provers couldn't prove them, if they were simple like linear or translated etc. then they won't be holdouts! And you'd be very right ofcourse. That's the explanation.

If you're curious, a **no simple law** looks like this:

- `1RB1LD_0LC0RA_1RA1LC_1RE0LC_---1RF_0RD0RB`: law is $(1.084\sqrt{t} + 10.27)/(1 - 0.000262\sqrt{t} + 8.5 \times 10^{-8} t)$, roughness $3.6 \times 10^{-4}$.
- `1RB0RE_1RC0RE_1LD1RB_1LA0LA_1RF0LC_---0RC`: law $(6.07 \times 10^{-7} t^2 + 0.0321 t + 3.2 \times 10^{-8})/(1.86 \times 10^{-10} t^2 + 0.000195 t + 1)$, roughness $6.9 \times 10^{-3}$.
- **cryptid 17**: $(0.000919 t^2 + 123.3 t - 354{,}793)/(5.94 \times 10^{-7} t^2 + t)$, roughness $2.7 \times 10^{-2}$.
- **the BB(6) champion**: $1.660\sqrt{t}/(1 + 1.27 \times 10^{-4}\sqrt{t})$. This is $\sqrt{t $ that bends over within the window. At $2^{22}$ the correction term is $1.27 \times 10^{-4} \cdot 2048 \approx 0.26$, so the local exponent is about $0.5/1.26 \approx 0.40$ and the class is "other". Its full run of about $10 \uparrow\uparrow 10 \uparrow\uparrow 10 \uparrow\uparrow 8$ steps is far beyond anything that can be simulated, so this law describes only an early phase.


And the twist is that a `simple law` is like this: $1.4146\cdot \sqrt{t} − 2.87$, with a roughness of $7.8×10^{-6}$!

Every **holdout** is rougher than the `99th` percentile of random 6-state machines in its class (AUC 1.000) and of the `BB(5)`` census (AUC 0.999). **AUC** is the probability that a randomly chosen holdout is rougher than a randomly chosen ordinary machine. 1.000 means it always is.

Well yes, partly this is by construction, since the smooth kinds were removed by the automated checkers. But still its a pretty cool thing. So, even WITHOUT explicit theorem checking, just by fitting a curve and measuring errors, we can detect the hard machines!

### Roughness doesn't detect halting

This shouldn't come as a surprise. Duh it doesn't. But, just to give you a concrete example, `antihydra` is **probably** non-halting. It hasn't been proved yet, but it hasn't halted till date. If we compute the law for `antihydra` its precisely: $1.377\cdot \sqrt{t} + 5.72$ which is a normal $\sqrt{t}$ plot, and the error is quite low.

The 20 top halters of `BB(5)` are **rough** too: the 19 in the $\sqrt{t}$ class have $c = 1.37\to 1.92$. They are mostly one family near $c \approx 1.9$ that halts around $11.8$ million steps. All are rougher than $98.7%$ of non-halting `BB(5)` $\sqrt{t}$ machines.

So, even though roughness is NOT a signal for halting, it seems that all halting machines tend to be rough.

{{ figure(src="assets/figure_2_roughness.png", alt="Roughness of different BB(n) machines", caption="Roughness within the $\sqrt{t}$ class") }}

This image for example show the roughness within the $\sqrt{t}$ for the `BB(5)` non-halting machines, random 6-state machines and `BB(6)` **holdouts** (cumulative distributions), with the cryptids as ticks. The holdouts **are separated** from ordinary machines; the cryptids are not separated from other holdouts.

---

## The BB(5) champion and macro steps

At this point, I wanted to closely analyse the `BB(5)` champion. The champion is `1RB1LC_1RC1RB_1RD0LE_1LA1LD_1RZ0LA`. People. after a lot of study found out that if you define a quantity like $C(n)$ which means "a single block of n ones, with the head at its left end in state A" (blank tape is $C(0)$) then the machine moves from one such configuration to the next by the following **macro steps** (big chunks of many ordinary steps):

- $C(3k) \to C(5k + 6)$, taking $5k^2 + 19k + 15$ steps;
- $C(3k + 1) \to C(5k + 9)$, taking $5k^2 + 25k + 27$ steps;
- $C(3k + 2)$ → halt.

That is what makes it **Collatz-like**. The rules for application split based on the remainder when divded by 3.

The trajectory is n = 0, 6, 16, 34, 64, 114, 196, 334, 564, 946, 1584, 2646, 4416, 7366, 12284. Then $12284 = 3\cdot 4094 + 2$, which is the halt case. It halts at step $47,176,870$.

But now let's generalize the champion. Suppose a machine has **macro steps** that multiply its size: $n \to \lambda \cdot n$, $\text{span} \prop n$ and overall $\text{span} \prop t^{p}$.

- Each macro step multiplies the span by $\lambda$.
- Since $\text{span} \prop t^p$, multiplying the span by $\lambda$ means multiplying $t$ by $\almbda^{\frac{1}{p}}$.
- Every macro step looks like the last one scaled up (the tape is a bigger copy of the same picture). So the **shape** of $\frac{\text{span}}{t^p}$ repeats every time $t$ grows by the factor $\lambda^{\frac{1}{p}}$. That is a **log-periodic wobble**, with period $\lambda^{\frac{1}{p}}$ in time.
- The champion has $\lambda = 5/3$ and $p = 1/2$, so the period is $(5/3)² = 25/9$ which is what we found before too.

We can apply the same analysis to `antihydra` before running the simulation! In this case the $\lambda = 3/2$ as each macro step costs about $(3/4)\cdot b^2$ steps. As with the champion, the costs form a geometric series, so $t \prop b^2$, and since $span \prop b$, $p = 1/2$.

So, the period in time is $\lambda^(1/p) = (3/2)^2 = 2.25$.

Then we simulated `Antihydra's` span densely and the period measured was `2.251`. That's in stark agreement!

The reason I came here is because these machines have a **periodic wobble in log t space**. Look at this image:

{{ figure(src="assets/figure_6_wobble.png", alt="Wobble nature", caption="Top: residual of ln span after a straight-line fit in ln t, for three cryptids and an ordinary `BB(5)` bouncer. Bottom: the multiplier $\lambda$ (span ratio between successive wobble minima) for every detection; dashed lines mark simple fractions") }}



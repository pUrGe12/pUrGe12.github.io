+++
title = "Roughness and cryptids/hard-machines identification"
date = 2026-11-29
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

 

+++
title = "Small Turing Machines almost count in base Pisot"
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

---

## Counters and bases

I hinted at counters before. Let's talk about it now. From the very beginning when we talked about the `t-fit` and `u-fit` we haven't really seen `u-fit` machines. Until now!

An example for a counter is `1RB---_0RC---_0RD---_0RE0LD_1LD1RE`. This guy's span touched only 26 cells after $2^24$ steps (a keen eye would catch that I wrote $2^24$ and not $2^22$ even though I said I ran only $2^22$ steps at the very beginning. Well done, but I did an extended run. I'll talk about it).

So, Basin gives these kinda guys a `u-law` of course. For example:

- $0.9946 \log(t) + 3.72$: about 1 new cell every time $t$ doubles
- $2.0069 \log(t) − 6.39$: about 2 new cells per doubling
- $3.0176 \log(t) − 6.96$: about 3 new cells per doubling.

A **counter** is a machine that keeps a number $N$ written on the tape and keeps adding 1 to it. Each "add 1" is one trip of the head over the low end of the number, plus a carry when needed.

Let me build it out okay. We're going to be working with the **expanded binary notation** here because that's how I learnt it from the Emperor's New Mind by Roger Penrose. Here standard binary digits are expanded so 0 stays 0, 1 becomes 10, and 110 acts as a comma/delimiter.

We can tweak this a little, say that 10 replaces 0, 11 replaces 1 and 00 is the end of the number, if we're dealing with just 1 number. So, a `counter` that goes on incrementing a number will follow this table:

| N | binary (normal order) | digits, low first | tape | span |
| :--- | :--- | :--- | :--- | :--- |
| 0 | 0 | 0 | [10] | 2 |
| 1 | 1 | 1 | [11] | 2 |
| 2 | 10 | 0 1 | [10][11] | 4 |
| 3 | 11 | 1 1 | [11][11] | 4 |
| 4 | 100 | 0 0 1 | [10][10][11] | 6 |
| 5 | 101 | 1 0 1 | [11][10][11] | 6 |
| 6 | 110 | 0 1 1 | [10][11][11] | 6 |
| 7 | 111 | 1 1 1 | [11][11][11] | 6 |
| 8 | 1000 | 0 0 0 1 | [10][10][10][11] | 8 |

Notice that a new digit is added and span grows by two exactly at N = 2, 4, 8. Each is 2× the last, so the base is $\beta = 2$. This was ofcourse by construction because my example was in base 2. 

What gets written on the tape, determines the base.

Confused? Let me give you a table that will make things clearer:

| N | binary (base 2) | ternary (base 3) | Fibonacci (base $\phi$) | base 3/2 (digits, low first) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 1 | 1 | 2 |
| 2 | 10 | 2 | 10 | 1 2 |
| 3 | 11 | 10 | 100 | 0 1 2 |
| 4 | 100 | 11 | 101 | 2 1 2 |
| 5 | 101 | 12 | 1000 | 1 0 1 2 |
| 6 | 110 | 20 | 1001 | 0 2 1 2 |

In each case, we're counting in a different base. The same number $N$ gets different values on the tape for each base. All of these variety of bases can be found within `counters` that just increment a number by 1!

Isn't that awesome! Unfortunately, **Basin's** equation gives me the slope only. The slope $\alpha = \frac{k}{\log_2(\beta)}$ mixes two unknowns: the base $\beta$ and the cells per digit $k$. So, we're not able to get the required precision!

So, we measure the timing instead. That is, the exact time when the span increases, and took the ratios between them to get the base. To write $N$ in base $\beta$ you need about $\log_{\beta}(N)$ digits. So a new digit, and with it new tape cells, appears each time $N$ grows by a factor $\beta$.
In **Fibonacci** for example, a new digit appears when $N$ reaches 1, 2, 3, 5, 8, 13, ...: each threshold is about $\phi$ times the last. If each digit uses $k$ cells of tape (some machines use 2 or 3 cells to encode one digit), then the span grows by one cell each time $N$ grows by a factor $\beta^(\frac{1}{k})$.

So, yeah we ended up measuring the timing when the span grew and that led us directly to the base, as I showed in the example above. We use this to define the `time factor`:

The **time factor** per new cell is the `average ratio` between successive new-cell times:

$$
F = (\frac{t_b}{t_a})^(\frac{1}{q})
$$

where $t_b$ is the last new-cell time, $t_a$ is the one $q$ new cells earlier.

### Pisot Numbers

Now this was a pretty interesting observation. We find that the time factors $F$ are not random decimals! They match, to 5 or 6 digits, roots of simple **integer polynomials**! An **algebraic number** is just a **root of a polynomial** with integer coefficients.

| time factor $F$ | meaning: base $\beta$, cells per digit $k$ | records | distinct growth sequences |
|---|---|---|---|
| $\sqrt{2}$ | binary, 2 cells per digit | 140,307 | 31,636 |
| $2$ | binary, 1 cell per digit | 81,492 | 11,011 |
| $2^{1/3}$ | binary, 3 cells per digit | 31,439 | 12,770 |
| $\phi = 1.618034$ | Fibonacci, $x^2 = x + 1$, 1 cell per digit | 15,054 | 4,235 |
| $2^{1/4}$ | binary, 4 cells per digit | 6,880 | 3,883 |
| $\sqrt{3}$ | ternary, 2 cells per digit | 5,631 | 2,024 |
| $2^{4/9} = 1.360790$ | candidate, unchecked (maybe base 16, 9 cells per digit) | 4,718 | 2,927 |
| $2^{2/3}$ | binary, 3 cells per 2 digits (same as base 4, 3 cells per digit) | 3,102 | 1,332 |
| $3^{1/3}$ | ternary, 3 cells per digit | 1,623 | 851 |
| $\sqrt{\\varphi}$ | Fibonacci, 2 cells per digit | 614 | 388 |
| $1.465571$ | Narayana's cows constant, $x^3 = x^2 + 1$ | 476 | 309 |
| $1.324718$ | plastic number, $x^3 = x + 1$ (the smallest Pisot number) | 338 | 209 |
| $\sqrt{1+\\sqrt{2}}$ | Pell / silver ratio $1 + \\sqrt{2}$ ($x^2 = 2x + 1$), 2 cells per digit | 302 | 192 |
| $\sqrt{2+\\sqrt{2}} = 1.847759$ | base $2 + \\sqrt{2}$ ($x^2 = 4x - 2$), 2 cells per digit | 189 | 148 |
| $1.754878$ | plastic number squared | 184 | 134 |
| $2^{1/6}$, $3^{1/4}$, $2^{1/5}$ | more cells per digit | 138, 124, 12 | – |
| $1.839287$ | tribonacci constant, $x^3 = x^2 + x + 1$ | 101 | 53 |
| $\sqrt{3/2}$ | **rational base $3/2$**, 2 cells per digit | 97 | 67 |
| $\phi^{1/3}$ | Fibonacci, 3 cells per digit | 27 | 23 |
| $\approx 1.5$ | irregular, no fixed base (Part 5.6) | 8 | 1 behaviour |
| unidentified | | 4,369 | – |

This table is insanely important. Because all the numbers that you see there (ALMOST all) form a specific family called `Pisot numbers`.

A **Pisot number** is a real number $\beta > 1$ such that:

1. $\beta$ is an **algebraic integer**: a root of a polynomial with integer coefficients whose leading coefficient is 1 (like $x^2 − x − 1$, not like $2x − 3$);
2. All the other roots (its "conjugates") have absolute value strictly less than 1.

So, look at all the `bases` (NOT the $F$ values that the table's column 1 lists. Bases are there in words with column 2):

- [x] $\varphi$: $x^2 - x - 1$ has roots $1.618$ and $-0.618$. $|-0.618| < 1$ ✓. Pisot.
- [x] $2$, $3$ (and $16$): integers. Their polynomial $x - 2$ has no other roots, so they are Pisot automatically.
- [x] $1 + \sqrt{2}$: $x^2 - 2x - 1$ has roots $2.414$ and $-0.414$ ✓.
- [x] $2 + \sqrt{2}$: $x^2 - 4x + 2$ has roots $3.414$ and $0.586$ ✓.
- [x] plastic ($x^3 - x - 1$): the other two roots are complex, with modulus $0.87$ ✓.
- [x] tribonacci ($x^3 - x^2 - x - 1$): the others have modulus $0.74$ ✓.
- [x] Narayana ($x^3 - x^2 - 1$): the others have modulus $0.83$ ✓.
- [x] $\text{plastic}^2$ ✓ (any power of a Pisot number is Pisot).
- [x] $3/2$: root of $2x - 3$. The leading coefficient is $2$, not $1$, so it is not an algebraic integer and `not Pisot`.

So, a hypothesis like "small machines ALMOST count is Pisot base" is pretty useless because not only is it obviously false (3/2 is not Pisot), it doesn't do much for us.

We kinda also EXPECT **Pisot numbers** to show up because `Christiane Frougny` in 1992 proved that when $\beta$ is a **Pisot number**, "normalisation" in base $\beta$ (turning any digit string into the base $\beta$ representation, which includes doing the carries) can be done by a **finite automaton**: a device with a fixed, finite memory that reads the digits once. And Turing Machines ARE finite automation! So, maybe it makes sense.

Sadly, we have base $3/2$ machines, for example this one: `1RB1RA_1LC0RD_---1LD_0LE1LE_0RA0LD` you can simulate it and run the above steps to see that it indeed does count in base $3/2$.

This figure shows the tape of three counters at 120 consecutive increments, low digit at the left:

1. Binary shows the familiar "ruler" pattern that is, the lowest cell flips every increment, the next every second increment, the next every fourth, and so on.

2. Base $3/2$ shows carries of irregular length, because how far a carry runs depends on the digits in a way that never repeats regularly.

{{ figure(src="assets/figure_4_base_spacetimes.png", alt="Different Bases compared", caption="The counter’s tape at 120 consecutive increment") }}

To be fair, maybe there is a higher abstraction over which we can include 3/2 bases too, (not rational numbers! Cause that's boring and stupid). But yeah, this is about as far as I went in this scene.

The peculiar thing is, when I ran this for longer times ($2^32$ steps, my laptop really cried hard, 22 cores 100% utilized for 20 hours straight), Rational bases other than 3/2 were just not there! No records lie within $10^{-3}$ of $4/3$, $5/3$, $5/2$ or $\sqrt{4/3}$. 7 records sit near $\sqrt{5/2}$ tho but I didn't check them cleanly. Maybe this means something too?

---

Right so about time for this one. I'm trying to keep posts limited to what the title suggests. [Next up](purge12.github.io/blog/busy-beaver-exploration-4/), we'll talk about **roughness** and make some predictions.

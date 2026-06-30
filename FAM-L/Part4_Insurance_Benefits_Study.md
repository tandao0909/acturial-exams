# FAM-L · Part 4 — Insurance Benefits (Study Pack)

**Goal:** learn enough of Chapter 4 (Insurance Benefits) in 2 days to answer exam questions 4.1–4.22.
This pack = a formula cheat-sheet → worked examples → 20 practice questions (easy → exam-level) → full solutions.

> Part 4 is about ONE idea: the **Expected Present Value (EPV)**, also called **Actuarial Present Value (APV)**, of a death (or pure-survival) benefit — and its **variance**. You discount each possible payment back to today, multiply by the probability it happens, and add them up.

---

## The intuition behind EPV (read this first)

Imagine an insurer sells a policy today that will pay a benefit at some unknown future moment (when the insured dies, or when they survive to a maturity date). The insurer asks: **"What is this promise worth to me today?"** That single number is the **EPV**.

Two completely different forces act on every future dollar, and EPV combines them:

**1. Time value of money — the *discount*.**
A dollar paid in 10 years is worth less than a dollar today, because today's dollar could earn interest. So we shrink each future payment back to today by multiplying by $v^{t} = \dfrac{1}{(1+i)^{t}}$. The further away the payment, the smaller it is worth now. This is the $v^{t}$ (or $e^{-\delta t}$) factor.

**2. Uncertainty — the *probability*.**
The payment might **not** happen at that time — the insured might die earlier, later, or (for a pure endowment) not survive to collect. So we weight each possible payment by **how likely it is to occur at that time**: survive to then ($_{t}p_x$) and *then* the event happens ($q_{x+k}$ or $\mu_{x+t}$). Unlikely payments contribute little.

Multiply the two together for every possible payment time and **add them all up**:

$$\text{EPV} = \sum_{\text{all possible times}} \underbrace{(\text{benefit})}_{\text{how much}} \times \underbrace{(\text{discount})}_{\substack{\text{worth-today}\\\text{factor}}} \times \underbrace{(\text{probability})}_{\substack{\text{chance it}\\\text{happens then}}}$$

That's the entire chapter in one line. Every formula ($A_x$, $A^{1}_{x:\overline{n\|}}$, $_{n}E_x$, $\bar A_x$, …) is just this same sum/integral with different benefits, time windows, and timing of payment.

### Three ways to "feel" what EPV means

- **It's a weighted average.** $E[Z]$ is the *average* present value of the benefit across every possible future lifetime — each future weighted by its probability. Some futures (early death) give a big present value; others (late death or survival) give a small one. EPV is the balance point.

- **It's the fair price (net single premium).** If the insurer charges exactly the EPV as a one-time premium and invests it at rate $i$, then **on average** the accumulated fund is exactly enough to pay the benefit. Charge less and the insurer loses money on average; charge more and it's overpriced. EPV is the break-even, risk-neutral price.

- **It's what actually happens to a big pool (Law of Large Numbers).** Sell the policy to 10,000 independent lives. Individual outcomes vary wildly, but the **average** payout per policy (in present-value terms) converges to the EPV. That's why an insurer can price off $E[Z]$ even though any single policy's outcome is random.

### Why we also care about the variance
EPV ($E[Z]$) tells the insurer the *average* cost, but not the *risk*. Two policies can have the same EPV yet very different spread: one nearly always pays close to its average, another sometimes pays a huge discounted benefit (early death) and sometimes almost nothing. $\text{Var}(Z) = {}^{2}A - A^{2}$ measures that spread — it's how the insurer judges how much capital to hold and how risky the product is. **EPV = the price; variance = the risk around it.**

### Why "discount first, then average" is the whole trick
A common beginner confusion: *should I average the lifetimes first, or discount first?* Always **discount each outcome, then average** — because discounting is non-linear ($v^{t}$ is curved), so the present value of the *average* lifetime is **not** the average of the *present values*. EPV does it in the correct order: form $Z = (\text{benefit})\,v^{T}$ for each possible $T$, *then* take the expectation $E[Z]$.

---

## How to use this in 2 days

- **Day 1 (fundamentals):** Read the *Notation key* + *Cheat-sheet*. Do the 9 *Worked examples* with pen and paper (copy the steps). Then do **Tier 1** and **Tier 2** practice (Q1–Q14). Mark anything you got wrong.
- **Day 2 (exam mode):** Re-read the cheat-sheet from memory. Do **Tier 3** (Q15–Q20) timed at ~6 min each, closed-book. Then re-do every question you missed on Day 1.
- Always try a question *before* reading its solution. The solutions are in a separate section at the bottom on purpose.

---

## Notation key

| Symbol | Meaning |
|---|---|
| $(x)$ | a life currently aged $x$ |
| $T$ or $T_x$ | future lifetime (continuous, exact time of death) |
| $K_x$ | curtate future lifetime $=\lfloor T \rfloor$ (whole years lived) |
| $i$ | annual effective interest rate |
| $v$ | annual discount factor, $v=\dfrac{1}{1+i}$ |
| $d$ | discount rate, $d = 1-v = iv$ |
| $\delta$ | force of interest, $\delta=\ln(1+i)$, so $v=e^{-\delta}$ |
| $\mu_{x+t}$ | force of mortality (instantaneous death rate) |
| $q_{x+k}$ | prob a life aged $x+k$ dies within 1 year |
| ${}_{k}p_x$ | prob $(x)$ survives $k$ years, ${}_{k}p_x = p_x\,p_{x+1}\cdots p_{x+k-1}$ |
| $A_x$ | EPV of **whole life** insurance of 1, paid at **end of year of death** |
| $A^{1}_{x:\overline{n\|}}$ | EPV of **$n$-year term** insurance (death only, within $n$ yrs) |
| ${}_{n}E_x$ | EPV of **$n$-year pure endowment** of 1 (pays only if alive at $n$) |
| $A_{x:\overline{n\|}}$ | EPV of **$n$-year endowment** insurance (death **or** survival) |
| ${}_{m\|}A_x$ | EPV of **$m$-year deferred** whole life insurance |
| $\bar A_x,\ \bar A^{1}_{x:\overline{n\|}}$ | continuous versions — benefit paid at **moment of death** |
| ${}^{2}A_x$ | the **second moment** function — same formula at **doubled force of interest** |
| $Z$ | present-value random variable of the benefit; $\text{EPV}=E[Z]$ |

A **bar** ($\bar A$) = paid at the moment of death (continuous). **No bar** ($A$) = paid at the end of the year of death (discrete). The small **1** above $x$ (as in $A^{1}_{x:\overline{n|}}$) = death benefit only.

---

## The three core types of insurance

Almost everything in Part 4 is a combination of just **three basic policies**. They differ in **one question: under what circumstance does the benefit get paid?**

### 1. Whole life insurance — $A_x$  (continuous: $\bar A_x$)
**Pays the benefit whenever death occurs — no time limit.**
Since everyone dies eventually, this benefit is **certain to be paid**; the only uncertainty is *when* (which affects the discount). It is the most expensive of the three because the payment is guaranteed.
$$A_x = \sum_{k=0}^{\infty} v^{\,k+1}\,{}_{k}p_x\,q_{x+k}$$
*Intuition:* you're paying for a benefit that will definitely come; you're really just buying down the timing risk.

### 2. Term insurance — $A^{1}_{x:\overline{n|}}$  (continuous: $\bar A^{1}_{x:\overline{n|}}$)
**Pays the benefit only if death occurs within the next $n$ years.** Survive the term and you get **nothing** — coverage simply expires.
$$A^{1}_{x:\overline{n|}} = \sum_{k=0}^{n-1} v^{\,k+1}\,{}_{k}p_x\,q_{x+k}$$
*Intuition:* pure protection, no savings. It is **cheap**, because most people survive a short term and never collect. This is the policy a young family buys to cover a mortgage.
*Notation note:* the small **$1$ sits over the $x$** — meaning *"the life $(x)$ must fail (die) first, before the term ends"* to trigger payment.

### 3. Endowment insurance — $A_{x:\overline{n|}}$  (continuous: $\bar A_{x:\overline{n|}}$)
**Pays the benefit either way:** on death if it happens within $n$ years, **or** as a survival (maturity) payment at time $n$ if the insured is still alive. So this policy **always pays** exactly once.
$$A_{x:\overline{n|}} = \underbrace{A^{1}_{x:\overline{n|}}}_{\text{death within }n} + \underbrace{{}_{n}E_x}_{\text{survive to }n}$$
*Intuition:* protection **plus** a forced savings plan — you (or your beneficiary) are guaranteed a payout. More expensive than term, comparable in spirit to whole life but capped at time $n$.

### The supporting building block: pure endowment — ${}_{n}E_x$  (also written $A_{x:\overline{n|}}^{\ \ 1}$)
**Pays 1 only if the insured survives to time $n$** — nothing on death. This is the *savings-only* half of an endowment.
$$_{n}E_x = v^{\,n}\,{}_{n}p_x$$
It doubles as the universal **"survive-and-discount" factor** that appears in deferred insurance, endowments, and annuities.
*Notation note:* here the small **$1$ sits over the $n$** — meaning *"the term must fail (end) first, i.e. you outlive it"* to trigger payment. **Mnemonic: the $1$ marks which side must happen first — over the $x$ = the person dies first (term); over the $n$ = the time runs out first (pure endowment).**

### How they fit together

| Policy | Notation | Pays on death in $[0,n)$? | Pays on survival to $n$? | Relative cost |
|---|---|---|---|---|
| Whole life | $A_x$ | yes (any time) | n/a (no limit) | highest (certain) |
| Term | $A^{1}_{x:\overline{n\|}}$ | yes | **no** | lowest |
| Pure endowment | ${}_{n}E_x$ | **no** | yes | low–moderate |
| Endowment | $A_{x:\overline{n\|}}$ | yes | yes | high (always pays) |

Two relationships to lock in:
$$\boxed{A_{x:\overline{n|}} = A^{1}_{x:\overline{n|}} + {}_{n}E_x}\qquad\text{(endowment = term + pure endowment)}$$
$$\boxed{A_x = A^{1}_{x:\overline{n|}} + {}_{n}E_x\,A_{x+n}}\qquad\text{(whole life = }n\text{-yr term + a whole life starting at age }x+n\text{)}$$

The second one is just **whole life = term protection now + deferred whole life later**, where ${}_{n}E_x\,A_{x+n} = {}_{n|}A_x$ is the deferred piece. Almost every exam question is one of these three policies — possibly with a level/varying benefit, possibly deferred, possibly continuous — but always built from these blocks.

---

## Cheat-sheet (memorize these)

### 1. Whole life (discrete) $A_x$
Benefit 1 paid at end of year of death:
$$A_x = \sum_{k=0}^{\infty} v^{\,k+1}\; {}_{k}p_x\; q_{x+k}$$
Each term $=$ (discount for $k+1$ years) $\times$ (survive $k$ years) $\times$ (die in year $k+1$).

**Recursion (very useful):**
$$A_x = v\,\big(q_x + p_x\,A_{x+1}\big)$$
This handles a **different interest rate in the first year**: discount the first year at the year-1 rate, then $A_{x+1}$ uses the later rate.

### 2. Term, pure endowment, endowment
$$A^{1}_{x:\overline{n|}} = \sum_{k=0}^{n-1} v^{\,k+1}\, {}_{k}p_x\, q_{x+k}
\qquad
{}_{n}E_x = v^{\,n}\, {}_{n}p_x
\qquad
A_{x:\overline{n|}} = A^{1}_{x:\overline{n|}} + {}_{n}E_x$$
$$\boxed{\text{endowment} = \text{term} + \text{pure endowment}}$$
${}_{n}E_x$ is also the **discount factor for survival** — it appears everywhere as a building block.

### 3. Deferred insurance
$$
{}_{m|}A_x = {}_{m}E_x\; A_{x+m}
\qquad
{}_{m|n}A^{1}_x = {}_{m}E_x\; A^{1}_{x+m:\overline{n|}}
$$
$$A^{1}_{x:\overline{n|}} = A_x - {}_{n}E_x\,A_{x+n}\quad(\text{whole life minus the deferred part})$$

### 4. Continuous insurance $\bar A_x$ (moment of death)
$$\bar A_x = \int_{0}^{\infty} v^{\,t}\, {}_{t}p_x\, \mu_{x+t}\,dt = \int_{0}^{\infty} e^{-\delta t}\, {}_{t}p_x\, \mu_{x+t}\,dt$$
**Constant force shortcut** (when both $\mu$ and $\delta$ are constant):
$$\bar A_x = \frac{\mu}{\mu+\delta}\qquad\qquad {}^{2}\bar A_x = \frac{\mu}{\mu+2\delta}$$
**UDD timing conversion** (end-of-year $\to$ moment of death): $\ \bar A_x \approx \dfrac{i}{\delta}\,A_x$.

### 5. Variance — the ${}^{2}A$ trick (HIGH YIELD)
For a level benefit of size $b$, $Z = b\,v^{K+1}$ (or $b\,v^{T}$). Then:
$$E[Z] = b\,A,\qquad E[Z^2] = b^{2}\,{}^{2}A,\qquad \text{Var}(Z) = b^{2}\big({}^{2}A - A^{2}\big)$$
**How to get ${}^{2}A$:** use the SAME insurance formula but at the **doubled force of interest**.
- Continuous: replace $\delta$ with $2\delta$.
- Discrete: replace $i$ with $i' = i^{2}+2i$ (because $1+i' = (1+i)^2$, i.e. use $v^{2}$ in place of $v$).

### 6. Non-level / varying benefits (do it from first principles)
If the benefit changes over time, build $E[Z]$ term by term:
$$E[Z] = \sum (\text{benefit})\cdot(\text{discount})\cdot(\text{prob of dying then})$$
$$E[Z^2] = \sum (\text{benefit})^{2}\cdot(\text{discount})^{2}\cdot(\text{prob})\quad\leftarrow\ \text{square benefit AND discount}$$
For a benefit that is one amount for the first $n$ years and another after, split into a **term piece** $+$ a **deferred piece** (see Example 7, Q17).

### 7. Percentiles of $Z$ (the trickiest skill)
A death benefit's $Z$ is **larger when death is earlier** (less discounting). To find the $100p$-th percentile of $Z$:
1. Earlier death $\Rightarrow$ bigger $Z$, so the **upper tail of $Z$ = lower tail of $T$** (early deaths).
2. Find the death time $t^{*}$ such that the probability of surviving to $t^{*}$ equals $p$: solve $\ {}_{t^{*}}p_x = p$.
3. Plug $t^{*}$ into the benefit's present value.

Watch for a **mass of probability at $Z=0$** (e.g. term insurance, where survivors get nothing): if more than $p$ of lives survive the term, the percentile is $0$.

> Forward-pointer (NOT Part 4, don't memorize now): $A_x = 1 - d\,\ddot a_x$ links insurances to annuities (Part 5).

---

## Worked examples (one per topic)

**Ex 1 — Whole life recursion.** Given $A_{x+1}=0.30$, $q_x=0.04$, $i=0.05$.
$$A_x = v(q_x + p_x A_{x+1}) = \tfrac{1}{1.05}(0.04 + 0.96\cdot 0.30) = 0.952381\cdot 0.328 = 0.3124.$$

**Ex 2 — Term insurance from a $q$-table.** $1000$ of 3-yr term, $i=0.06$, $q_x=0.02,\ q_{x+1}=0.03,\ q_{x+2}=0.04$.
$$1000\big[v\cdot 0.02 + v^{2}(0.98)(0.03) + v^{3}(0.98\cdot 0.97)(0.04)\big] = 1000(0.018868+0.026166+0.031926)=76.96.$$

**Ex 3 — Pure endowment.** $i=0.05$, ${}_{10}p_x=0.85$. $\ {}_{10}E_x = v^{10}\cdot 0.85 = 0.613913\cdot 0.85 = 0.5218.$

**Ex 4 — Endowment = term + pure endowment.** If $A^{1}_{x:\overline{n|}}=0.15$ and ${}_{n}E_x=0.60$, then $A_{x:\overline{n|}}=0.75.$

**Ex 5 — Deferred whole life.** ${}_{10}E_x=0.55,\ A_{x+10}=0.40 \Rightarrow {}_{10|}A_x = 0.55\cdot 0.40 = 0.22.$

**Ex 6 — Continuous, constant force.** $\mu=0.02,\ \delta=0.05$:
$$\bar A_x = \frac{0.02}{0.07}=0.2857,\quad {}^{2}\bar A_x = \frac{0.02}{0.12}=0.1667,\quad \text{Var}(Z)=0.1667-0.2857^{2}=0.0850\ (b=1).$$

**Ex 7 — Step benefit (split it).** Whole life on $(40)$ paying $1$ in first 20 yrs, $2$ after. Given $A_{40}=0.30,\ {}_{20}E_{40}=0.45,\ A_{60}=0.55$.
$${}_{20|}A_{40} = {}_{20}E_{40}\,A_{60} = 0.2475,\quad A^{1}_{40:\overline{20|}} = A_{40}-0.2475 = 0.0525,$$
$$E[Z] = 1(0.0525) + 2(0.2475) = 0.5475.$$

**Ex 8 — Variance with ${}^{2}A$.** $A_x=0.25,\ {}^{2}A_x=0.10,\ b=1$: $\ \text{Var}(Z)=0.10-0.25^{2}=0.0375.$

**Ex 9 — Percentile.** Whole life $100{,}000$, moment of death, $\delta=0.04$, $T\sim\text{Uniform}(0,50)$.
$90$th pct of $Z=$ earliest $10\%$ of deaths $\Rightarrow P(T\le t^{*})=0.10\Rightarrow t^{*}=5$:
$$Z = 100{,}000\,e^{-0.04\cdot 5} = 100{,}000\,e^{-0.2} = 81{,}873.$$

---

# PRACTICE QUESTIONS

*Try each before checking. Answers + full solutions are in the last section.*

## Tier 1 — single-formula plug-ins

**Q1.** $i = 0.05$ and ${}_{10}p_x = 0.85$. Calculate ${}_{10}E_x$.
(A) 0.495  (B) 0.522  (C) 0.549  (D) 0.576  (E) 0.603

**Q2.** For a 3-year term insurance of $1000$ on $(x)$, death benefit at end of year of death, $i = 0.06$:
$q_x = 0.02,\ q_{x+1} = 0.03,\ q_{x+2} = 0.04$. Calculate the EPV.
(A) 71  (B) 73  (C) 75  (D) 77  (E) 79

**Q3.** For a whole life insurance of 1 on $(x)$ payable at the moment of death, the force of mortality is constant $\mu = 0.02$ and $\delta = 0.05$. Calculate $\bar A_x$.
(A) 0.286  (B) 0.303  (C) 0.320  (D) 0.337  (E) 0.354

**Q4.** Same data as Q3 ($\mu = 0.02,\ \delta = 0.05$). Calculate the second moment ${}^{2}\bar A_x$.
(A) 0.111  (B) 0.125  (C) 0.143  (D) 0.154  (E) 0.167

**Q5.** Given $A_{x+1} = 0.30,\ q_x = 0.04,\ i = 0.05$. Calculate $A_x$.
(A) 0.298  (B) 0.312  (C) 0.326  (D) 0.340  (E) 0.354

**Q6.** Given ${}_{10}E_x = 0.55$ and $A_{x+10} = 0.40$. Calculate the 10-year deferred whole life insurance ${}_{10|}A_x$.
(A) 0.16  (B) 0.18  (C) 0.20  (D) 0.22  (E) 0.24

**Q7.** Given the $n$-year term insurance $A^{1}_{x:\overline{n|}} = 0.15$ and the $n$-year pure endowment ${}_{n}E_x = 0.60$. Calculate the $n$-year endowment insurance $A_{x:\overline{n|}}$.
(A) 0.63  (B) 0.66  (C) 0.69  (D) 0.72  (E) 0.75

## Tier 2 — two-step problems

**Q8.** For a whole life insurance of 1 on $(x)$, $A_x = 0.25$ and ${}^{2}A_x = 0.10$. Calculate $\text{Var}(Z)$.
(A) 0.0375  (B) 0.050  (C) 0.0625  (D) 0.075  (E) 0.0875

**Q9.** For a whole life insurance of **$1000$** on $(x)$ payable at the moment of death, $\mu = 0.03$ (constant) and $\delta = 0.06$. Calculate $\text{Var}(Z)$.
(A) 84,000  (B) 86,500  (C) 88,900  (D) 91,300  (E) 93,700

**Q10.** For a 2-year **endowment** insurance of $1000$ on $(x)$, death benefit at end of year of death, $i = 0.05$: $q_x = 0.08,\ q_{x+1} = 0.10$. Calculate the EPV.
(A) 902  (B) 911  (C) 920  (D) 929  (E) 938

**Q11.** For a 2-year deferred, 2-year term insurance of $1000$ on $(x)$, end of year of death, $i = 0.05$:
$p_x = 0.95,\ p_{x+1} = 0.94,\ q_{x+2} = 0.08,\ p_{x+2} = 0.92,\ q_{x+3} = 0.10$. Calculate the EPV.
(A) 109  (B) 114  (C) 119  (D) 124  (E) 129

**Q12.** For a 20-year pure endowment of 1 on $(x)$, $Z$ is the present-value random variable. You are given $\text{Var}(Z) = 0.15\,E[Z]$ and ${}_{20}p_x = 0.70$. Calculate the annual effective interest rate $i$.
(A) 3.0%  (B) 3.5%  (C) 4.0%  (D) 4.5%  (E) 5.0%

**Q13.** For a whole life insurance of $1000$ on $(50)$, end of year of death: $i = 0.04$ in the **first year** and $i = 0.05$ in all subsequent years. Given $q_{50} = 0.05$ and (at 5%) $A_{51} = 0.40$. Calculate the EPV.
(A) 401  (B) 405  (C) 409  (D) 413  (E) 417

**Q14.** For a 2-year term insurance of $1000$ on $(x)$, end of year of death, $i = 0.05$: $q_x = 0.10,\ q_{x+1} = 0.20$. Calculate $\text{Var}(Z)$.
(A) 160,000  (B) 166,000  (C) 172,000  (D) 178,000  (E) 184,000

## Tier 3 — exam-level

**Q15.** For a special fully continuous whole life insurance on $(x)$:
- $\mu_{x+t} = 0.04,\ t \ge 0$
- $\delta = 0.06$
- the death benefit at time $t$ is $b_t = e^{0.03t},\ t \ge 0$
- $Z$ is the present-value random variable.

Calculate $\text{Var}(Z)$.
(A) 0.068  (B) 0.073  (C) 0.078  (D) 0.083  (E) 0.088

**Q16.** For a 30-year term insurance of $100{,}000$ on $(x)$, payable at the moment of death:
- the force of mortality is constant $\mu = 0.01$
- $\delta = 0.05$

Calculate the 95th percentile of the present-value-of-benefits random variable.
(A) 71,000  (B) 73,500  (C) 76,000  (D) 77,400  (E) 79,800

**Q17.** For a special whole life insurance on $(40)$, death benefit at end of year of death:
- the benefit is **$1000$** if death occurs in the first 20 years, and **$2000$** thereafter
- $A_{40} = 0.30,\ {}_{20}E_{40} = 0.45,\ A_{60} = 0.55$

Calculate the EPV of this insurance.
(A) 535  (B) 548  (C) 561  (D) 574  (E) 587

**Q18.** For a 2-year term insurance of $1000$ on $[60]$ (a **select** life), end of year of death, $i = 0.05$.
From a 3-year select-and-ultimate table: $q_{[60]} = 0.06,\ q_{[60]+1} = 0.08$. Calculate the EPV.
(A) 105  (B) 110  (C) 115  (D) 120  (E) 125

**Q19.** For a special 3-year term insurance on $(x)$, end of year of death, $i = 0.05$. The death benefit is **$1000$** if death is in year 1, **$2000$** in year 2, **$3000$** in year 3. Mortality: $q_x = 0.10,\ q_{x+1} = 0.15,\ q_{x+2} = 0.20$. Calculate the EPV.
(A) 705  (B) 721  (C) 737  (D) 753  (E) 769

**Q20.** For a whole life insurance of $100{,}000$ on $(x)$ payable at the moment of death, $\delta = 0.04$. The future lifetime $T$ is **uniformly distributed on $(0, 50)$**. Calculate the 90th percentile of the present-value-of-benefits random variable.
(A) 76,000  (B) 78,000  (C) 80,000  (D) 81,900  (E) 83,800

---

# SOLUTIONS

> Each solution names the formula, shows the arithmetic, gives the answer letter, and ends with the common trap.

### Q1 — Answer (B) 0.522
Pure endowment: ${}_{n}E_x = v^{n}\, {}_{n}p_x$.
$$v^{10} = 1.05^{-10} = 0.613913,\qquad {}_{10}E_x = 0.613913\times 0.85 = 0.5218.$$
**Trap:** a pure endowment pays **only on survival** — there is no death term.

### Q2 — Answer (D) 77
$$\text{EPV} = 1000\big[v\,q_x + v^{2}p_x q_{x+1} + v^{3}\,{}_{2}p_x q_{x+2}\big],\quad v=\tfrac{1}{1.06}.$$
$$= 1000\big[0.018868 + 0.889996(0.98)(0.03) + 0.839619(0.9506)(0.04)\big] = 1000(0.0769594)=76.96.$$
**Trap:** discount each death by $k+1$ years (end of year of death) and carry survival probabilities ${}_{k}p_x$ forward.

### Q3 — Answer (A) 0.286
$$\bar A_x = \frac{\mu}{\mu+\delta} = \frac{0.02}{0.02+0.05} = \frac{0.02}{0.07} = 0.2857.$$
**Trap:** this shortcut needs **both** $\mu$ and $\delta$ constant.

### Q4 — Answer (E) 0.167
$${}^{2}\bar A_x = \frac{\mu}{\mu+2\delta} = \frac{0.02}{0.02+0.10} = \frac{0.02}{0.12} = 0.1667.$$
**Trap:** you double $\delta$, **not** $\mu$.

### Q5 — Answer (B) 0.312
$$A_x = v(q_x + p_x A_{x+1}) = \tfrac{1}{1.05}(0.04 + 0.96\cdot 0.30) = 0.952381\cdot 0.328 = 0.3124.$$
**Trap:** the death part $q_x$ is paid (discounted 1 year); the survival part carries the *next* age's insurance value.

### Q6 — Answer (D) 0.22
$${}_{10|}A_x = {}_{10}E_x\, A_{x+10} = 0.55\times 0.40 = 0.22.$$
**Trap:** the deferral factor ${}_{m}E_x$ already includes both the discount $v^{m}$ and survival ${}_{m}p_x$.

### Q7 — Answer (E) 0.75
$$A_{x:\overline{n|}} = A^{1}_{x:\overline{n|}} + {}_{n}E_x = 0.15 + 0.60 = 0.75.$$
**Trap:** endowment insurance = death benefit (term) **plus** survival benefit (pure endowment).

### Q8 — Answer (A) 0.0375
$$\text{Var}(Z) = {}^{2}A_x - (A_x)^{2} = 0.10 - 0.25^{2} = 0.10 - 0.0625 = 0.0375.$$
**Trap:** the variance uses ${}^{2}A$ (second moment), not $A$ twice.

### Q9 — Answer (C) 88,900
$$\bar A_x = \frac{0.03}{0.09} = 0.33333,\qquad {}^{2}\bar A_x = \frac{0.03}{0.15} = 0.20.$$
$$\text{Var}(Z) = 1000^{2}\big({}^{2}\bar A_x - \bar A_x^{2}\big) = 10^{6}(0.20 - 0.11111) = 10^{6}(0.088889) = 88{,}889.$$
**Trap:** scale variance by **$b^{2}=1000^{2}=10^{6}$**.

### Q10 — Answer (B) 911
Endowment pays on death in year 1 or 2, **or** on survival to time 2. $v=\tfrac{1}{1.05}$.
$$\underbrace{v\,q_x}_{0.076190} + \underbrace{v^{2}p_x q_{x+1}}_{0.907029(0.92)(0.10)=0.083447} + \underbrace{v^{2}\,{}_{2}p_x}_{0.907029(0.92\cdot 0.90)=0.751020} = 0.910657.$$
$\times 1000 = 910.66 \approx 911.$
**Trap:** don't forget the **survival/maturity** term $v^{2}\,{}_{2}p_x$ — that's what makes it an endowment, not just term.

### Q11 — Answer (E) 129
Deferred 2 years, then 2-year term: pay only for deaths in years 3 and 4.
$${}_{2}p_x = 0.95\cdot 0.94 = 0.893,\qquad {}_{3}p_x = 0.893\cdot 0.92 = 0.82156.$$
$$v^{3}\,{}_{2}p_x q_{x+2} + v^{4}\,{}_{3}p_x q_{x+3} = 0.863838(0.893)(0.08) + 0.822702(0.82156)(0.10) = 0.061721 + 0.067589 = 0.129310.$$
$\times 1000 = 129.3 \approx 129.$
**Trap:** a death in **year 3** is discounted **3** years ($v^{3}$) and requires surviving the first **2** years (${}_{2}p_x$).

### Q12 — Answer (B) 3.5%
$Z = v^{20}$ if alive at 20, else 0. So $E[Z] = v^{20}\,{}_{20}p_x$ and $E[Z^{2}] = v^{40}\,{}_{20}p_x$.
$$\text{Var}(Z) = v^{40}\,{}_{20}p_x - \big(v^{20}\,{}_{20}p_x\big)^{2} = v^{40}\,{}_{20}p_x\big(1 - {}_{20}p_x\big).$$
Set $\text{Var}(Z)=0.15\,E[Z]$:
$$v^{40}\,{}_{20}p_x(1-{}_{20}p_x) = 0.15\,v^{20}\,{}_{20}p_x \ \Rightarrow\ v^{20}(1-0.70)=0.15 \ \Rightarrow\ v^{20}=0.5.$$
$$(1+i)^{20} = 2 \ \Rightarrow\ i = 2^{1/20} - 1 = 0.0353 \approx 3.5\%.$$
**Trap:** for a 2-point random variable, $E[Z^{2}]$ uses $v^{40}$ (square the discount) but the **same** survival prob ${}_{20}p_x$ (not squared).

### Q13 — Answer (D) 413
First-year rate differs, so discount year 1 at 4% and use $A_{51}$ (already at 5%) for the rest:
$$\text{EPV} = 1000\cdot\tfrac{1}{1.04}\big(q_{50} + p_{50}A_{51}\big) = 1000(0.961538)(0.05 + 0.95\cdot 0.40) = 1000(0.961538)(0.43) = 413.5 \approx 413.$$
**Trap:** only the **first** year's discount uses 4%; $A_{51}$ bundles all later years at 5%.

### Q14 — Answer (C) 172,000
First moment (5%): $A^{1} = v\,q_x + v^{2}p_x q_{x+1} = 0.952381(0.10) + 0.907029(0.90)(0.20) = 0.258503$, so $E[Z]=258.50$.
Second moment uses doubled interest $i' = i^{2}+2i = 0.1025$, i.e. $v'=\tfrac{1}{1.1025}$:
$${}^{2}A^{1} = v'q_x + v'^{2}p_x q_{x+1} = 0.907029(0.10) + 0.822702(0.90)(0.20) = 0.238789,\quad E[Z^{2}]=238{,}789.$$
$$\text{Var}(Z) = 238{,}789 - 258.50^{2} = 238{,}789 - 66{,}824 = 171{,}965 \approx 172{,}000.$$
**Trap:** for ${}^{2}A$ you raise the *interest* (use $v^{2}$ everywhere) — survival probabilities stay the same.

### Q15 — Answer (B) 0.073
Fold benefit growth into the discount: $Z = b_t v^{T} = e^{0.03T}e^{-0.06T} = e^{-0.03T}$.
With $T\sim\text{Exponential}(\mu=0.04)$, use $E[e^{aT}] = \dfrac{\mu}{\mu-a}$:
$$E[Z] = E[e^{-0.03T}] = \frac{0.04}{0.04+0.03} = 0.571429,\qquad E[Z^{2}] = E[e^{-0.06T}] = \frac{0.04}{0.04+0.06} = 0.400000.$$
$$\text{Var}(Z) = 0.40 - 0.571429^{2} = 0.40 - 0.326531 = 0.073469 \approx 0.073.$$
**Trap:** combine the benefit growth and discount into ONE exponent **first**; then it's just a constant-force expectation.

### Q16 — Answer (D) 77,400
$Z = 100{,}000\,e^{-0.05T}$ for $T\le 30$. Earlier death $\Rightarrow$ larger $Z$, so the **95th percentile of $Z$ = earliest 5% of deaths**.
Find $t^{*}$ with survival $P(T>t^{*}) = 0.95$, i.e. $e^{-0.01 t^{*}} = 0.95$:
$$t^{*} = \frac{-\ln 0.95}{0.01} = \frac{0.0512933}{0.01} = 5.1293\ (<30\ \checkmark).$$
$$Z = 100{,}000\,e^{-0.05\cdot 5.1293} = 100{,}000\,e^{-0.256466} = 100{,}000(0.773796) = 77{,}380 \approx 77{,}400.$$
**Trap:** the top 5% of *payouts* = the bottom 5% of *survival times*; set ${}_{t^{*}}p_x = 0.95$, not 0.05.

### Q17 — Answer (B) 548
Split the benefit. Deferred (after 20 yrs) piece: ${}_{20|}A_{40} = {}_{20}E_{40}\,A_{60} = 0.45\cdot 0.55 = 0.2475$.
Term (first 20 yrs) piece: $A^{1}_{40:\overline{20|}} = A_{40} - {}_{20|}A_{40} = 0.30 - 0.2475 = 0.0525$.
$$\text{EPV} = 1000\,A^{1}_{40:\overline{20|}} + 2000\,{}_{20|}A_{40} = 1000(0.0525) + 2000(0.2475) = 52.5 + 495 = 547.5 \approx 548.$$
**Trap (shortcut):** a flat $1000$ whole life is $1000\,A_{40}=300$, plus an *extra* $1000$ only after 20 yrs $=1000(0.2475)=247.5$, total $547.5$ — same answer.

### Q18 — Answer (E) 125
Select life — read rates along the select row. $v=\tfrac{1}{1.05}$.
$$A^{1} = v\,q_{[60]} + v^{2}\,p_{[60]}\,q_{[60]+1} = 0.952381(0.06) + 0.907029(0.94)(0.08) = 0.057143 + 0.068209 = 0.125352.$$
$\times 1000 = 125.4 \approx 125.$
**Trap:** use the **select** rates $q_{[60]},\,q_{[60]+1}$ (lower than ultimate), and $p_{[60]} = 1 - q_{[60]} = 0.94$.

### Q19 — Answer (C) 737
Increasing benefit — build term by term. $v=\tfrac{1}{1.05}$.
$$
\begin{aligned}
\text{yr 1: } & 1000\,v\,q_x = 1000(0.952381)(0.10) = 95.24\\
\text{yr 2: } & 2000\,v^{2}p_x q_{x+1} = 2000(0.907029)(0.90)(0.15) = 244.90\\
\text{yr 3: } & 3000\,v^{3}\,{}_{2}p_x q_{x+2} = 3000(0.863838)(0.90\cdot 0.85)(0.20) = 396.50
\end{aligned}
$$
$$\text{EPV} = 95.24 + 244.90 + 396.50 = 736.6 \approx 737.$$
**Trap:** multiply each year by **that year's** benefit (1000, 2000, 3000); don't factor out a single amount.

### Q20 — Answer (D) 81,900
$Z = 100{,}000\,e^{-0.04T}$, $T\sim\text{Uniform}(0,50)$. 90th percentile of $Z$ = earliest 10% of deaths.
$$P(T\le t^{*}) = 0.10 \ \Rightarrow\ \frac{t^{*}}{50} = 0.10 \ \Rightarrow\ t^{*} = 5.$$
$$Z = 100{,}000\,e^{-0.04\cdot 5} = 100{,}000\,e^{-0.2} = 100{,}000(0.818731) = 81{,}873 \approx 81{,}900.$$
**Trap:** uniform $T$ makes the survival-time percentile easy ($t^{*}=5$); the monotonic discount then turns the 10%-earliest deaths into the **90th** percentile of $Z$.

---

## One-page recap (revise the morning of the exam)

1. **EPV $= \sum (\text{benefit})\times(\text{discount})\times(\text{prob of that payment})$.** Build it term-by-term when in doubt.
2. **End of year of death** $\to v^{k+1}$ and $q$. **Moment of death** $\to$ integrate with $\mu$.
3. **${}_{n}E_x = v^{n}\,{}_{n}p_x$** is the universal "survive-and-discount" block. Endowment $=$ term $+\,{}_{n}E_x$. Deferred $= {}_{m}E_x\,A_{x+m}$.
4. **$\text{Var}(Z) = b^{2}\big({}^{2}A - A^{2}\big)$.** Get ${}^{2}A$ by doubling the force of interest ($2\delta$, or rate $i^{2}+2i$, i.e. use $v^{2}$).
5. **Varying benefit + constant force:** fold benefit growth into the discount exponent, then it's a clean $\dfrac{\mu}{\mu+\delta^{*}}$.
6. **Percentiles:** earlier death $=$ bigger payout. $p$-th percentile of $Z$ $\leftrightarrow$ solve ${}_{t^{*}}p_x = p$, then PV the benefit at $t^{*}$. Watch for $Z=0$ mass.
7. **Recursion** $A_x = v(q_x + p_x A_{x+1})$ handles a different first-year interest rate.

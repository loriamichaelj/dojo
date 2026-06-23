# Foundational Math for a Quant

> **Claim:** A working quant needs surprisingly little exotic math, but needs the
> *core* — linear algebra, probability, calculus, optimization, and a bit of stochastic
> calculus — fluently enough to reach for the right tool without looking it up. This note
> is the map: what each pillar is *for*, the handful of results that actually get used,
> and where the finance applications hook in.

This is a living reference. Deeper threads (Itô calculus, convex duality, spectral
methods) will graduate into their own notes; here we pin the vocabulary and the
load-bearing theorems. Applied estimation/statistics lives in
[`../quantitative-analysis/`](../quantitative-analysis/).

---

## 0. The five pillars (and why a quant cares)

| Pillar | One-line job | Where it shows up |
|---|---|---|
| **Linear algebra** | represent & decompose data and risk | covariance matrices, PCA, regression, factor models |
| **Calculus & analysis** | local behavior, sensitivities | Greeks, gradients, Taylor/delta method |
| **Probability** | model uncertainty | return distributions, pricing, risk measures |
| **Stochastic calculus** | dynamics of randomness in time | Black–Scholes, rates models, SDE simulation |
| **Optimization** | choose the best action under constraints | portfolio construction, calibration, ML training |

A useful mental model: **linear algebra is the data layer, probability is the
uncertainty layer, calculus/optimization is the decision layer, and stochastic calculus
is the time layer that glues them together for continuous-time finance.**

---

## 1. Linear algebra

The single most-used pillar in quant work. Most of "machine learning" and "factor
modeling" is linear algebra wearing different hats.

### Core objects
- **Vector** $x \in \mathbb{R}^n$ — a point, a return series, a portfolio of weights.
- **Matrix** $A \in \mathbb{R}^{m \times n}$ — a linear map, a dataset ($m$ obs × $n$
  features), or a covariance operator.
- **Inner product** $\langle x, y \rangle = x^\top y$; norm $\|x\|_2 = \sqrt{x^\top x}$.

### Results that actually get used

**Eigendecomposition.** For symmetric $A = A^\top$ (every covariance matrix qualifies),
$$
A = Q \Lambda Q^\top, \qquad Q^\top Q = I,
$$
with real eigenvalues $\lambda_i$ and orthonormal eigenvectors. This *is* PCA: the
eigenvectors of the covariance matrix are the principal components, the eigenvalues are
the variance explained.

**Singular value decomposition (SVD).** Any $A = U \Sigma V^\top$. The Swiss-army knife —
low-rank approximation (denoising a covariance matrix), pseudo-inverse for
least-squares, and the numerically stable way to do almost everything.

**Positive (semi-)definiteness.** $A \succeq 0 \iff x^\top A x \ge 0\ \forall x \iff$ all
eigenvalues $\ge 0$. A valid covariance matrix must be PSD; a portfolio variance
$w^\top \Sigma w$ is non-negative for exactly this reason. Calibration that produces a
non-PSD covariance is a bug.

**Least squares.** The normal equations $\hat\beta = (X^\top X)^{-1} X^\top y$ solve
$\min_\beta \|y - X\beta\|_2^2$ — the workhorse behind every linear factor regression. In
practice solve via QR or SVD, never by inverting $X^\top X$.

> **Finance hook:** portfolio variance $\sigma_p^2 = w^\top \Sigma w$, factor models
> $r = B f + \epsilon$, and risk decomposition are all one matrix identity away from each
> other.

---

## 2. Calculus & real analysis

Calculus supplies *local* approximations and *sensitivities* — which in finance are
literally tradable quantities (the Greeks).

### Single variable
- **Derivative** $f'(x)$ — instantaneous rate of change; for an option, $\partial V /
  \partial S = \Delta$.
- **Taylor expansion** — the most important approximation in finance:
$$
f(x + h) = f(x) + f'(x)\,h + \tfrac{1}{2} f''(x)\,h^2 + O(h^3).
$$
An option's P&L is exactly this: $\Delta$ is the first-order term, $\Gamma$ (i.e.
$f''$) the second-order convexity term.

### Multivariable
- **Gradient** $\nabla f \in \mathbb{R}^n$ — direction of steepest ascent; the object
  every optimizer follows downhill.
- **Hessian** $H = \nabla^2 f$ — curvature; PSD Hessian $\iff$ local convexity.
- **Jacobian** — the multivariate derivative of a vector-valued map; the chain rule (and
  thus backpropagation) is Jacobian composition.

### Analysis ideas worth keeping
- **Convergence / limits** — the rigor under "as $n \to \infty$," which underwrites the
  law of large numbers and Monte Carlo error $\propto 1/\sqrt{n}$.
- **Continuity & differentiability** — assumptions that pricing PDEs quietly rely on; know
  when they break (path-dependent or barrier payoffs).

---

## 3. Probability theory

The language of uncertainty. A quant who is fluent here can read a model's assumptions
off the page.

### Foundations
- **Probability space** $(\Omega, \mathcal{F}, \mathbb{P})$ — outcomes, events, measure.
- **Random variable** $X : \Omega \to \mathbb{R}$; described by its CDF $F_X$ or density
  $f_X$.
- **Expectation** $\mathbb{E}[X] = \int x \, dF_X(x)$; **variance**
  $\operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2$.

### Distributions a quant must know cold
| Distribution | Use |
|---|---|
| **Normal** $\mathcal{N}(\mu, \sigma^2)$ | log-returns (first approximation), CLT limit |
| **Lognormal** | prices under geometric Brownian motion |
| **Student-$t$** | fat-tailed returns; finite df captures kurtosis |
| **Poisson** | jump/event counts, order arrivals |
| **Exponential** | inter-arrival times, durations |

### The two theorems everything rests on
- **Law of Large Numbers (LLN):** sample mean $\to$ true mean. Justifies Monte Carlo and
  backtest averages.
- **Central Limit Theorem (CLT):** sums of many independent shocks are approximately
  normal, $\frac{1}{\sqrt n}\sum (X_i - \mu) \xrightarrow{d} \mathcal{N}(0, \sigma^2)$.
  Why normality is *everywhere* — and a warning, since financial returns have fatter
  tails and dependence that violate the i.i.d. premise.

### Multivariate & dependence
- **Covariance / correlation** — linear co-movement; the entries of $\Sigma$.
- **Conditional expectation** $\mathbb{E}[X \mid \mathcal{G}]$ — the rigorous notion of a
  "best forecast given information," and the backbone of martingale pricing (§5).
- **Caveat:** correlation only captures *linear* dependence. Tail dependence (assets that
  crash together) needs copulas — a frequent blind spot in risk models.

---

## 4. Optimization

Where math becomes a decision. Portfolio construction, model calibration, and ML training
are all "minimize an objective subject to constraints."

### The canonical form
$$
\min_{x} \; f(x) \quad \text{s.t.} \quad g_i(x) \le 0,\; h_j(x) = 0.
$$

### Convexity — the property you pray for
A problem is **convex** if $f$ and the feasible set are convex; then any local minimum is
global and solvers are fast and reliable. Recognizing convexity (or restructuring toward
it) is a core quant skill.

- **First-order condition (unconstrained):** $\nabla f(x^\star) = 0$.
- **Lagrangian / KKT (constrained):** introduce multipliers $\lambda$ and solve
  stationarity + complementary slackness. The multipliers are *shadow prices* — e.g. the
  marginal Sharpe cost of a position limit.

### The archetype: mean–variance portfolio
$$
\max_{w} \; w^\top \mu - \tfrac{\gamma}{2}\, w^\top \Sigma w
\quad \text{s.t.} \quad \mathbf{1}^\top w = 1.
$$
A quadratic program — convex whenever $\Sigma \succeq 0 $ — with a clean closed form. This
single template is the doorway to factor-tilted, constrained, and robust portfolio
construction.

### Numerical methods to recognize
- **Gradient descent** & variants (momentum, Adam) — large-scale / ML.
- **Newton's method** — uses the Hessian; fast near the optimum, the engine behind many
  calibrations.
- **Quadratic / convex programming** (`cvxpy`, OSQP) — constrained portfolio problems.

---

## 5. Stochastic processes & calculus

The *time* layer: how randomness evolves, and the math that makes continuous-time pricing
possible. This is the part most specific to quant finance.

### Building blocks
- **Stochastic process** $\{X_t\}_{t \ge 0}$ — a random variable indexed by time.
- **Filtration** $\{\mathcal{F}_t\}$ — the information available up to $t$ (formalizes "no
  peeking at the future").
- **Martingale** — a process with no drift given current info,
  $\mathbb{E}[X_t \mid \mathcal{F}_s] = X_s$ for $s \le t$. The "fair game"; arbitrage-free
  prices are martingales under a risk-neutral measure.

### Brownian motion
The continuous-time random walk $W_t$: independent Gaussian increments,
$W_t - W_s \sim \mathcal{N}(0, t - s)$, continuous but nowhere differentiable. The
fundamental source of noise.

### Itô calculus
Because $W_t$ has nonzero quadratic variation ($(dW_t)^2 = dt$), ordinary calculus fails
and we get the extra second-order term. **Itô's lemma** — the chain rule for stochastic
processes — for $f(t, X_t)$ with $dX_t = \mu\,dt + \sigma\,dW_t$:
$$
df = \left( \frac{\partial f}{\partial t} + \mu \frac{\partial f}{\partial x}
+ \tfrac{1}{2}\sigma^2 \frac{\partial^2 f}{\partial x^2} \right) dt
+ \sigma \frac{\partial f}{\partial x} \, dW_t.
$$
That $\tfrac{1}{2}\sigma^2 f_{xx}$ term is the whole game — it is why volatility shows up
in option prices and the bridge from an SDE to the Black–Scholes PDE.

### Geometric Brownian motion (the default asset model)
$$
dS_t = \mu S_t \, dt + \sigma S_t \, dW_t
\;\Longrightarrow\;
S_t = S_0 \exp\!\Big( (\mu - \tfrac{1}{2}\sigma^2) t + \sigma W_t \Big),
$$
so prices are lognormal. Apply Itô to $\ln S_t$ to derive the solution — the canonical
first exercise in stochastic calculus.

---

## 6. Information theory (a useful sixth)

Not always taught with the core five, but increasingly central to signal research and ML.

- **Entropy** $H(X) = -\sum p_i \log p_i$ — uncertainty in bits; the irreducible
  surprise in a signal.
- **Mutual information** $I(X; Y) = H(X) - H(X \mid Y)$ — a *nonlinear* measure of
  dependence that catches relationships correlation misses (see §3 caveat).
- **KL divergence** $D_{\mathrm{KL}}(P \,\|\, Q)$ — "distance" between distributions;
  the loss behind maximum-likelihood and many calibration objectives.

> See [`../ai/ml-foundational-concepts.md`](../ai/ml-foundational-concepts.md) for how
> these feed into model training, and Poundstone's *Fortune's Formula* (in
> [`../../books/`](../../books/)) for the Kelly/information-rate connection to betting.

---

## 7. How the pieces compose — a worked path

A concrete chain showing the pillars interlocking, from raw data to a traded position:

1. **Linear algebra** — estimate the covariance matrix $\Sigma$, clean it via SVD /
   eigenvalue shrinkage.
2. **Probability** — model the return vector's distribution; check the normality
   assumption against fat tails.
3. **Optimization** — solve the mean–variance QP for weights $w^\star$ under constraints.
4. **Calculus** — compute sensitivities of $w^\star$ to inputs; hedge the resulting option
   exposures via the Greeks.
5. **Stochastic calculus** — price and risk-manage those options through time under an
   assumed SDE.

Each pillar is a chapter; the job is making them speak to each other.

---

## References & next notes

- **Books in this repo:** Mandelbrot, *The (Mis)behavior of Markets* (why the Gaussian
  assumptions break); Poundstone, *Fortune's Formula* (information theory × betting) —
  both in [`../../books/non-fiction/`](../../books/non-fiction/).
- **Planned notes:** dedicated write-ups on Itô calculus & Black–Scholes, convex
  optimization & KKT duality, and the spectral view of covariance/PCA.
- **Sibling folders:** estimation and time-series live in
  [`../quantitative-analysis/`](../quantitative-analysis/); applications to strategies in
  [`../strategy-development/`](../strategy-development/).

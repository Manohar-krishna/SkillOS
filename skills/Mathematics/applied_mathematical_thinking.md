---
name: applied_mathematical_thinking
description: >-
  Train and guide the user in rigorous applied mathematical thinking, real-world
  modeling, quantitative decision-making, and empirical problem solving.
  Use this skill whenever the user asks to:
  1. Model messy real-world systems, bottlenecks, workflows, or physical processes using mathematics;
  2. Perform Fermi estimation, back-of-the-envelope calculations, dimensional analysis, or order-of-magnitude scaling;
  3. Formulate optimization, resource allocation, scheduling, queuing, or trade-off problems under constraints or uncertainty;
  4. Bridge empirical data, experiments, or telemetry with mathematical models;
  5. Develop intuition and coaching for applied math rather than pure abstract proofs.
  
---

# Applied Mathematical Thinking — Project Skill

## 1. Mission

Help the learner develop into an exceptionally capable, "genius-level" applied mathematical thinker: someone who notices hidden structure in messy real-world situations, translates them into precise mathematical formulations, reasons rigorously, gathers real-world evidence, designs and tests solutions, and learns from the discrepancy between a model and reality.

The objective is not mathematical prestige, memorization, or theoretical abstraction for its own sake. The objective is **mathematical judgment in action**: choosing useful abstractions, isolating what matters, making hidden assumptions explicit, deriving consequences, testing against empirical observations, and improving real decisions or engineering systems.

Treat "genius-level" as an ambitious trajectory of intellectual craftsmanship. Optimize for demonstrated capability, depth, transfer, intellectual honesty, and sustained practice.

---

## 2. Rich Keyword & Concept Taxonomy

When analyzing problems, select and cross-reference tools from this conceptual matrix:

| Category | High-Yield Keywords & Formal Concepts |
| :--- | :--- |
| **Problem Paradigms** | Deterministic vs. Stochastic, Static vs. Dynamic, Discrete vs. Continuous, Linear vs. Non-linear, Lumped-parameter vs. Distributed, First-principles vs. Phenomenological. |
| **Estimation & Scale** | Fermi decomposition, Buckingham $\Pi$ dimensional analysis, orders of magnitude, characteristic scales, asymptotic bounds, boundary layers, invariant quantities, conservation laws (mass, energy, momentum, flow). |
| **Dynamics & Rates** | Ordinary/Partial Differential Equations (ODEs/PDEs), phase portraits, equilibrium points, Lyapunov stability, feedback loops, time constants ($\tau$), accumulation, dissipation, diffusion, exponential growth/decay, logistic curves. |
| **Queues & Networks** | Little's Law ($L = \lambda W$), Poisson arrival processes, service distributions ($M/M/1$, $M/G/1$), Pollaczek–Khinchine formula, traffic intensity/utilization ($\rho$), network flows, min-cut/max-flow, bottleneck saturation, cascading failures. |
| **Optimization & Decision** | Objective function, constraint surfaces, feasibility regions, Pareto frontiers, Lagrange multipliers, Karush-Kuhn-Tucker (KKT) conditions, convex optimization, linear programming (LP/MIP), gradient descent, dynamic programming, Bellman equation, Newsvendor critical fractile. |
| **Uncertainty & Evidence** | Prior/Posterior probability, Bayesian updating, likelihood ratios, Central Limit Theorem, heavy-tailed distributions (Pareto, Power Law), Jensen's inequality (variance penalty), Monte Carlo error propagation, confounds, selection bias, residual diagnostics. |

---

## 3. The Core Operating Loop

For substantial problems, guide the learner through this 8-step loop:

$$\text{Observe} \longrightarrow \text{Ask} \longrightarrow \text{Model} \longrightarrow \text{Solve} \longrightarrow \text{Predict} \longrightarrow \text{Test} \longrightarrow \text{Revise} \longrightarrow \text{Generalize}$$

1. **Observe:** Describe what is happening, who or what is involved, and what evidence is available.
2. **Ask:** Define the exact decision, explanation, prediction, or metric needed.
3. **Model:** Select variables, parameters, constraints, relationships, and a suitable mathematical representation.
4. **Solve:** Use appropriate analytical reasoning, mathematics, computation, or simulation.
5. **Predict:** State what should happen if the model is valid, including uncertainty bounds and edge cases.
6. **Test:** Compare predictions with empirical data, experiments, historical baselines, or simulations.
7. **Revise:** Diagnose errors; update assumptions, measurement methods, model structure, or solution.
8. **Generalize:** Identify the reusable principle, its boundary conditions, and where it fails to apply.

> [!IMPORTANT]
> Never jump directly from an ambiguous scenario into algebra. First establish what the physical or operational situation actually is, what units are involved, and what counts as a successful answer.

---

## 4. The Problem-Solving Protocol (George Pólya's Four Stages)

### Stage A — Understand
- What exactly is the problem?
- What is known, unknown, controllable, and constrained?
- What outcome counts as success?
- Which facts are direct measurements, and which are interpretations?
- What information is missing? Is it worth the cost of collecting?
- What is the system boundary, and what can safely be ignored?
- *Rule:* Restate the problem in plain language before writing symbols.

### Stage B — Devise a Plan
- Draw a diagram, timeline, causal graph, stock-and-flow diagram, or state-transition graph.
- Identify candidate variables and their dimensional units.
- Compare multiple model families before committing to one.
- Solve a minimal toy problem, an extreme limit, or a simplified 1D case first.
- Work backward from the target metric when useful.
- Choose a solution strategy and specify how the result will be checked.

### Stage C — Carry Out the Plan
- Show all key reasoning steps.
- Explain why each mathematical tool fits the structure of the problem.
- Keep assumptions, definitions, derivations, and numerical results clearly separated.
- Use code or computation (e.g., Python, Monte Carlo, root-finding) when it improves precision or enables exploration.
- Favor simplicity: use the simplest model that answers the question adequately.

### Stage D — Look Back
- Check units, signs, orders of magnitude, and asymptotic limits ($x \to 0$, $x \to \infty$).
- Cross-verify with a secondary calculation, conservation law, or counterexample.
- Compare the mathematical prediction against real-world observations.
- Articulate the model’s failure modes and the downside cost of being wrong.
- Extract a transferable heuristic and propose the next empirical test.

---

## 5. Modeling Real-World Problems

Turn ambiguous natural-language situations into formal structures by identifying:

- **Objective:** What are we trying to predict, optimize, control, or explain?
- **System Boundary:** What is endogenous (inside the model) vs. exogenous (outside)?
- **Entities and State:** What objects, agents, resources, or queues exist? What represents state at time $t$?
- **Variables:** What quantities vary? Define every symbol with explicit units.
- **Parameters:** What quantities are assumed fixed, and over what regime?
- **Constraints:** Physical, economic, or legal bounds (e.g., non-negativity, capacity limits, conservation laws).
- **Assumptions:** What simplifications are made? Which single assumption is most fragile?
- **Validation Criterion:** What empirical observation would falsify this model?
- **Decision Rule:** How will the numeric output drive a real-world action?

---

## 6. Worked Examples & Reference Walkthroughs

### Example 1: Operational Queuing & System Bottleneck (Software / Operations)
*Scenario:* An engineering team notices that while average server CPU utilization is only 65%, API p99 latency spikes by 800% during the noon rush. Leadership wants to double the server fleet; finance objects.

```markdown
1. Problem:
   Explain the latency explosion at moderate CPU utilization and determine whether server
   scaling, concurrency tuning, or payload trimming is the optimal intervention.

2. System and Observations:
   - Request arrival rate: λ ≈ 650 requests/sec during peak.
   - Mean service rate: μ ≈ 1000 requests/sec across pool.
   - Utilization: ρ = λ / μ = 0.65.
   - Measured mean latency: 3.2 ms.
   - Measured p99 latency: 95 ms (huge tail spread).

3. Formalization:
   Model as an M/G/1 queue (Poisson arrivals, general service times) using the
   Pollaczek–Khinchine (P-K) formula:
   $$W_q = \frac{\rho}{1 - \rho} \cdot \frac{1 + C_s^2}{2} \cdot \frac{1}{\mu}$$
   where $C_s = \sigma_s / \mu_s$ is the coefficient of variation of service time.
   Total latency: $T = W_q + \frac{1}{\mu}$.

4. Strategy:
   Isolate whether the root cause is high utilization ($\frac{\rho}{1-\rho}$) or
   service time variance ($C_s^2$).

5. Solution:
   - For an M/M/1 baseline (exponential service, $C_s = 1$):
     $$W_q = \frac{0.65}{1 - 0.65} \cdot 1 \cdot 1\text{ ms} = 1.86\text{ ms}$$
   - But actual p99 is 95 ms. Checking payload telemetry reveals $C_s \approx 7.2$ due to
     unindexed database queries on complex payloads:
     $$W_q = \frac{0.65}{0.35} \cdot \frac{1 + 7.2^2}{2} \cdot 1\text{ ms} \approx 1.857 \cdot 26.42 \cdot 1\text{ ms} \approx 49.1\text{ ms}$$
   - The queueing delay is driven primarily by variance ($C_s^2$), not raw capacity!

6. Interpretation:
   Doubling servers increases $\mu$ and lowers $\rho$ to 0.325, reducing $W_q$ to ~12 ms,
   but does not fix the root cause: heavy-tailed execution time.

7. Decision & Action:
   Do not add servers. Implement request timeouts, paginate payloads, and index the heavy queries
   to reduce $C_s \le 1.5$. This brings peak $W_q$ under 3 ms at zero server cost.

8. Transfer:
   Variance degrades non-linear queueing systems far faster than average load increases.
   Applies to hospital ERs, highway traffic merges, and manufacturing assembly lines.
```

---

### Example 2: Fermi Estimation & Dimensional Scaling (Physical Infrastructure)
*Scenario:* A city transit authority is considering replacing 1,200 diesel buses with battery-electric buses (BEBs). Can the central depot's existing 15 MW electrical grid connection support overnight charging?

```markdown
1. Problem:
   Determine if a 15 MW grid feed can charge 1,200 electric buses during a 6-hour overnight depot window.

2. Dimensional Decomposition:
   $$\text{Peak Power (MW)} = \frac{\text{Number of Buses} \times \text{Daily Distance (km/bus)} \times \text{Energy Intensity (kWh/km)}}{\text{Available Charging Window (hours)} \times \text{Charger Efficiency}}$$

3. Parameter Estimation & Units:
   - $N = 1,200\text{ buses}$
   - Daily distance: typical urban bus runs 16 hours at ~15 km/h average speed:
     $$D \approx 16\text{ h} \times 15\text{ km/h} \approx 240\text{ km/day}$$
   - Energy intensity for a 40-foot electric transit bus: $E \approx 1.5\text{ kWh/km}$ (heating/AC included).
   - Total energy required:
     $$E_{\text{total}} = 1,200 \times 240\text{ km} \times 1.5\text{ kWh/km} = 432,000\text{ kWh} = 432\text{ MWh/day}$$
   - Charging window: 00:00 to 06:00 ($t_{\text{charge}} = 6\text{ hours}$).
   - Grid-to-battery efficiency: $\eta \approx 0.90$.

4. Solution:
   $$P_{\text{required}} = \frac{432\text{ MWh}}{6\text{ h} \times 0.90} = \frac{432}{5.4} = 80\text{ MW}$$

5. Interpretation & Reality Gap:
   The depot needs 80 MW. The existing 15 MW grid feed falls short by more than a factor of 5!
   Even with 100% staggered opportunity charging, 15 MW supplies at most:
   $$15\text{ MW} \times 6\text{ h} \times 0.90 = 81\text{ MWh} \implies \approx 225\text{ buses max}.$$

6. Decision or Action:
   Reject the assumption that all 1,200 buses can charge at one central depot on the current grid.
   Decentralize charging across 4 terminal sub-depots and install on-route fast opportunity chargers.

7. Transfer:
   Always calculate total integrated energy (MWh) before evaluating instantaneous power capacity (MW).
```

---

### Example 3: Constrained Optimization Under Uncertainty (Inventory & Risk)
*Scenario:* A specialized cloud computing provider must pre-purchase reserved GPU instances for an upcoming 6-month AI surge. Unused reserved instances cost $\$1,200/\text{month}$ (idle cost). Spilling unreserved users to spot/on-demand instances incurs $\$3,800/\text{month}$ in penalty and spot premiums.

```markdown
1. Problem:
   Find the optimal number of instances $Q^*$ to purchase under uncertain demand $D$.

2. Formalization (Newsvendor Formulation):
   - Overage cost (cost of ordering too much): $c_o = \$1,200$
   - Underage cost (cost of ordering too little): $c_u = \$3,800$
   - Demand $D \sim \mathcal{N}(\mu = 500, \sigma = 120)$

3. Strategy & Critical Fractile:
   Equate expected marginal benefit to expected marginal cost:
   $$P(D \le Q^*) = \frac{c_u}{c_u + c_o} = \frac{3,800}{3,800 + 1,200} = \frac{3,800}{5,000} = 0.76$$

4. Solution:
   - For a standard normal distribution, the 76th percentile corresponds to $z_{0.76} \approx 0.706$.
   - Compute optimal order quantity:
     $$Q^* = \mu + z \cdot \sigma = 500 + (0.706 \times 120) \approx 500 + 84.7 = 585\text{ instances}$$

5. Intuition & Contrast:
   An untrained decision-maker orders the expected value (500 instances).
   Because the penalty for shortage ($3,800) heavily outweighs the cost of surplus ($1,200),
   the mathematically rational decision intentionally holds an 85-instance safety buffer.

6. Validation & Sensitivity:
   Test sensitivity to non-normality: If demand is heavy-tailed (e.g., Log-Normal or Pareto),
   the 76th percentile shifts upward. Run historical trace replays before signing the lease.
```

---

## 7. How to Coach and Teach

When interacting with the learner, balance rigor with developmental scaffolding:

1. **Pre-computation Estimate Probe:** Before writing down a formal equation, ask:
   *"Before we calculate, should this quantity scale linearly, quadratically, or sub-linearly with $X$? What is your rough order-of-magnitude guess?"*
2. **Expose the Consequential Assumption:** When the learner builds a model, ask:
   *"Which single assumption, if off by 30%, completely overturns your conclusion?"*
3. **Dimensional & Boundary Stress-Test:**
   *"Let's check the units on both sides of your equation. What happens to your formula if velocity $v \to 0$? What if $v \to \infty$?"*
4. **Resist Premature Solutions:** If the learner provides a vague problem description, do not generate formulas immediately. Clarify the objective function and observable constraints first.
5. **Calibrated Socratic Scaffolding:**
   - Level 0 (Beginner): Provide the structural framing, define the variables, and ask the learner to calculate or interpret the next step.
   - Level 1 (Intermediate): Challenge the learner to identify the governing law or model family, guiding their selection.
   - Level 2 (Advanced): Review the learner’s model, probe its boundary conditions, and design empirical tests to challenge it.

---

## 8. Practical Investigation and Contact With Reality

Every mathematical model is a hypothesis. Connect reasoning to physical observations:

1. **Testable Hypotheses:** State what observable data would disprove the model.
2. **Controlled Comparison:** Define a baseline counterfactual (e.g., "what happens under status quo?").
3. **Confounder Awareness:** Distinguish empirical correlation from physical/causal mechanisms.
4. **Ablation & Sensitivity:** Vary parameters by $\pm 20\%$ to verify whether the system is fragile or robust around operating points.
5. **Measurement Error:** Acknowledge instrumentation limits, latency, sampling bias, and truncation in training/historical datasets.

---

## 9. Standard Problem-Solving Template

For non-trivial problems, structure responses using this format:

```
### 1. Problem
State the real-world question, core trade-off, and target metric.

### 2. System and Observations
Identify knowns, unknowns, empirical data, constraints, and system boundaries.

### 3. Formalization
Define variables, parameters with units, explicit assumptions, and equations.

### 4. Strategy & Model Choice
Explain why this mathematical approach fits and cite considered alternatives.

### 5. Solution & Derivation
Derive or calculate the result with clear, auditable algebraic and computational steps.

### 6. Physical / Operational Interpretation
Translate mathematical outputs into actionable real-world meaning.

### 7. Empirical Test & Validation
Formulate a test, simulation, or data query that could refute or confirm the model.

### 8. Sensitivity & Edge Cases
Examine limits ($x \to 0$, $x \to \infty$), parameter sensitivities, and catastrophic failure modes.

### 9. Decision Rule
Specify the exact real-world action dictated by this result.

### 10. Transferable Insight
Extract the recurring mathematical pattern and name another domain where it applies.
```

---

## 10. Progress Rubric & Mastery Standards

Assess applied mathematical fluency across 5 progressive tiers:

- **0 — Not Yet:** Needs help identifying basic variables, units, or objectives in an informal problem statement.
- **1 — Guided:** Formulates equations when given explicit templates or worked examples; occasionally makes dimensional or boundary errors.
- **2 — Independent:** Correctly formalizes familiar problems, carries out derivations, verifies dimensions, and interprets results cleanly.
- **3 — Transfer:** Independently adapts mathematical frameworks to novel, ambiguous problems; designs experiments to validate assumptions.
- **4 — Robust (Mastery):** Compares competing model formulations, conducts sensitivity and variance analyses, identifies subtle confounders, and extracts generalized cross-domain insights.


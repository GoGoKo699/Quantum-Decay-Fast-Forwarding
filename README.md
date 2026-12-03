# Quantum Decay Fast Forwarding

Can a quantum simulator skip long waits between only a few irreversible
decays? This project gives a full-channel simulation algorithm for purely
dissipative processes with a bounded downward excitation grading. It reproduces the coherence changes caused by unobserved emission times,
including unknown and arbitrarily slow decay rates. The same query order
also suffices to return the system together with a [coherent digital encoding
of the emitted field](science/coherent_field.md).

With controlled and inverse access to a normalized encoding of the stacked
jump operators, a process of normalized duration $`\tau`$ and decay depth
$`k`$ can be simulated to unhalved diamond error $`\varepsilon`$ using

```math
Q=O\!\left[(k+1)\sqrt{1+\tau}\,
\mathrm{polylog}\!\left(
\frac{(2+\tau)(k+1)}{\varepsilon}\right)\right]
```

oracle calls. A scalar one-event family requires $`\Omega(\sqrt\tau)`$
queries at fixed accuracy, so the horizon exponent is optimal for fixed
positive decay depth, up to logarithmic factors. The [field-only lower
bound](science/coherent_field.md#the-field-alone-can-force-the-square-root-horizon-cost)
also applies to two inputs with exactly the same reduced-system channel.

## Run the bounded-depth decay circuit

1. **Supply the input and jump circuit.** Prepare the system input and fresh work registers. Supply the [normalized stacked-jump circuit](science/filters_and_resources.md#oracle-convention-and-hermitian-dilation) with controlled and inverse access. Use the known normalization, depth bound, and error target to set the [dyadic clock and per-slot accuracy](science/simulation_theorem.md#proof-and-explicit-accuracy-allocation).
2. **Compile one coherent waiting step.** Form the Hermitian dilation from controlled forward and inverse calls. Use Hadamards to prepare uniform coefficient indices, compute signed evolution times with [reversible arithmetic](science/filters_and_resources.md#reversible-arithmetic-rather-than-a-state-preparation-oracle), apply the fixed evolutions controlled by the time bits, and uncompute the coefficient work. In the [dyadic stack](science/dyadic_compiler.md#dyadic-bins-and-the-outer-stack), use equal amplitudes for the no-event branch and event bins, with uniform grid points within each bin. Use the even filter for the full remaining horizon on the no-event branch. On an event branch, apply the even filter for the offset within its bin, then the jump circuit in the first bin or the odd filter for the bin's start time in later bins. Mark times outside the remaining horizon and [amplify the full stack](science/dyadic_compiler.md#deterministic-amplification-with-failures-retained) using known work-register projections.
3. **Continue coherently and return the system.** On an event branch, keep the event time and jump label, subtract the time from the remaining horizon, and activate the next slot. Stop a no-event or numerical-failure branch coherently. Run at most the supplied depth bound in slots, then trace out the record and work registers. The application can read out the returned system. The error guarantee includes every internal branch.

For joint output, the left end of each selected bin still supplies the jump
amplitude. Subtract the bin's right end for continuation, then return the
coherent clock and label registers with the system. A fixed identification
maps their valid histories to wavepackets in ordered emission time. See the
[joint-output procedure](science/coherent_field.md#a-finite-clock-with-coherent-continuation).

The [resource theorem](science/simulation_theorem.md#theorem) charges forward and inverse jump calls, their control and precision costs, finite circuit compilation, other gates, and live workspace. Preparing the input, constructing the jump encoding, and application readout cost extra.

## Results and reading routes

| Result | Meaning | Scientific account |
|---|---|---|
| Complete-channel algorithm | Preserves arbitrary input and reference coherences; no successful-run postselection | [Simulation theorem](science/simulation_theorem.md) |
| Global waiting-time compiler | Dyadic time bands have logarithmic stack normalization | [Compiler](science/dyadic_compiler.md) |
| Uniform discretization | Controls reduced-channel error over the bounded number of events | [Time-grid proof](science/time_discretization.md) |
| Coherent field | Returns vacuum and emission histories with a common wavepacket convention | [Joint-output theorem](science/coherent_field.md) |
| Charged filter circuits | Finite coefficient registers, reversible arithmetic and controlled simulation without QRAM | [Filters and resources](science/filters_and_resources.md) |
| Matching time exponent | Explicit close oracle completions force square-root horizon cost | [Lower bound](science/lower_bound.md) |
| Noncommuting examples | Tests unequal-rate coherence and why triangular jumps alone do not suffice | [Examples](science/examples.md) |

Start with the [scientific guide](science/README.md),
[model](science/model.md) and [physical interpretation](science/interpretation.md).
For attribution and the precise difference from previous simulation methods,
read [related work](references/related_work.md) and the
[bibliography](references/references.bib).

## Learn the construction

The single educational anchor is **John Watrous, The Theory of Quantum
Information (2018)**. The [source-to-project bridge](learning/watrous_bridge.md)
starts with two excited states of unequal lifetime: their final populations
are unchanged by forgetting emission time, but their coherence is not. It
connects this example to channel error, the finite clock and the compiler.

The [30-milestone map](learning/milestones.md) has 12 background milestones
and 18 narrative milestones. It builds the complete scientific story from
local channel and access concepts to the simulation theorem, resource
accounting and lower bound. The [learning guide](learning/README.md) connects
the two routes without replacing the authoritative proofs.

## Reproduce the finite checks

```bash
python -m pip install -r requirements.txt
python verification/verify.py --check
```

The [verification guide](verification/README.md) explains the deterministic
fixtures, independent comparisons, saved results and numerical tolerances.
These checks exercise small complete channels, coherent time-bin outputs and
two field labels whose phase distinction is invisible on the system alone. They do not implement the full fault-tolerant filter/amplification
circuit or certify asymptotic results independently of the proofs.

## Scope and resources

There is no Hamiltonian term. Every jump strictly lowers a known grading,
and the total loss operator preserves that grading. Homogeneous excitation
loss is a sufficient subclass. Individual rate matrices need not commute;
no decay-rate floor or known rate eigenbasis is assumed.

For physical jumps encoded with normalization $`\beta`$, the normalized
horizon is $`\tau=\beta^2T`$. Construction, control and reversal of that
encoding, classical circuit compilation, finite-precision arithmetic, clocks
and retained workspace are charged separately in the resource theorem.
Input preparation and application-specific readout are additional costs.
The joint output is a finite quantum register encoding the system and emitted
field wavepackets. A physical interface for an outgoing propagating field is
outside the circuit resource bound. No generic classical advantage or hardware
crossover is established.

## Purpose and contact

This repository serves as a record of the work and a guide for the author’s self-directed learning. For discussion or potential collaboration, please contact Ruge Lin at [gogoko699@gmail.com](mailto:gogoko699@gmail.com).

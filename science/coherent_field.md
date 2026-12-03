# Fast-forwarding the system and emitted field

The [graded decay model](model.md) specifies a stack of jump operators with a
fixed, coherent label basis. Those labels and the waiting times determine an
emitted field. Returning that field makes interference between labels and
between different temporal wavepackets observable. This result gives a finite
digital output for the joint system and field at the same square-root horizon
query order as the reduced-system algorithm.

## Joint output and theorem

Use the [same access model](model.md#2-coherent-input-access), with zero
Hamiltonian, total rate $`A=L^\dagger L\le I`$, and strict grade lowering up to
depth $`k`$. Put $`E_v=e^{-vA/2}`$. The field is the orthogonal sum of the
vacuum and ordered emission sectors. A history of $`j`$ events has labels
$`\boldsymbol a=(a_1,\ldots,a_j)`$ and waiting intervals
$`\boldsymbol s=(s_1,\ldots,s_j)`$ with nonnegative coordinates and
$`|\boldsymbol s|_1\le u`$. Its output amplitude is

```math
V_u(\boldsymbol a,\boldsymbol s)
=E_{u-|\boldsymbol s|_1}
 J_{a_j}E_{s_j}\cdots J_{a_1}E_{s_1}.
```

Vacuum amplitude is $`E_u`$. Interpret the amplitudes as square-integrable
functions with Lebesgue measure in the waiting coordinates and counting
measure in the labels. Changing coordinates to ordered emission times
$`t_i=\sum_{h=1}^i s_h`$ has determinant one. The field convention uses
ordered times, so there is no additional factorial in the norm. Zero
extension puts every horizon in the same field space. The normalization of
the [first-event isometry](time_discretization.md#model-and-exact-first-event-map)
and the finite event budget imply $`V_u^\dagger V_u=I`$. Tracing out the
field gives the physical reduced channel.

**Theorem.** For normalized horizon $`\tau\ge0`$ and
$`0\lt\varepsilon\lt1/4`$, there is a finite trace-preserving circuit
returning the system and a digital field record. A fixed isometric
identification of valid digital records with time-bin wavepackets gives
unhalved diamond error at most $`\varepsilon`$ to the joint channel
$`\rho\mapsto V_\tau\rho V_\tau^\dagger`$. Reporting a numerical failure
uses an orthogonal output sector, included in this error guarantee.
The number of controlled forward or inverse jump-encoding calls is

```math
O\!\left[(k+1)\sqrt{1+\tau}\;
\mathrm{polylog}\!\left(\frac{(2+\tau)(k+1)}{\varepsilon}\right)\right].
```

The error includes arbitrary reference entanglement and the coherence between
different event histories. The identification depends only on the clock
parameters, the label convention and the depth bound. The physical resources
are a finite circuit and a digital field output, with the embedding providing
its continuum interpretation. Delivering a propagating field, or processing
it during the physical emission interval, would require an additional
interface.

## Continuity of the coherent trajectory

Compare $`V_{u+\Delta}`$ with $`V_u`$ on the same field space. In the sector
whose last event occurs by $`u`$, the longer-horizon amplitude is
$`(E_\Delta\otimes I)V_u`$. This includes vacuum. All histories with an event
after $`u`$ form an orthogonal sector. By the two isometry identities,
the squared-norm operator of that new sector is
$`V_u^\dagger[(I-E_\Delta^2)\otimes I]V_u`$. Adding the old-sector squared
difference gives

```math
\begin{aligned}
(V_{u+\Delta}-V_u)^\dagger(V_{u+\Delta}-V_u)
 &=V_u^\dagger[2(I-E_\Delta)\otimes I]V_u,\\
\|V_{u+\Delta}-V_u\|&\le\sqrt{\Delta}.
\end{aligned}
```

Here $`2(1-e^{-\Delta a/2})\le\Delta`$ for
$`0\le a\le1`$. The estimate controls the specific label-resolved
isometries in a common field space. Tracing out the record would discard
the new-sector amplitude on which this estimate depends.

## A finite clock with coherent continuation

Choose a dyadic mesh $`0\lt\delta\le1`$. At a grid horizon
$`u=m\delta`$, apply the existing polar isometry
$`P_\delta(u)`$. It places the event matrix proportional to
$`J_aE_{r\delta}`$ in bin $`[r\delta,(r+1)\delta)`$ and retains the event
label. For a selected bin, subtract its **right endpoint**
$`(r+1)\delta`$ from the remaining horizon before the next slot.
The time-grid sample in the jump amplitude stays at the left endpoint.
The right endpoint keeps all encoded histories within the physical time
interval. The left endpoint keeps the existing filter and normalization.

For a digital history $(\boldsymbol a,\boldsymbol r)$ of length $`j`$, use
the normalized constant wavepacket on the rectangular waiting-time box

```math
\prod_{i=1}^{j}[r_i\delta,(r_i+1)\delta).
```

Right-endpoint subtraction ensures
$`\sum_i(r_i+1)\delta\le u`$. Boxes are orthogonal within each
label and count sector, and unused slots carry fixed blank values. No
tag dependent on the unknown jump operators enters the embedding.
One can retain the validity flag and map all other finite failure or
workspace states into extra orthogonal sectors.

For the discretization error, first use the actual coherent
continuation $`V_{u-s}`$ in the direct integral over the first waiting time
$`s`$. Replacing the first-event isometry by embedded
$`P_\delta(u)`$ costs at most $`\delta`$ in operator norm by the
[uniform wavepacket bound](time_discretization.md#uniform-wavepacket-comparison).
Within each bin, replace the exact continuation by
$`V_{u-(r+1)\delta}`$. Its operator error is at most $`\sqrt{\delta}`$
pointwise. The integral of the squared first-event amplitudes summed
over bins and labels is at most one on any unit input by polar
normalization. Integrating the squared error therefore costs at most
$`\delta`$ in squared norm across the entire event sector. This argument
keeps the first-event register quantum and also applies when the input
carries an untouched reference.

On input grades at most $`q`$, the ideal jump reduces the grade to at
most $`q-1`$. The same direct-integral argument lets the remaining
controlled continuations be replaced with their ideal grid versions at
the worst lower-grade isometry error. The grade-zero case has only
vacuum. With $`D_q`$ the worst isometry error over grid horizons on
grades at most $`q`$,

```math
D_0=0,\qquad D_q\le D_{q-1}+\delta+\sqrt{\delta}.
```

Round the input horizon down to $`u=\delta\lfloor\tau/\delta\rfloor`$;
continuity adds at most $`\sqrt{\delta}`$ in operator norm and every box
fits in the requested horizon. Apply the [dyadic compiler](dyadic_compiler.md#first-event-compilation-theorem)
with initialized-workspace isometry error $`\eta`$ per slot.
Its bound is uniform over the coherent horizon register. Previously
stored labels and clocks stay coherent. A reversible flag stops
numerical failures, which stay in the complete output until tracing
only disposable workspace. Uncomputing known valid-branch arithmetic
leaves that workspace in a common blank state. A hybrid on the complete
isometries adds at most $`k\eta`$, irrespective of the grading behavior
on numerical failures. The unhalved diamond error is at most

```math
2\left[k(\delta+\sqrt{\delta})+\sqrt{\delta}+k\eta\right].
```

For example, take $`\sqrt{\delta}\le\varepsilon/[8(k+1)]`$ with a dyadic
mesh within a factor of two of the squared bound, and choose
$`\eta=\varepsilon/[8(k+1)]`$. The inequality above is then at most
$`\varepsilon`$. If $`k=0`$ or $`\tau=0`$, return the input with vacuum.
The compiler's logarithmic precision factors absorb the squared mesh.
Reversible right-endpoint subtraction and output encoding have the same
gate and live-register orders as the [reduced theorem](simulation_theorem.md#theorem).
Each output slot uses $`O(\log((2+\tau)(k+1)/\varepsilon)+\log(m_L+1))`$
bits for the clock, event flag and one of $`m_L`$ jump labels. This output
storage is included in the live-register bound.

## The field alone can force the square-root horizon cost

Take a two-level system with excited state $`|e\rangle`$ and ground state
$`|g\rangle`$. For $`\tau\ge1`$, let $`\lambda=\tau^{-1/2}`$ and
supply the alternatives

```math
L_{\pm}=\lambda\,|\pm\rangle_{\rm label}\otimes
|g\rangle\langle e|,\qquad
|\pm\rangle=(|0\rangle\pm|1\rangle)/\sqrt{2}.
```

They have the same total rate and the same reduced channel, since
the two jump maps differ only by an unobserved label phase in that
channel. On input $`|e\rangle`$, they have a common vacuum probability
$`e^{-1}`$ and a common one-event time wavepacket. The event label
states are orthogonal. A field measurement can distinguish them on the
event sector, giving field-only unhalved trace distance
$`2(1-e^{-1})`$. Thus a simulator at fixed error below $`1/4`$
still separates the cases by a constant.

For completeness, for a rectangular contraction $`L`$ from input to
output, the Julia unitary from input plus output to output plus input has
blocks $`L,\sqrt{I-LL^\dagger},\sqrt{I-L^\dagger L},-L^\dagger`$.
Use the same signal embeddings and padding in both alternatives.
The off-diagonal defect on input is common. The defect on output differs
by a term proportional to $`1-\sqrt{1-\lambda^2}\le\lambda`$
times the difference of two rank-one projections. The jump blocks
differ by $`\sqrt2\lambda`$ in norm. Consequently the completions,
their inverses and their controlled forms differ by
$`O(\tau^{-1/2})`$. The usual [oracle hybrid](lower_bound.md#hybrid-argument-and-accuracy-convention)
forces $`\Omega(\sqrt\tau)`$ queries already at depth one. The supplied
label convention is operational: it fixes the measurement basis for
the interference experiment. A reduced channel alone supplies no such
label information.

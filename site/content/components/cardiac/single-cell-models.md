---
title: "Single-cell action potential models"
description: "Cardiac cell (action potential) models in Chaste, CellML import, and the ODE solvers available for them"
draft: false
images: []
toc: true
layout: "single"
---

Every cardiac simulation in Chaste, from a single isolated myocyte to a whole
heart, is built on a model of the electrical activity of a single cardiac cell.
These _cardiac cell models_ (also called _ionic models_ or _action potential
models_) are systems of ordinary differential equations (ODEs). In a tissue
simulation a copy of the model is placed at every node of the mesh, where it
describes the membrane behaviour of the tissue at that point of the continuum
rather than of an individual cell -- so on the tissue pages we refer to them as
_action potential models_. The models at neighbouring nodes are coupled together
by the [monodomain](/components/cardiac/monodomain/) or
[bidomain](/components/cardiac/bidomain/) equations.

## Equations

A cardiac cell model describes the transmembrane potential $V$ (the
intracellular minus the extracellular potential) together with a vector
$\mathbf{u}$ of other state variables, such as ion channel gating variables,
ionic concentrations and the states of Markov models of channels.
The cell membrane is treated as a capacitor in parallel with a set of ionic
currents, so that

<div>
$$
C_m \frac{\mathrm{d}V}{\mathrm{d}t} = -\left( I_{\text{ion}}(V, \mathbf{u}) + I_{\text{stim}}(t) \right),
\qquad
I_{\text{ion}}(V, \mathbf{u}) = \sum_{k} I_k(V, \mathbf{u}),
$$
$$
\frac{\mathrm{d}\mathbf{u}}{\mathrm{d}t} = \mathbf{f}(V, \mathbf{u}),
$$
</div>

where

- $C_m$ is the membrane capacitance per unit area,
- $I_{\text{ion}}$ is the total ionic current per unit area of membrane, the sum
  of the individual currents $I_k$ (for example the fast sodium current, the
  L-type calcium current, the rapid and slow delayed rectifier potassium
  currents, pumps and exchangers, ...),
- $I_{\text{stim}}$ is an applied stimulus current, and
- $\mathbf{f}$ describes the dynamics of the other state variables, for example
  Hodgkin-Huxley-style gating equations of the form $\mathrm{d}m/\mathrm{d}t =
  (m_\infty(V) - m)/\tau_m(V)$, or ionic concentration balance equations.

Chaste follows the usual sign convention that outward currents are positive, so
a _negative_ stimulus current depolarises the cell.

### Units

Internally, Chaste uses the following units for cell models:

| Quantity | Units |
|---|---|
| time $t$ | ms |
| voltage $V$ | mV |
| membrane capacitance $C_m$ | µF/cm² |
| ionic current $I_{\text{ion}}$ | µA/cm² |
| stimulus current $I_{\text{stim}}$ (single cell) | µA/cm² |
| stimulus current $I_{\text{stim}}$ (in a tissue simulation) | µA/cm³ |

Cell models written in other units (for example, currents normalised
by cell capacitance in A/F, or currents in nA for a whole cell) are converted
automatically to these units when they are imported from CellML (see below), as
long as the model is annotated with enough information to do so.

## Which cell models are available?

### Any model written in CellML

The main route for getting a cell model into Chaste is to import it
from [CellML](https://www.cellml.org/), an XML-based language for describing
mathematical models. Many published cardiac cell models are
available in CellML form, for example from the [Physiome Model
Repository](https://models.physiomeproject.org/) or the curated set used by
[ApPredict and the Cardiac Electrophysiology Web
Lab](https://github.com/Chaste/cellml).

CellML files are converted into C++ classes by
[chaste_codegen](https://github.com/ModellingWebLab/chaste-codegen), which
is run automatically by the Chaste build system on any `.cellml` file placed
in a `src` folder of Chaste or of a user project. The code generator:

- identifies the key variables (membrane voltage, capacitance, stimulus current,
  cytosolic calcium, and so on) using metadata annotations with a set of
  [standardised
  names](/docs/user-guides/code-generation-from-cellml/#standardised-names);
- converts units to those listed above;
- removes the model's own hard-coded stimulus so that Chaste can apply its own
  stimulus (single-cell stimulus parameters in the CellML file can be used as a
  default `RegularStimulus`);
- generates `Get`/`Set` methods for annotated parameters (for example maximal
  channel conductances, which is how drug block is applied), and optionally for
  derived quantities; and
- can generate several different flavours of C++ class from the same model,
  depending on how the ODEs are to be solved (see [ODE
  solvers](#ode-solvers-for-cell-models) below).

Models can also be converted at run-time into shared libraries and loaded
dynamically (`CellMLToSharedLibraryConverter`, `DynamicCellModelLoader`), which
is how the [cardiac
executable](/docs/user-tutorials/cardiac-executable/usingcellmlfiles/) can use a
CellML file named in its XML parameters file, without recompiling Chaste.

For full details of annotating and converting CellML files, see the user guide on
[Code Generation From CellML](/docs/user-guides/code-generation-from-cellml/).

### Models distributed with Chaste

The following cell models are included in the Chaste source tree
(`heart/src/odes/cellml`) for use from C++. Only a subset is exposed as
[hard-coded executable options, with their own XML identifiers](/docs/user-tutorials/cardiac-executable/hardcodedcellmodels/);
other models can be loaded from CellML files.

| CellML file | Model |
|---|---|
| `HodgkinHuxley1952` | Hodgkin & Huxley (1952) squid giant axon |
| `DiFrancescoNoble1985` | DiFrancesco & Noble (1985) Purkinje fibre |
| `LuoRudy1991` | Luo & Rudy (1991) guinea-pig ventricular myocyte (phase I) |
| `NobleVargheseKohlNoble1998a` | Noble, Varghese, Kohl & Noble (1998) guinea-pig ventricular myocyte |
| `FaberRudy2000` | Faber & Rudy (2000) guinea-pig ventricular myocyte |
| `FoxModel2002` | Fox, McHarg & Gilmour (2002) canine ventricular myocyte |
| `Shannon2004` | Shannon et al. (2004) rabbit ventricular myocyte |
| `TenTusscher2006Epi` | ten Tusscher & Panfilov (2006) human ventricular (epicardial) myocyte |
| `Mahajan2008` | Mahajan et al. (2008) rabbit ventricular myocyte |
| `Maleckar2008` | Maleckar et al. (2008) human atrial myocyte |

Chaste also contains a few hand-written models in `heart/src/odes/ionicmodels`,
including the phenomenological FitzHugh-Nagumo (1961) model, a version of the
Noble et al. (1998) model with a stretch-activated channel (used in
[electromechanics](/components/cardiac/electromechanics/) simulations), and a
"fake" cell that is placed at nodes in a
[bath](/components/cardiac/bidomain-with-bath/) and carries no ionic current.

### Writing your own

Any class that inherits from `AbstractCardiacCell` (or `AbstractCvodeCell`)
and implements `EvaluateYDerivatives()` and `GetIIonic()` can be used as a cell
model, both on its own and in tissue simulations. In practice it is almost
always easier and safer to write the model in CellML (or convert it from
another format, for example with [Myokit](https://myokit.org/)) and let the
code generator write the C++.

## Stimulus protocols

The stimulus current $I_{\text{stim}}(t)$ is provided by a stimulus object
(subclasses of `AbstractStimulusFunction`), including:

- `SimpleStimulus` -- a single square pulse of given magnitude, duration and
  start time;
- `RegularStimulus` -- a train of square pulses with a fixed period (and
  optionally a stop time);
- `RegularStimulusZeroNetCharge` -- a biphasic version of the above;
- `S1S2Stimulus` and `SteadyStateRestitutionStimulus` -- protocols for measuring
  restitution;
- `MultiStimulus` -- a combination of any of the above;
- `PeriodicPiecewiseLinearStimulus` -- an arbitrary periodic waveform; and
- `ZeroStimulus` -- no stimulus.

## ODE solvers for cell models

Cell model ODEs are typically stiff, and the choice of ODE solver
has a large effect on both speed and accuracy. Chaste offers the following
options, most of which correspond to a different flavour of class generated by
`chaste_codegen` from the same CellML file:

| Approach | Class / codegen option | Notes |
|---|---|---|
| Explicit one-step methods with a fixed timestep | `AbstractCardiacCell` (`--normal`), solved with `EulerIvpOdeSolver` (forward Euler, the default), `HeunIvpOdeSolver`, `RungeKutta2IvpOdeSolver` or `RungeKutta4IvpOdeSolver` | Simple; may need very small timesteps for stability. |
| Backward Euler | `AbstractBackwardEulerCardiacCell` (`--backward-euler`) | Exploits the structure of the equations: gating variables are updated analytically and the remaining nonlinear equations are solved with Newton's method, allowing much larger timesteps. |
| Rush-Larsen | `AbstractRushLarsenCardiacCell` (`--rush-larsen`) | Gating variables are updated exactly (exponential integrator), other variables with forward Euler. |
| Generalised Rush-Larsen | `AbstractGeneralizedRushLarsenCardiacCell` (`--grl1`, `--grl2`) | First- and second-order generalised Rush-Larsen methods, which use the (linearised) exponential update for every variable. |
| Adaptive implicit (CVODE) | `AbstractCvodeCell` (`--cvode`, optionally `--use-analytic-jacobian`) | Variable-order, variable-step BDF methods from [SUNDIALS](https://computing.llnl.gov/projects/sundials) CVODE, with error control set by relative and absolute tolerances. Recommended for accurate single-cell work. |
| CVODE with data clamp | `AbstractCvodeCellWithDataClamp` (`--cvode-data-clamp`) | As above, but the voltage can be clamped to experimental data. |

Any of these can be combined with the `--opt` option, which generates an
optimised version of the class that uses lookup tables for expensive
voltage-dependent functions and partially evaluates constant expressions.

In tissue simulations the cell models are solved at every node over
each PDE timestep, either with a fixed ODE timestep (which must divide the PDE
timestep) or, for CVODE cells, adaptively. See [Numerical
methods](/components/cardiac/numerical-methods/) for how the cell model ODEs are
coupled to the tissue PDEs.

## Single-cell simulation tools

As well as being building blocks for tissue simulations, cell models
can be simulated on their own:

- `Compute()` integrates the model over a time interval and returns an
  `OdeSolution` containing the state-variable time courses.
  `SolveAndUpdateState()` advances the model's internal state without returning
  a solution trace.
- `SteadyStateRunner` paces a model with a regular stimulus until it reaches a
  periodic steady state (limit cycle).
- `CellProperties` analyses a voltage trace to compute action potential
  properties: action potential duration (APD) at any percentage
  repolarisation, maximum upstroke velocity, peak voltage, resting potential,
  cycle length, and so on.
- Parameters annotated in the CellML file (for example maximal conductances)
  can be read and changed at run-time with `GetParameter()` / `SetParameter()`,
  which is how ion channel block by drugs is usually modelled, using
  conductance scaling factors.

The [ApPredict](https://github.com/Chaste/ApPredict) project builds on these
tools to predict drug effects on the action potential.

## Tutorials and further reading

- [Single cell simulation](/docs/user-tutorials/singlecellsimulation/) --
  running a CellML-derived model with CVODE, pacing it to steady state with
  `SteadyStateRunner`, and computing the APD with `CellProperties`.
- [Solving ODEs](/docs/user-tutorials/solvingodes/) -- Chaste's general ODE
  solving functionality.
- [Code generation from CellML](/docs/user-guides/code-generation-from-cellml/)
  -- how CellML models are annotated and converted to C++.
- [Using CellML files with the cardiac
  executable](/docs/user-tutorials/cardiac-executable/usingcellmlfiles/).

### References

- Cooper J, Spiteri RJ, Mirams GR (2015). Cellular cardiac electrophysiology
  modeling with Chaste and CellML. _Frontiers in Physiology_ 5:511.
  [doi:10.3389/fphys.2014.00511](https://doi.org/10.3389/fphys.2014.00511)
- Mirams GR et al. (2013). Chaste: an open source C++ library for computational
  physiology and biology. _PLoS Computational Biology_ 9(3):e1002970.
  [doi:10.1371/journal.pcbi.1002970](https://doi.org/10.1371/journal.pcbi.1002970)
- Marsh ME, Ziaratgahi ST, Spiteri RJ (2012). The secrets to the success of the
  Rush-Larsen method and its generalizations. _IEEE Transactions on Biomedical
  Engineering_ 59(9):2506--2515.
  [doi:10.1109/TBME.2012.2205575](https://doi.org/10.1109/TBME.2012.2205575)


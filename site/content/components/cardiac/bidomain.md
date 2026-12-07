---
title: "Bidomain model"
description: "The bidomain equations for cardiac tissue electrophysiology"
draft: false
images: []
toc: true
layout: "single"
---

The bidomain model is the standard continuum model of cardiac tissue
electrophysiology. It treats the tissue as two interpenetrating continua -- the
intracellular space (the inside of the myocytes, connected through gap
junctions) and the extracellular space -- that are both present at every point
and are coupled through the cell membrane. Unlike the
[monodomain model](/components/cardiac/monodomain/), it computes the
extracellular potential as well as the transmembrane potential, and allows the
two spaces to have different (unequal) anisotropies.

For tissue surrounded by a conducting fluid or torso, and to apply
extracellular stimuli through electrodes, see
[bidomain with bath](/components/cardiac/bidomain-with-bath/).

## Equations

Let $\phi_i$ and $\phi_e$ be the intracellular and extracellular potentials,
and $V = \phi_i - \phi_e$ the transmembrane potential. Conservation of current
in each domain, with the current leaving the intracellular space equal to the
current entering the extracellular space through the membrane, gives

<div>
$$
\nabla \cdot \left( \boldsymbol{\sigma}_i \nabla \phi_i \right) = \chi I_m + I_{\text{stim}},
\qquad
\nabla \cdot \left( \boldsymbol{\sigma}_e \nabla \phi_e \right) = -\chi I_m,
\qquad
I_m = C_m \frac{\partial V}{\partial t} + I_{\text{ion}}(V, \mathbf{u}),
$$
</div>

where $\boldsymbol{\sigma}_i$ and $\boldsymbol{\sigma}_e$ are the
intracellular and extracellular conductivity tensors, $I_m$ the transmembrane
current per unit area of membrane, and the other symbols are as for the
[monodomain model](/components/cardiac/monodomain/). Chaste solves for $V$ and
$\phi_e$, writing the equations in the form

<div>
$$
\chi \left( C_m \frac{\partial V}{\partial t} + I_{\text{ion}}(V, \mathbf{u}) \right)
= \nabla \cdot \left( \boldsymbol{\sigma}_i \nabla (V + \phi_e) \right) - I_{\text{stim}},
$$
$$
0 = \nabla \cdot \left( \boldsymbol{\sigma}_i \nabla V \right) + \nabla \cdot \left( (\boldsymbol{\sigma}_i + \boldsymbol{\sigma}_e) \nabla \phi_e \right),
$$
$$
\frac{\partial \mathbf{u}}{\partial t} = \mathbf{f}(V, \mathbf{u}).
$$
</div>

The first equation is parabolic and the second elliptic; the two are coupled to
each other and, through $I_{\text{ion}}$, to the [action potential
model](/components/cardiac/single-cell-models/) ODEs at every point.
$I_{\text{stim}}$ is an intracellular stimulus current per unit volume (µA/cm³),
defined at each node by the cell factory as in the monodomain case (negative
values depolarise).

### Boundary conditions

For tissue that is not surrounded by a bath, the tissue boundary is assumed
to be insulated, so no current leaves either domain:

<div>
$$
\mathbf{n} \cdot \left( \boldsymbol{\sigma}_i \nabla (V + \phi_e) \right) = 0,
\qquad
\mathbf{n} \cdot \left( \boldsymbol{\sigma}_e \nabla \phi_e \right) = 0
\qquad \text{on } \partial\Omega.
$$
</div>

With these pure-Neumann conditions $\phi_e$ is only determined up to an
additive constant. Chaste offers three ways of fixing it:

1. (default) the Krylov solver is told about the null space of the (singular)
   linear system -- a constant shift in $\phi_e$ -- and removes that component
   from the solution;
2. `SetNodeForAverageOfPhiZeroed(node)` replaces the equation at one node with
   the constraint that the average of $\phi_e$ is zero; or
3. `SetFixedExtracellularPotentialNodes(nodes)` imposes $\phi_e = 0$ at a set
   of nodes (Dirichlet conditions).

{{< callout context="note" title="Extracellular stimulation" icon="outline/info-circle" >}}
In `BidomainProblem` without a bath, stimuli are applied as intracellular
volume currents. To stimulate the tissue extracellularly, for example with
electrodes or a defibrillation shock, use the
[bidomain with bath](/components/cardiac/bidomain-with-bath/) model (or the
[extended bidomain](/components/cardiac/extended-bidomain/) model, which
allows extracellular volume stimuli).
{{< /callout >}}

### Default parameter values

| Parameter | Default value |
|---|---|
| $\chi$ | 1400 cm⁻¹ |
| $C_m$ | 1.0 µF/cm² |
| $\boldsymbol{\sigma}_i$ (longitudinal, transverse, normal) | 1.75, 1.75, 1.75 mS/cm |
| $\boldsymbol{\sigma}_e$ (longitudinal, transverse, normal) | 7.0, 7.0, 7.0 mS/cm |

In anisotropic simulations the conductivity tensors are built from these
principal values and the local fibre/sheet directions: $\boldsymbol{\sigma} =
\sigma_l \mathbf{f} \mathbf{f}^T + \sigma_t \mathbf{s} \mathbf{s}^T + \sigma_n
\mathbf{n} \mathbf{n}^T$ (orthotropic), or with $\sigma_t = \sigma_n$ when only
the fibre direction is given (axisymmetric). See [Setting up tissue
simulations](/components/cardiac/tissue-simulation-setup/).

## Spatial dimensions

`BidomainProblem<DIM>` can be used in 1, 2 and 3 dimensions.

## Numerical method

As for the monodomain model, the equations are discretised with piecewise-linear
finite elements, with an action potential model at each node. Each PDE timestep
the action potential models are advanced first, and then a semi-implicit time
discretisation gives the coupled linear system (written here in block form; in
the code the unknowns are interleaved node by node, $(V_1, \phi_{e,1}, V_2,
\phi_{e,2}, \ldots)$)

<div>
$$
\begin{pmatrix}
\frac{\chi C_m}{\Delta t} M + K_i & K_i \\
K_i & K_i + K_e
\end{pmatrix}
\begin{pmatrix}
\mathbf{V}^{n+1} \\ \boldsymbol{\Phi}_e^{n+1}
\end{pmatrix}
=
\begin{pmatrix}
\frac{\chi C_m}{\Delta t} M \mathbf{V}^{n} - M \left( \chi \mathbf{I}_{\text{ion}}^{n} + \mathbf{I}_{\text{stim}}^{n} \right) \\
\mathbf{0}
\end{pmatrix},
$$
</div>

where $M$ is the mass matrix and $K_i$, $K_e$ are the stiffness matrices built
from $\boldsymbol{\sigma}_i$ and $\boldsymbol{\sigma}_e$. The matrix is
symmetric and is solved with PETSc Krylov solvers. Because this linear system
is much harder to solve than the monodomain one, Chaste provides specialised
preconditioners for it (`blockdiagonal`, `ldufactorisation` and
`twolevelsblockdiagonal`), as well as access to general purpose ones such as
algebraic multigrid (`hypre`, `ml`). See
[Numerical methods](/components/cardiac/numerical-methods/).

## Running bidomain simulations

Bidomain simulations are set up in the same way as [monodomain
simulations](/components/cardiac/monodomain/#running-monodomain-simulations),
but creating a `BidomainProblem` and additionally specifying extracellular
conductivities. In the [cardiac
executable](/docs/user-tutorials/cardiac-executable/), use
`<Domain>Bi</Domain>`. The output contains both $V$ and $\phi_e$ at every node.

### Tutorials

- [Running bidomain
  simulations](/docs/user-tutorials/runningbidomainsimulations/) -- a basic
  bidomain simulation, setting conductivities, action potential models and
  stimuli.
- [Another bidomain simulation](/docs/user-tutorials/anotherbidomainsimulation/)
  -- using one of Chaste's built-in cell factories, defining fibre directions,
  and writing other output formats.
- [Bidomain with conductivity
  modifier](/docs/user-tutorials/bidomainwithconductivitymodifier/) -- modifying
  the conductivity tensors element by element in code.
- [Equivalent monodomain and
  bidomain](/docs/user-tutorials/equivalentmonoandbidomain/) -- comparing the
  bidomain with an equivalent monodomain simulation.

### References

- Pathmanathan P, Bernabeu MO, Bordas R, Cooper J, Garny A, Pitt-Francis JM,
  Whiteley JP, Gavaghan DJ (2010). A numerical guide to the solution of the
  bidomain equations of cardiac electrophysiology. _Progress in Biophysics and
  Molecular Biology_ 102(2-3):136--155.
  [doi:10.1016/j.pbiomolbio.2010.05.006](https://doi.org/10.1016/j.pbiomolbio.2010.05.006)
- Pitt-Francis J et al. (2009). Chaste: a test-driven approach to software
  development for biological modelling. _Computer Physics Communications_
  180(12):2452--2471.
  [doi:10.1016/j.cpc.2009.07.019](https://doi.org/10.1016/j.cpc.2009.07.019)


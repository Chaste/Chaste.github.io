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
in each domain, with the current leaving the intracellular space through the
membrane equal to the current entering the extracellular space, gives

<div>
$$
\nabla \cdot \left( \boldsymbol{\sigma}_i \nabla \phi_i \right) = \chi I_m + I_i^{(\text{vol})},
\qquad
\nabla \cdot \left( \boldsymbol{\sigma}_e \nabla \phi_e \right) = -\chi I_m + I_e^{(\text{vol})},
\qquad
I_m = C_m \frac{\partial V}{\partial t} + I_{\text{ion}}(V, \mathbf{u}),
$$
</div>

where $\boldsymbol{\sigma}\_i$ and $\boldsymbol{\sigma}\_e$ are the
intracellular and extracellular conductivity tensors, $I_m$ the transmembrane
current per unit area of membrane, $I_i^{(\text{vol})}$ and
$I_e^{(\text{vol})}$ intracellular and extracellular stimulus currents per unit
volume (µA/cm³), and the other symbols are as for the [monodomain
model](/components/cardiac/monodomain/). Chaste solves for $V$ and $\phi_e$.
Substituting $\phi_i = V + \phi_e$, and adding the two equations to eliminate
$I_m$, gives the form used in the code:

<div>
$$
\chi \left( C_m \frac{\partial V}{\partial t} + I_{\text{ion}}(V, \mathbf{u}) \right)
- \nabla \cdot \left( \boldsymbol{\sigma}_i \nabla (V + \phi_e) \right) = - I_i^{(\text{vol})},
$$
$$
\nabla \cdot \left( \boldsymbol{\sigma}_i \nabla V \right) + \nabla \cdot \left( (\boldsymbol{\sigma}_i + \boldsymbol{\sigma}_e) \nabla \phi_e \right) = I_{\text{total}}^{(\text{vol})},
$$
$$
\frac{\partial \mathbf{u}}{\partial t} = \mathbf{f}(V, \mathbf{u}),
$$
</div>

where $I_{\text{total}}^{(\text{vol})} = I_i^{(\text{vol})} +
I_e^{(\text{vol})}$. The first equation is parabolic and the second elliptic;
the two are coupled to each other and, through $I_{\text{ion}}$, to the
[action potential model](/components/cardiac/single-cell-models/) ODEs at every
point.

In `BidomainProblem` the stimulus $I_{\text{stim}} = I_i^{(\text{vol})}$ is
defined at each node by the cell factory as in the monodomain case (negative
values depolarise). An extracellular volume stimulus cannot be specified
separately: Chaste sets $I_{\text{total}}^{(\text{vol})} = 0$, which implicitly
takes $I_e^{(\text{vol})} = -I_i^{(\text{vol})}$. The stimulus therefore acts
as a transmembrane current, which removes from the extracellular space the
current that it injects into the intracellular space. No net current enters
the tissue, so the compatibility condition for the pure-Neumann problem below
is satisfied. The equations actually solved are therefore

<div>
$$
\chi \left( C_m \frac{\partial V}{\partial t} + I_{\text{ion}}(V, \mathbf{u}) \right)
= \nabla \cdot \left( \boldsymbol{\sigma}_i \nabla (V + \phi_e) \right) - I_{\text{stim}},
$$
$$
0 = \nabla \cdot \left( \boldsymbol{\sigma}_i \nabla V \right) + \nabla \cdot \left( (\boldsymbol{\sigma}_i + \boldsymbol{\sigma}_e) \nabla \phi_e \right).
$$
</div>

### Boundary conditions

The general boundary conditions prescribe the current flux (per unit area)
leaving each domain:

<div>
$$
\mathbf{n} \cdot \left( \boldsymbol{\sigma}_i \nabla (V + \phi_e) \right) = I_i^{(\text{surf})},
\qquad
\mathbf{n} \cdot \left( \boldsymbol{\sigma}_e \nabla \phi_e \right) = I_e^{(\text{surf})}
\qquad \text{on } \partial\Omega,
$$
</div>

where $\mathbf{n}$ is the outward unit normal. For tissue that is not
surrounded by a bath, both fluxes are zero by default: the tissue boundary is
insulated, and no current leaves either domain. Non-zero surface stimuli can be
set through a `BoundaryConditionsContainer`. If no Dirichlet conditions are
applied, the total current entering through the surface must also be zero.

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
In `BidomainProblem` without a bath, volume stimuli are applied as
transmembrane currents ($I_e^{(\text{vol})} = -I_i^{(\text{vol})}$, see
above). To stimulate the tissue extracellularly, for example with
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
\frac{\chi C_m}{\Delta t} M \mathbf{V}^{n} - M \left( \chi \mathbf{I}_{\text{ion}}^{n} + \mathbf{I}_{\text{stim}}^{n} \right) + \mathbf{c}^{(\text{surf})} \\
\mathbf{d}
\end{pmatrix},
$$
</div>

where $M$ is the mass matrix and $K_i$, $K_e$ are the stiffness matrices built
from $\boldsymbol{\sigma}\_i$ and $\boldsymbol{\sigma}\_e$. The vectors
$\mathbf{c}^{(\text{surf})}$ and $\mathbf{d}$ hold the surface stimulus terms

<div>
$$
c^{(\text{surf})}_j = \int_{\partial\Omega} I_i^{(\text{surf})} \psi_j \, \mathrm{d}S,
\qquad
d_j = \int_{\partial\Omega} \left( I_i^{(\text{surf})} + I_e^{(\text{surf})} \right) \psi_j \, \mathrm{d}S,
$$
</div>

where $\psi_j$ are the basis functions. Both are zero for an insulated
boundary. The matrix is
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

- Pathmanathan P (2012). [Chaste: Finite Element Implementations](/docs/fem_implementation.pdf)
  (PDF). Derivation of the weak forms and finite element systems that Chaste
  solves; see also the [Finite element implementations](/docs/user-guides/finite-element-implementations/)
  user guide.
- Pathmanathan P, Bernabeu MO, Bordas R, Cooper J, Garny A, Pitt-Francis JM,
  Whiteley JP, Gavaghan DJ (2010). A numerical guide to the solution of the
  bidomain equations of cardiac electrophysiology. _Progress in Biophysics and
  Molecular Biology_ 102(2-3):136--155.
  [doi:10.1016/j.pbiomolbio.2010.05.006](https://doi.org/10.1016/j.pbiomolbio.2010.05.006)
- Pitt-Francis J et al. (2009). Chaste: a test-driven approach to software
  development for biological modelling. _Computer Physics Communications_
  180(12):2452--2471.
  [doi:10.1016/j.cpc.2009.07.019](https://doi.org/10.1016/j.cpc.2009.07.019)


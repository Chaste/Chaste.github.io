---
title: "Numerical methods for cardiac tissue simulations"
description: "How Chaste discretises and solves the monodomain and bidomain equations coupled to action potential models"
draft: false
images: []
toc: true
layout: "single"
---

This page summarises the numerical methods that are common to all the cardiac
tissue models in Chaste -- the [monodomain](/components/cardiac/monodomain/),
[bidomain](/components/cardiac/bidomain/),
[bidomain with bath](/components/cardiac/bidomain-with-bath/) and
[extended bidomain](/components/cardiac/extended-bidomain/) models. A much
fuller discussion, including the reasons for these choices, is given by
Pathmanathan et al. (2010).

## Overview

All of the tissue models consist of one or more PDEs, coupled at every point in
space to a system of [action potential
model](/components/cardiac/single-cell-models/) ODEs through the ionic
current $I_{\text{ion}}(V, \mathbf{u})$. Chaste solves these using

- the **finite element method** in space, with piecewise-linear basis functions
  on unstructured meshes of line segments (1D), triangles (2D) or tetrahedra
  (3D), and a copy of the action potential model at every node of the mesh;
- a **semi-implicit** method in time, with a fixed PDE timestep $\Delta t$, in
  which the action potential models are first advanced over the timestep and the
  PDEs are then solved with the diffusion terms treated implicitly and the ionic
  current treated explicitly; and
- **PETSc** for the resulting sparse linear systems, with the mesh, vectors and
  matrices distributed across processes when running in parallel.

## Time stepping

There are three timesteps, set with
`HeartConfig::Instance()->SetOdePdeAndPrintingTimeSteps(ode_dt, pde_dt,
printing_dt)`:

- the **ODE timestep**, used by fixed-timestep action potential model solvers
  (it should be no larger than the PDE timestep; CVODE-based action potential
  models ignore it and choose their own internal timesteps);
- the **PDE timestep** $\Delta t$; and
- the **printing timestep**, the interval at which results are written to file
  (a multiple of the PDE timestep).

The defaults are all 0.01 ms. Each PDE timestep, from $t^n$ to $t^{n+1} = t^n +
\Delta t$:

1. **Solve the action potential models.** At each node the action potential
   model ODEs are integrated from $t^n$ to $t^{n+1}$, holding $V$ fixed at its
   value $V^n$ from the previous PDE solve, to give the new state variables
   $\mathbf{u}^{n+1}$ (`AbstractCardiacTissue::SolveCellSystems()`).
2. **Compute the ionic current.** The ionic current $I_{\text{ion}}^n =
   I_{\text{ion}}(V^n, \mathbf{u}^{n+1})$ and the stimulus are evaluated at each
   node and cached.
3. **Solve the PDEs.** With the ionic current known, the semi-implicit
   discretisation is a _linear_ system for the new potentials. For the
   monodomain model, for example,

<div>
$$
\left( \frac{\chi C_m}{\Delta t} M + K \right) \mathbf{V}^{n+1}
= \frac{\chi C_m}{\Delta t} M \mathbf{V}^{n} - M \left( \chi \mathbf{I}_{\text{ion}}^{n} + \mathbf{I}_{\text{stim}}^{n} \right) + \mathbf{c}^{(\text{surf})},
$$
</div>

where $M$ is the mass matrix, $K$ the stiffness matrix and
$\mathbf{c}^{(\text{surf})}$ comes from Neumann boundary conditions. The bidomain
versions are given on the
[bidomain](/components/cardiac/bidomain/#numerical-method) and [extended
bidomain](/components/cardiac/extended-bidomain/#numerical-method) pages.
Because the matrix on the left-hand side does not change between timesteps
(unless the conductivities change), it is assembled only once, and the
right-hand side is computed with matrix-vector products.

With ionic current interpolation (see below), this scheme is equivalent to
first-order (Godunov) operator splitting. A
second-order Strang splitting solver is also available for the monodomain
model (`OperatorSplittingMonodomainSolver`), mainly for comparing numerical
methods. A time-adaptivity controller can be supplied to vary the PDE timestep
during a simulation (`AbstractCardiacProblem::SetUseTimeAdaptivityController()`).

The user guide [Solving a cardiac
problem](/docs/user-guides/solving-cardiac-problems/) describes how this
algorithm maps onto the Chaste classes.

## Evaluating the ionic current: ICI and SVI

In the finite element method the ionic current term has to be evaluated at
quadrature points inside each element, but the action potential models only
exist at the nodes. Chaste offers two options:

- **Ionic current interpolation (ICI)**, the default: the ionic current is
  computed at the nodes and interpolated linearly into the element; this is what
  gives the $M \mathbf{I}_{\text{ion}}$ term above.
- **State variable interpolation (SVI)**: all the action potential model state
  variables are interpolated to the quadrature points and the ionic current is
  computed from the action potential model there. This is more expensive, but
  can give significantly more accurate conduction velocities on a given mesh,
  especially on coarse meshes. It is switched on with
  `HeartConfig::Instance()->SetUseStateVariableInterpolation()`.

See [State-variable
interpolation](/docs/user-guides/state-variable-interpolation/) for details.
Mass lumping (`SetUseMassLumping()`) is also available.

## Linear solvers and preconditioners

The linear systems are solved with PETSc Krylov subspace (KSP) solvers. The
solver, preconditioner and tolerance are set through `HeartConfig` (or the
`<KSPSolver>`, `<KSPPreconditioner>` and `<KSPTolerances>` elements of the
XML parameters file):

- solvers: `cg` (default), `gmres`, `symmlq`, `chebychev`;
- general-purpose preconditioners: `bjacobi` (default), `jacobi`, `hypre`
  (BoomerAMG algebraic multigrid), `ml`, `spai`, `none`;
- bidomain-specific block preconditioners: `blockdiagonal`,
  `ldufactorisation` and `twolevelsblockdiagonal`;
- tolerances: absolute (default $2 \times 10^{-4}$) or relative residual
  tolerances.

The monodomain matrix is symmetric positive definite, so conjugate gradients
with block Jacobi (or, for large problems, algebraic multigrid) preconditioning
is efficient. The bidomain system is larger and much more poorly conditioned; it
is also singular when only Neumann boundary conditions are applied, which Chaste
handles by telling PETSc about the null space (see [bidomain boundary
conditions](/components/cardiac/bidomain/#boundary-conditions)).

## Parallel computing

Chaste's cardiac solvers are designed for high-performance computing:

- the mesh is partitioned between processes (using ParMETIS or PETSc's
  partitioning, chosen with `SetMeshPartitioning()`), so each process stores
  only part of a large mesh;
- each process owns and solves the action potential models at its nodes, which
  is the dominant cost in many simulations and parallelises perfectly;
- matrices and vectors are distributed PETSc objects; and
- output is written in parallel to HDF5 files, which can be converted to formats
  for visualisation (VTK/ParaView, Meshalyzer, Cmgui).

Simulations can also be checkpointed and restarted, including on a different
number of processes.

## Electromechanics

Electromechanics simulations use these methods for the electrical problem,
combined with a quadratic finite element nonlinear elasticity solver on a
separate, coarser mesh. See [Cardiac
electromechanics](/components/cardiac/electromechanics/#numerical-method).

## References

- Pathmanathan P, Bernabeu MO, Bordas R, Cooper J, Garny A, Pitt-Francis JM,
  Whiteley JP, Gavaghan DJ (2010). A numerical guide to the solution of the
  bidomain equations of cardiac electrophysiology. _Progress in Biophysics and
  Molecular Biology_ 102(2-3):136--155.
  [doi:10.1016/j.pbiomolbio.2010.05.006](https://doi.org/10.1016/j.pbiomolbio.2010.05.006)
- Pitt-Francis J et al. (2009). Chaste: a test-driven approach to software
  development for biological modelling. _Computer Physics Communications_
  180(12):2452--2471.
  [doi:10.1016/j.cpc.2009.07.019](https://doi.org/10.1016/j.cpc.2009.07.019)
- Mirams GR et al. (2013). Chaste: an open source C++ library for computational
  physiology and biology. _PLoS Computational Biology_ 9(3):e1002970.
  [doi:10.1371/journal.pcbi.1002970](https://doi.org/10.1371/journal.pcbi.1002970)


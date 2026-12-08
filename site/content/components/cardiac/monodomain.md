---
title: "Monodomain model"
description: "The monodomain equation for cardiac tissue electrophysiology, including Purkinje networks"
draft: false
images: []
toc: true
layout: "single"
---

The monodomain model is the most commonly used model of electrical propagation
in cardiac tissue. It is a reaction-diffusion equation for the transmembrane
potential, in which the "reaction" term comes from the [cardiac action potential
models](/components/cardiac/single-cell-models/) and the "diffusion" term
describes the flow of current between neighbouring cells through gap junctions.

## Equations

The tissue is treated as a continuum occupying a domain $\Omega$, at each point
of which there is a transmembrane potential $V(\mathbf{x}, t)$ and a set of action potential
model state variables $\mathbf{u}(\mathbf{x}, t)$. The monodomain equations are

<div>
$$
\chi \left( C_m \frac{\partial V}{\partial t} + I_{\text{ion}}(V, \mathbf{u}) \right)
= \nabla \cdot \left( \boldsymbol{\sigma} \nabla V \right) - I_{\text{stim}}(\mathbf{x}, t)
\qquad \text{in } \Omega,
$$
$$
\frac{\partial \mathbf{u}}{\partial t} = \mathbf{f}(V, \mathbf{u}),
$$
</div>

where

- $\chi$ is the surface-area-to-volume ratio of cell membrane per unit volume of
  tissue (cm⁻¹),
- $C_m$ is the membrane capacitance per unit area (µF/cm²),
- $I_{\text{ion}}$ is the ionic current per unit area of membrane (µA/cm²) and
  $\mathbf{f}$ the rest of the right-hand side of the action potential model
  ODEs (these come from the action potential model at each point, which can
  differ from point to point),
- $\boldsymbol{\sigma}$ is the conductivity tensor (mS/cm), which is usually
  anisotropic and determined by the local fibre (and sheet) directions, and
- $I_{\text{stim}}$ is a stimulus current per unit volume of tissue (µA/cm³). As
  for single cells, the convention is that a _negative_ stimulus depolarises the
  tissue.

### Boundary and initial conditions

By default the tissue is assumed to be electrically insulated, giving the
zero-flux boundary condition

<div>
$$
\mathbf{n} \cdot \left( \boldsymbol{\sigma} \nabla V \right) = 0 \qquad \text{on } \partial\Omega,
$$
</div>

where $\mathbf{n}$ is the outward unit normal. Non-zero Neumann (flux)
boundary conditions, $\mathbf{n} \cdot (\boldsymbol{\sigma} \nabla V) =
I^{(\text{surf})}$, represent a stimulus current applied to a surface. They can
be specified by supplying a `BoundaryConditionsContainer` to the problem.

The initial conditions for $V$ and $\mathbf{u}$ at each node are taken from the
initial conditions of the action potential model at that node (usually the
resting state of the model).

### Relation to the bidomain model

The monodomain equation can be derived from the
[bidomain model](/components/cardiac/bidomain/) by assuming that the
intracellular and extracellular conductivity tensors are proportional to one
another, $\boldsymbol{\sigma}_e = \lambda \boldsymbol{\sigma}_i$ for some
scalar $\lambda$ (the "equal anisotropy ratios" assumption). The extracellular
potential then drops out of the equation for $V$, leaving the monodomain
equation with

<div>
$$
\boldsymbol{\sigma} = \frac{\lambda}{1+\lambda} \boldsymbol{\sigma}_i
= \boldsymbol{\sigma}_i \left( \boldsymbol{\sigma}_i + \boldsymbol{\sigma}_e \right)^{-1} \boldsymbol{\sigma}_e .
$$
</div>

Even when the anisotropy ratios are not equal, this "harmonic mean" of the
intracellular and extracellular conductivities (applied direction by
direction) is often used as the monodomain conductivity, and gives activation
patterns very close to those of the bidomain model in the absence of applied
extracellular currents. The monodomain model is around an order of magnitude
cheaper to solve than the bidomain model, but cannot represent extracellular
stimulation (defibrillation, electrodes in a bath, ...) or give the
extracellular potential directly.

{{< callout context="note" title="Setting the monodomain conductivity" icon="outline/info-circle" >}}
In Chaste the monodomain conductivity $\boldsymbol{\sigma}$ is set using
`HeartConfig::Instance()->SetIntracellularConductivities(...)` (or the
`<IntracellularConductivities>` element of the XML parameters file). It is
_not_ automatically computed from the intracellular and extracellular
conductivities -- if you want the "harmonic mean" conductivities above, you
need to compute and set them yourself, as shown in the
[EquivalentMonoAndBidomain tutorial](/docs/user-tutorials/equivalentmonoandbidomain/).
{{< /callout >}}

### Default parameter values

| Parameter | Default value |
|---|---|
| $\chi$ | 1400 cm⁻¹ |
| $C_m$ | 1.0 µF/cm² |
| $\boldsymbol{\sigma}$ (longitudinal, transverse, normal) | 1.75, 1.75, 1.75 mS/cm |

All of these can be changed through `HeartConfig` (or the XML parameters
file); conductivities can also vary in space (see
[Setting up tissue simulations](/components/cardiac/tissue-simulation-setup/)).

## Spatial dimensions

`MonodomainProblem<ELEMENT_DIM, SPACE_DIM>` can be used with

- 1D, 2D and 3D meshes (`MonodomainProblem<1>`, `MonodomainProblem<2>`,
  `MonodomainProblem<3>`) -- strands (cables), sheets and slabs, or
  anatomically-based meshes of whole atria/ventricles; and
- 1D meshes embedded in 2D or 3D space (`MonodomainProblem<1,2>`,
  `MonodomainProblem<1,3>`) -- for example curved fibres or branching networks
  of fibres. Here the diffusion term is along the line elements.

## Numerical method

The equations are solved with the finite element method, using piecewise-linear
basis functions on a mesh of line segments, triangles or tetrahedra, with a
action potential model at every node of the mesh. Each PDE timestep the action
potential model ODEs are first advanced at every node, and the resulting ionic
currents are then used in a semi-implicit (implicit diffusion, explicit
reaction) time discretisation of the PDE, giving a symmetric positive-definite
linear system

<div>
$$
\left( \frac{\chi C_m}{\Delta t} M + K \right) \mathbf{V}^{n+1}
= \frac{\chi C_m}{\Delta t} M \mathbf{V}^{n} - M \left( \chi \mathbf{I}_{\text{ion}}^{n} + \mathbf{I}_{\text{stim}}^{n} \right) + \mathbf{c}^{(\text{surf})},
$$
</div>

where $M$ is the mass matrix, $K$ the stiffness matrix (built from
$\boldsymbol{\sigma}$), and $\mathbf{c}^{(\text{surf})}$ comes from any
non-zero Neumann boundary conditions. By default this is solved with the
conjugate gradient method and a block Jacobi preconditioner using PETSc. An
alternative Strang operator splitting solver (`OperatorSplittingMonodomainSolver`)
is also available, mainly for comparing numerical methods. See
[Numerical methods](/components/cardiac/numerical-methods/) for more details,
including the choice between ionic current interpolation and state variable
interpolation.

## Monodomain with Purkinje fibres

`MonodomainPurkinjeProblem` (2D and 3D) extends the monodomain model with a
network of Purkinje fibres, the fast-conducting specialised fibres that
distribute activation through the ventricles. The Purkinje network is
represented by 1D cable elements embedded in the 2D/3D myocardium mesh (a
`MixedDimensionMesh`), whose nodes are a subset of the myocardial mesh nodes.
Each Purkinje node therefore carries two potentials -- the myocardial
transmembrane potential $V$ and the Purkinje transmembrane potential $V_p$ --
and two action potential models (a ventricular myocyte model and a Purkinje
model, created by a subclass of `AbstractPurkinjeCellFactory`).

In the myocardium the standard monodomain equation above is solved. Along each
Purkinje fibre, with arc-length $s$ and cross-sectional area $A_c = \pi r^2$
(the radius $r$ is given per cable element in the mesh), the cable equation

<div>
$$
A_c \chi_p \left( C_{m,p} \frac{\partial V_p}{\partial t} + I_{\text{ion},p} \right)
= \frac{\partial}{\partial s} \left( A_c \sigma_p \frac{\partial V_p}{\partial s} \right) - A_c I_{\text{stim},p}
$$
</div>

is solved, where $\chi_p$, $C_{m,p}$ and $\sigma_p$ are the Purkinje
surface-area-to-volume ratio, capacitance and (scalar) conductivity (defaults
2800 cm⁻¹, 1.0 µF/cm² and 1.75 mS/cm). Scaling by the cross-sectional area
ensures that current is conserved at branch points of the network.

The Purkinje network and the myocardium are coupled at Purkinje-ventricular
junctions, where a current

<div>
$$
I_{\text{pvj}} = \frac{V - V_p}{R}
$$
</div>

flows between the two cells at a junction node, $R$ being the junction
resistance (`PurkinjeVentricularJunctionStimulus`). Junctions and their
resistances can be set in code or read from a file.

## Running monodomain simulations

In C++, monodomain simulations are set up by

1. choosing an action potential model at each node by writing a _cell factory_
   (a subclass of `AbstractCardiacCellFactory`), which also defines where and
   when stimuli are applied;
2. setting parameters (simulation duration, mesh, conductivities, timesteps,
   output) through the `HeartConfig` singleton; and
3. creating a `MonodomainProblem`, then calling `Initialise()` and `Solve()`.

Monodomain simulations can also be run without writing any code using the
[cardiac executable](/docs/user-tutorials/cardiac-executable/), by choosing
`<Domain>Mono</Domain>` in the XML parameters file.

### Tutorials

- [Monodomain 3D example](/docs/user-tutorials/monodomain3dexample/) -- a
  monodomain simulation on a 3D slab.
- [Monodomain 3D example with
  CVODE](/docs/user-tutorials/monodomain3dexamplewithcvode/) -- the same, using
  an adaptive ODE solver for the action potential models.
- [Monodomain 3D rabbit heart](/docs/user-tutorials/monodomain3drabbitheart/) --
  a simulation on an anatomically-based rabbit ventricular mesh.
- [Equivalent monodomain and
  bidomain](/docs/user-tutorials/equivalentmonoandbidomain/) -- choosing
  monodomain conductivities equivalent to a bidomain simulation.
- [Cardiac checkpointing and
  restarting](/docs/user-tutorials/cardiaccheckpointingandrestarting/).
- [Cardiac executable tutorials](/docs/user-tutorials/cardiac-executable/), e.g.
  [1D propagation](/docs/user-tutorials/cardiac-executable/propagation1d/) and
  [3D propagation](/docs/user-tutorials/cardiac-executable/propagation3d/).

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
- Mirams GR et al. (2013). Chaste: an open source C++ library for computational
  physiology and biology. _PLoS Computational Biology_ 9(3):e1002970.
  [doi:10.1371/journal.pcbi.1002970](https://doi.org/10.1371/journal.pcbi.1002970)


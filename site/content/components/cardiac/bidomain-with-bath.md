---
title: "Bidomain model with a bath"
description: "The bidomain equations for cardiac tissue surrounded by a conducting bath, with extracellular stimulation through electrodes"
draft: false
images: []
toc: true
layout: "single"
---

In many situations cardiac tissue is surrounded by a conducting medium: a
wedge or slice of tissue in a perfusing bath in an experiment, blood in the
ventricular cavities, or the torso around the whole heart. Modelling this
surrounding volume conductor (the "bath") allows Chaste to

- apply extracellular stimuli and shocks through electrodes in the bath (for
  example to study defibrillation or virtual electrode polarisation);
- compute the extracellular potential in the bath, for example at the
  positions of recording electrodes, giving ECG-like signals directly; and
- include the effect of the bath on propagation in the tissue (current flowing
  through the bath alters the activation pattern near the tissue surface).

This is done by extending the [bidomain model](/components/cardiac/bidomain/)
with an extra domain in which only the extracellular potential is defined.

## Equations

The computational domain $\Omega = \Omega_t \cup \Omega_b$ is split into the
cardiac tissue $\Omega_t$ and the bath $\Omega_b$, which meet at the interface
$\Gamma = \partial\Omega_t \cap \partial\Omega_b$. In the tissue the
[bidomain equations](/components/cardiac/bidomain/) are solved for $V$ and
$\phi_e$:

<div>
$$
\chi \left( C_m \frac{\partial V}{\partial t} + I_{\text{ion}}(V, \mathbf{u}) \right)
= \nabla \cdot \left( \boldsymbol{\sigma}_i \nabla (V + \phi_e) \right) - I_{\text{stim}}
\qquad \text{in } \Omega_t,
$$
$$
0 = \nabla \cdot \left( \boldsymbol{\sigma}_i \nabla V \right) + \nabla \cdot \left( (\boldsymbol{\sigma}_i + \boldsymbol{\sigma}_e) \nabla \phi_e \right)
\qquad \text{in } \Omega_t,
$$
</div>

and in the bath, which contains no cells, the potential $\phi_e$ satisfies
Laplace's equation (a volume conductor with no sources):

<div>
$$
\nabla \cdot \left( \sigma_b \nabla \phi_e \right) = 0 \qquad \text{in } \Omega_b,
$$
</div>

where $\sigma_b$ is the (isotropic, scalar) bath conductivity. Different parts
of the bath can be given different conductivities, for example to represent
blood, lungs and other torso tissues.

### Interface and boundary conditions

On the tissue-bath interface, the extracellular potential is continuous. No
intracellular current leaves the tissue, and the extracellular current leaving
the tissue enters the bath:

<div>
$$
\phi_e \big|_{\text{tissue}} = \phi_e \big|_{\text{bath}},
\qquad
\mathbf{n} \cdot \left( \boldsymbol{\sigma}_i \nabla (V + \phi_e) \right) = 0,
\qquad
\mathbf{n} \cdot \left( \boldsymbol{\sigma}_e \nabla \phi_e \right) \big|_{\text{tissue}} + \mathbf{n} \cdot \left( \sigma_b \nabla \phi_e \right) \big|_{\text{bath}} = 0
\qquad \text{on } \Gamma,
$$
</div>

where the subscripts "tissue" and "bath" denote limits taken from the tissue
and bath sides of $\Gamma$. In each case $\mathbf{n}$ is the unit normal
pointing out of that region. These conditions do not need to be imposed
explicitly. Solving for a single $\phi_e$ on the whole mesh makes it continuous,
and the flux conditions arise naturally in the weak form. Any tissue boundary
that is not in contact with the bath is insulated, as in the standard bidomain
model.

As in the [bidomain model](/components/cardiac/bidomain/#equations), any volume
stimulus in the tissue is applied as a transmembrane current, so the
right-hand side of the second tissue equation is zero. No volume stimulus can
be applied in the bath. On the outer boundary of the bath, $\partial\Omega_b
\setminus \Gamma$, a current flux may be prescribed,

<div>
$$
\mathbf{n} \cdot \left( \sigma_b \nabla \phi_e \right) = I_e^{(\text{surf})}
\qquad \text{on } \partial\Omega_b \setminus \Gamma,
$$
</div>

which is zero (an insulated bath) except where electrodes are present.

### Electrodes

Extracellular stimuli are applied through _electrodes_ on the outer boundary
of the bath. Chaste's built-in `Electrodes` class applies a shock between two
opposite faces of a cuboid mesh, $x_k = a$ and $x_k = b$ (with $k$ the
chosen axis), for a given duration starting at a given time:

- on the first electrode, a Neumann boundary condition sets the current flux
  $I_e^{(\text{surf})}$ to the specified magnitude (µA/cm²);
- the second electrode is either _grounded_, $\phi_e = 0$ (a Dirichlet
  condition), or applies an equal and opposite total current (scaled by the
  relative electrode areas so that no net current enters the domain).

When the second electrode is not grounded, the problem again has only Neumann
boundary conditions, so $\phi_e$ is only defined up to a constant, which is
fixed as in the [bidomain
model](/components/cardiac/bidomain/#boundary-conditions). More general
extracellular stimuli can be applied by setting boundary conditions directly
through a `BoundaryConditionsContainer`, or by fixing $\phi_e$ on chosen nodes
with `SetFixedExtracellularPotentialNodes()`.

## Setting up the mesh

The bath is meshed together with the tissue in a single mesh, and each element
is labelled, using its _attribute_, as either tissue or bath. The sets of
attribute values that denote tissue and bath are defined with
`HeartConfig::Instance()->SetTissueAndBathIdentifiers(tissue_ids, bath_ids)` (by
default, attribute 0 is tissue and 1 is bath). Element attributes are typically
read in from the mesh files, or set in code. A node belongs to the tissue if it
is in any tissue element; action potential models are only created at tissue
nodes, and $V$ is not defined at the remaining (bath) nodes.

The bath conductivity defaults to 7.0 mS/cm and is set with
`SetBathConductivity()`; region-specific values can be given with
`SetBathMultipleConductivities()`.

## Spatial dimensions

`BidomainWithBathProblem<DIM>` (equivalently, `BidomainProblem<DIM>` with its
`hasBath` constructor argument set to `true`) can be used in 1, 2 and 3
dimensions.

## Numerical method

The method is that of the [bidomain
model](/components/cardiac/bidomain/#numerical-method): piecewise-linear finite
elements on the whole mesh, solving the action potential models at the tissue
nodes and then the coupled linear system for $(V, \phi_e)$. In bath elements
only the $\sigma_b$ stiffness matrix contributes (to the $\phi_e$ equation); at
bath nodes the $V$ equation is replaced by a dummy equation $V = 0$. Note that
bath simulations, which often involve strong shocks, may need smaller ODE
timesteps than simulations without a bath.

## Running simulations with a bath

In code, create a `BidomainWithBathProblem`, set the tissue and bath identifiers
and bath conductivities, and (optionally) configure electrodes with
`HeartConfig::Instance()->SetElectrodeParameters(groundSecondElectrode, axis,
magnitude, startTime, duration)`. In the [cardiac
executable](/docs/user-tutorials/cardiac-executable/), use
`<Domain>BiWithBath</Domain>` and the `<Electrodes>` element.

### Tutorials

- [Bidomain with bath](/docs/user-tutorials/bidomainwithbath/) -- tissue in a
  bath with two bath regions of different conductivity, stimulated by
  electrodes.
- [Bidomain with bath and
  fibres](/docs/user-tutorials/bidomainwithbathandfibres/) -- adding fibre
  directions to a bath simulation.
- [Bidomain simulations with a perfusing
  bath](/docs/user-tutorials/cardiac-executable/bidomainsimulationswithperfusingbath/)
  -- using the cardiac executable.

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


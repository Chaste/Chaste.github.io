---
title: "Cardiac electromechanics"
description: "Coupled cardiac electrophysiology and large-deformation tissue mechanics, with active tension from contraction models"
draft: false
images: []
toc: true
layout: "single"
---

Cardiac electromechanics models couple the electrical activity of the tissue
(the [monodomain](/components/cardiac/monodomain/) or
[bidomain](/components/cardiac/bidomain/) model) to its mechanical
deformation. Electrical activation raises the intracellular calcium
concentration, which causes the myocytes to generate _active tension_ along
the fibre direction; the tissue then deforms according to the equations of
nonlinear (finite) elasticity. Optionally, the deformation can feed back on
the electrophysiology (_mechano-electric feedback_), by altering the
conductivities or by activating stretch-activated ion channels in the cell
models.

## Equations

### Electrophysiology

The electrical part is one of

- the [monodomain model](/components/cardiac/monodomain/),
- the [bidomain model](/components/cardiac/bidomain/), or
- the [bidomain model with a bath](/components/cardiac/bidomain-with-bath/),

solved on the undeformed (reference) configuration of the tissue. When the
deformation is allowed to affect conductivity (see
[Mechano-electric feedback](#mechano-electric-feedback)), the conductivity
tensors are replaced by their reference-configuration equivalents
$\mathbf{F}^{-1} \boldsymbol{\sigma} \mathbf{F}^{-T}$.

### Active tension

At each point of the tissue a _contraction model_ computes the active tension
$T_a$ (kPa) generated along the fibre direction. In general this is a model of
the form

<div>
$$
T_a = T_a\left( \mathbf{z}, \lambda, \frac{\mathrm{d}\lambda}{\mathrm{d}t} \right),
\qquad
\frac{\mathrm{d}\mathbf{z}}{\mathrm{d}t} = \mathbf{g}\left( \mathbf{z}, [\mathrm{Ca}^{2+}]_i \text{ or } V, \lambda, \frac{\mathrm{d}\lambda}{\mathrm{d}t} \right),
$$
</div>

where $\mathbf{z}$ are the contraction model state variables, the input from the
electrophysiology is either the intracellular calcium concentration or the
voltage from the action potential model, and $\lambda$ is the stretch of the
tissue in the fibre direction. The contraction models available are:

| Name | Model | Input | Depends on stretch $\lambda$? | Depends on stretch rate? |
|---|---|---|---|---|
| `NHS` | Niederer, Hunter & Smith (2006) | $[\mathrm{Ca}^{2+}]_i$ | yes | yes |
| `KERCHOFFS2003` | Kerchoffs et al. (2003) | $V$ (activation time) | yes | no |
| `NASH2004` | Nash & Panfilov (2004): $\mathrm{d}T_a/\mathrm{d}t = \epsilon(v)(k_{T_a} v - T_a)$ | $V$ | no | no |
| `CONSTANT` | constant active tension | -- | no | no |
| `NONPHYSIOL1/2/3` | simple prescribed functions of time (and stretch), for testing | -- | some | no |

Different contraction models can be used in different parts of the tissue by
supplying a contraction cell factory (`AbstractContractionCellFactory`).

### Tissue mechanics

The mechanics problem is solved quasi-statically (inertia is neglected) using
finite elasticity. With $\mathbf{X}$ the position in the undeformed body
$\Omega_0$, $\mathbf{x}(\mathbf{X}, t)$ the deformed position,
$\mathbf{F} = \partial\mathbf{x}/\partial\mathbf{X}$ the deformation gradient,
$\mathbf{C} = \mathbf{F}^T\mathbf{F}$ the right Cauchy-Green tensor and
$\mathbf{E} = \frac{1}{2}(\mathbf{C} - \mathbf{I})$ the Green-Lagrange strain,
the equilibrium equations in the reference configuration are

<div>
$$
\nabla_{\mathbf{X}} \cdot \left( \mathbf{S} \mathbf{F}^T \right) + \rho_0 \mathbf{b} = \mathbf{0}
\qquad \text{in } \Omega_0,
$$
</div>

where $\rho_0$ is the density in the undeformed configuration, $\mathbf{b}$ any
body force (zero in cardiac simulations) and $\mathbf{S}$ the second
Piola-Kirchhoff stress, which is the sum of a passive and an active part:

<div>
$$
\mathbf{S} = \underbrace{\frac{\partial W}{\partial \mathbf{E}} - p \, \mathbf{C}^{-1}}_{\text{passive}}
+ \underbrace{\frac{J \, T_a}{\lambda^2} \mathbf{f}_0 \otimes \mathbf{f}_0}_{\text{active}},
\qquad
\lambda = \sqrt{\mathbf{f}_0 \cdot \mathbf{C} \mathbf{f}_0}, \quad J = \det \mathbf{F}.
$$
</div>

Here $W(\mathbf{E})$ is the strain energy function of the passive material,
$\mathbf{f_0}$ the fibre direction in the undeformed configuration and
$\lambda$ the fibre stretch. The active term corresponds to a Cauchy stress
of $T_a$ acting along the deformed fibre direction.

Two types of material are supported:

- **incompressible** materials, for which $J = 1$ is imposed and $p$ is the
  pressure, an extra unknown (the Lagrange multiplier for the
  incompressibility constraint). The default cardiac law is the _pole-zero_
  law (`NashHunterPoleZeroLaw`),
  $W = \sum_{M,N} k_{MN} E_{MN}^2 / (a_{MN} - E_{MN})^{b_{MN}}$, with $E_{MN}$
  the strain components in fibre-sheet-normal coordinates;
- **compressible** materials, with no pressure unknown ($p = 0$ above, and the
  volumetric response included in $W$). The default cardiac law is the
  exponential law `CompressibleExponentialLaw`,
  $W = \frac{a}{2}(e^{Q} - 1) + c(J\ln J - J + 1)$ with
  $Q = \sum_{M,N} b_{MN} E_{MN}^2$.

Other material laws (Mooney-Rivlin, exponential, Schmid-Costa, polynomial,
...) are available in `continuum_mechanics/src/problem/material_laws`, and
users can write their own.

Optionally, a fraction of the fibre active tension can also be applied in the
sheet and sheet-normal directions ("cross-fibre tension", set with
`SetApplyIsotropicCrossFibreTension()` or
`SetApplyAnisotropicCrossFibreTension()`). This adds the terms

<div>
$$
\frac{k_s J \, T_a}{\lambda_s^2} \mathbf{s}_0 \otimes \mathbf{s}_0
+ \frac{k_n J \, T_a}{\lambda_n^2} \mathbf{n}_0 \otimes \mathbf{n}_0,
\qquad
\lambda_s = \sqrt{\mathbf{s}_0 \cdot \mathbf{C} \mathbf{s}_0}, \quad
\lambda_n = \sqrt{\mathbf{n}_0 \cdot \mathbf{C} \mathbf{n}_0},
$$
</div>

to the stress. Here $\mathbf{s}_0$ and $\mathbf{n}_0$ are the undeformed sheet
and sheet-normal directions, $k_s$ and $k_n$ are the user-specified fractions,
and $T_a$ is still computed from the fibre stretch. The sheet-normal term
applies in 3D only.

Boundary conditions can include fixed (Dirichlet) displacements on chosen
nodes, prescribed tractions on boundary surfaces, and a normal pressure
applied on the _deformed_ surface (for example, a cavity pressure acting on
the endocardium).

### Mechano-electric feedback

If requested (`SetDeformationAffectsElectrophysiology()`), the deformation
computed by the mechanics solver is passed back to the electrophysiology:

- **conductivity**: the conductivity tensors used on each electrics element
  become $\mathbf{F}^{-1} \boldsymbol{\sigma} \mathbf{F}^{-T}$, using the
  deformation gradient of the containing mechanics element (incompressible
  materials only); and/or
- **action potential models**: the fibre stretch is passed to each action
  potential model, which is useful for action potential models with
  stretch-activated channels (for example the hand-written
  `NobleVargheseKohlNoble1998WithSac` model).

With both kinds of feedback, and a monodomain electrics problem, the
electrical equations (stimulus omitted) become

<div>
$$
\chi C_m \frac{\partial V}{\partial t}
= \nabla_{\mathbf{X}} \cdot \left( \mathbf{F}^{-1} \boldsymbol{\sigma} \mathbf{F}^{-T} \nabla_{\mathbf{X}} V \right)
- \chi I_{\text{ion}}(V, \mathbf{u}, \lambda),
\qquad
\frac{\partial \mathbf{u}}{\partial t} = \mathbf{f}(V, \mathbf{u}, \lambda).
$$
</div>

By default the deformation does not affect conductivity: $\boldsymbol{\sigma}$
is used in place of $\mathbf{F}^{-1} \boldsymbol{\sigma} \mathbf{F}^{-T}$.
During propagation of the wavefront, where diffusion matters most, the tissue
has barely deformed, so this introduces little error at a much lower
computational cost.

## Spatial dimensions

`CardiacElectroMechanicsProblem<DIM, ELEC_PROB_DIM>` can be used in 2 and 3
dimensions, with `ELEC_PROB_DIM` = 1 for a monodomain electrics problem and 2
for a bidomain (with or without bath) electrics problem.
`CardiacElectroMechProbRegularGeom` is a convenience class for squares and
cuboids.

## Numerical method

- **Two meshes.** The electrics is solved on a fine linear tetrahedral (or
  triangular) mesh, and the mechanics on a coarser `QuadraticMesh`, because
  the electrical problem needs much finer spatial resolution. Values are
  interpolated between the meshes (calcium or voltage from the electrics nodes
  to the mechanics quadrature points; deformation back to the electrics mesh
  when feedback is switched on).
- **Finite elements for mechanics.** Displacements use quadratic basis
  functions; for incompressible problems the pressure uses linear basis
  functions (a stable Taylor-Hood mixed formulation). The nonlinear
  equations are solved with Newton's method (or optionally PETSc's SNES).
- **Time stepping.** The electrics is advanced with its own PDE timestep; the
  mechanics problem is solved every _mechanics timestep_, which must be a
  multiple of the electrics PDE timestep. Contraction model ODEs have their
  own timestep.
- **Implicit and explicit coupling.** For contraction models that depend on
  stretch or stretch rate (such as NHS), the explicit approach -- computing
  the active tension from the previous deformation -- is numerically unstable.
  Chaste therefore by default uses an _implicit_ scheme (Pathmanathan &
  Whiteley, 2009), in which the contraction models are solved within each
  Newton iteration of the mechanics solve, using the current guess of the
  deformation. For stretch-independent models (`NASH2004`, `CONSTANT`) the
  cheaper explicit scheme is used.

See the user guide on [Cardiac mechanics
solvers](/docs/user-guides/cardiac-mechanics-solvers/) for the structure of the
solver classes.

## Running electromechanics simulations

An electromechanics simulation is set up by creating

1. an electrics cell factory and the electrics mesh (as for a
   [monodomain](/components/cardiac/monodomain/#running-monodomain-simulations)
   simulation);
2. a `QuadraticMesh` for the mechanics;
3. an `ElectroMechanicsProblemDefinition`, which specifies the contraction
   model, material law (`SetUseDefaultCardiacMaterialLaw(INCOMPRESSIBLE)` or
   `COMPRESSIBLE`), fixed nodes and other boundary conditions, mechanics
   timestep, fibre-sheet directions and feedback options; and
4. a `CardiacElectroMechanicsProblem`, which is then solved.

Outputs include the deformed node positions at each mechanics timestep, and
optionally the deformation gradients and stresses, as well as the usual
electrical outputs.

### Tutorials

- [Cardiac electromechanics](/docs/user-tutorials/cardiacelectromechanics/) --
  setting up 2D electromechanics simulations: meshes, contraction model,
  material law, fixed nodes, fibre directions and timesteps.
- [Another cardiac electromechanics
  example](/docs/user-tutorials/anothercardiacelectromechanics/) --
  mechano-electric feedback, and a 3D annulus with an internal pressure.
- [Solving elasticity problems](/docs/user-tutorials/solvingelasticityproblems/)
  and [more elasticity
  problems](/docs/user-tutorials/solvingmoreelasticityproblems/) -- the
  underlying nonlinear elasticity solvers.

### References

- Pathmanathan P (2012). [Chaste: Finite Element Implementations](/docs/fem_implementation.pdf)
  (PDF). Derivation of the weak forms and finite element systems that Chaste
  solves; see also the [Finite element implementations](/docs/user-guides/finite-element-implementations/)
  user guide.
- Pathmanathan P, Whiteley JP (2009). A numerical method for cardiac
  mechanoelectric simulations. _Annals of Biomedical Engineering_
  37(5):860--873.
  [doi:10.1007/s10439-009-9663-8](https://doi.org/10.1007/s10439-009-9663-8)
- Pathmanathan P, Chapman SJ, Gavaghan DJ, Whiteley JP (2010). Cardiac
  electromechanics: the effect of contraction model on the mathematical problem
  and accuracy of the numerical scheme. _The Quarterly Journal of Mechanics and
  Applied Mathematics_ 63(3):375--399.
  [doi:10.1093/qjmam/hbq014](https://doi.org/10.1093/qjmam/hbq014)
- Niederer SA, Hunter PJ, Smith NP (2006). A quantitative analysis of cardiac
  myocyte relaxation: a simulation study. _Biophysical Journal_
  90(5):1697--1722.
  [doi:10.1529/biophysj.105.069534](https://doi.org/10.1529/biophysj.105.069534)
- Nash MP, Panfilov AV (2004). Electromechanical model of excitable tissue to
  study reentrant cardiac arrhythmias. _Progress in Biophysics and Molecular
  Biology_ 85(2-3):501--522.
  [doi:10.1016/j.pbiomolbio.2004.01.016](https://doi.org/10.1016/j.pbiomolbio.2004.01.016)
- Kerchoffs RCP et al. (2003). Intra- and interventricular asynchrony of
  electromechanics in the ventricularly paced heart. _Journal of Engineering
  Mathematics_ 47:201--216.


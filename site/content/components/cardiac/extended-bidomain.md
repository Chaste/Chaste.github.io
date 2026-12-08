---
title: "Extended bidomain model"
description: "The extended bidomain model, with two coupled intracellular domains (two cell types) and one extracellular domain"
draft: false
images: []
toc: true
layout: "single"
---

The standard [bidomain model](/components/cardiac/bidomain/) assumes that
there is one type of excitable cell at each point in the tissue. Many tissues,
however, contain two populations of cells that are intermingled at the
scale of the mesh and coupled to one another: for example myocytes and
fibroblasts in fibrotic or scarred myocardium, or smooth muscle cells and
interstitial cells of Cajal in the gastrointestinal tract.

The _extended bidomain_ model (Buist & Poh, 2010) represents such tissue as
three interpenetrating continua: the intracellular spaces of the two cell types,
and a shared extracellular space. The two cell populations each have their own
action potential model, membrane properties and intracellular conductivities,
and they are coupled to each other by gap junctions as well as through the
extracellular space.

## Equations

Let $\phi_{i1}$ and $\phi_{i2}$ be the intracellular potentials of the first
and second cell types, $\phi_e$ the extracellular potential, and
$V_1 = \phi_{i1} - \phi_e$, $V_2 = \phi_{i2} - \phi_e$ the two transmembrane
potentials. Chaste solves for $V_1$, $V_2$ and $\phi_e$, which satisfy

<div>
$$
\chi_1 \left( C_{m1} \frac{\partial V_1}{\partial t} + I_{\text{ion},1}(V_1, \mathbf{u}_1) \right)
+ \chi_{\text{gap}} G_{\text{gap}} (V_1 - V_2)
= \nabla \cdot \left( \boldsymbol{\sigma}_{i1} \nabla (V_1 + \phi_e) \right) - I_{\text{stim},1},
$$
$$
\chi_2 \left( C_{m2} \frac{\partial V_2}{\partial t} + I_{\text{ion},2}(V_2, \mathbf{u}_2) \right)
+ \chi_{\text{gap}} G_{\text{gap}} (V_2 - V_1)
= \nabla \cdot \left( \boldsymbol{\sigma}_{i2} \nabla (V_2 + \phi_e) \right) - I_{\text{stim},2},
$$
$$
\nabla \cdot \left( \boldsymbol{\sigma}_{i1} \nabla V_1 \right)
+ \nabla \cdot \left( \boldsymbol{\sigma}_{i2} \nabla V_2 \right)
+ \nabla \cdot \left( (\boldsymbol{\sigma}_{i1} + \boldsymbol{\sigma}_{i2} + \boldsymbol{\sigma}_e) \nabla \phi_e \right)
= I_{\text{total}}^{(\text{vol})},
$$
$$
\frac{\partial \mathbf{u}_1}{\partial t} = \mathbf{f}_1(V_1, \mathbf{u}_1),
\qquad
\frac{\partial \mathbf{u}_2}{\partial t} = \mathbf{f}_2(V_2, \mathbf{u}_2),
$$
</div>

where, for $k = 1, 2$,

- $\chi_k$ and $C_{mk}$ are the surface-area-to-volume ratio and membrane
  capacitance of cell type $k$,
- $I_{\text{ion},k}$ and $\mathbf{f}_k$ come from the action potential model
  chosen for cell type $k$ at that point (the two cell types normally use
  different action potential models),
- $\boldsymbol{\sigma}_{ik}$ is the intracellular conductivity tensor of cell
  type $k$, and $\boldsymbol{\sigma}_e$ the extracellular conductivity tensor,
- $\chi_{\text{gap}}$ is the surface-area-to-volume ratio of the gap junctions
  between the two cell types, and $G_{\text{gap}}$ their conductance per unit
  area (mS/cm²), which can vary in space,
- $I_{\text{stim},k}$ is an intracellular stimulus applied to cell type $k$,
  $I_{\text{stim},e}$ an extracellular volume stimulus (all µA/cm³), and
  $I_{\text{total}}^{(\text{vol})} = I_{\text{stim},1} + I_{\text{stim},2} +
  I_{\text{stim},e}$ the net stimulus current.

As in the [bidomain model](/components/cardiac/bidomain/#equations), the third
equation is obtained by adding the current conservation equations for the
three spaces. The membrane and gap junction currents then cancel, leaving only
the net stimulus. Chaste uses one of two kinds of stimulus:

- **Intracellular stimuli** (the default), defined at each node by the two
  cell factories. As in the bidomain model, they act as transmembrane
  currents: the extracellular space implicitly receives $I_{\text{stim},e} =
  -(I_{\text{stim},1} + I_{\text{stim},2})$, so
  $I_{\text{total}}^{(\text{vol})} = 0$.
- **Extracellular stimuli**, defined by an extracellular stimulus factory (see
  [below](#extracellular-stimulation)). In this case the intracellular stimuli
  must be zero, so $I_{\text{total}}^{(\text{vol})} = I_{\text{stim},e}$.

The first two equations are parabolic and the third elliptic. Setting
$G_{\text{gap}} = 0$ decouples the two cell types except through the
extracellular space; if, in addition, one of the cell types is absent, the
model reduces to the standard bidomain model.

### Boundary conditions

As in the [bidomain
model](/components/cardiac/bidomain/#boundary-conditions), the boundary
conditions prescribe the current flux (per unit area) leaving each space,

<div>
$$
\mathbf{n} \cdot \left( \boldsymbol{\sigma}_{i1} \nabla (V_1 + \phi_e) \right) = I_{i1}^{(\text{surf})},
\qquad
\mathbf{n} \cdot \left( \boldsymbol{\sigma}_{i2} \nabla (V_2 + \phi_e) \right) = I_{i2}^{(\text{surf})},
\qquad
\mathbf{n} \cdot \left( \boldsymbol{\sigma}_e \nabla \phi_e \right) = I_e^{(\text{surf})}
\qquad \text{on } \partial\Omega.
$$
</div>

All three fluxes are zero by default (an insulated boundary). Non-zero values
can be set through a `BoundaryConditionsContainer`. With no Dirichlet
conditions, $\phi_e$ is only defined up to a constant, which is fixed either by
setting its average to zero (`SetNodeForAverageOfPhiZeroed()`), by fixing its
value at chosen nodes (`SetFixedExtracellularPotentialNodes()`), or by
grounding an electrode (see below).

### Extracellular stimulation

Unlike the standard `BidomainProblem` (without a bath), the extended bidomain
model allows an extracellular _volume_ stimulus $I_{\text{stim},e}$ to be
applied at chosen nodes, through a stimulus factory
(`SetExtracellularStimulusFactory()`). Intracellular stimuli cannot be used at
the same time. For the pure-Neumann problem to have a
solution, the total extracellular stimulus must integrate to zero (a
compatibility condition). The `ElectrodesStimulusFactory` takes care of this:
it applies a stimulus at pairs of electrodes, scaling the second electrode of
each pair so that no net current is injected, or optionally grounds the
second electrode.

## Spatial dimensions

`ExtendedBidomainProblem<DIM>` can be used in 1, 2 and 3 dimensions. Bath
simulations are not supported for the extended bidomain model.

## Numerical method

The method generalises that of the
[bidomain model](/components/cardiac/bidomain/#numerical-method): two cell
models are solved at every node, then a semi-implicit finite element
discretisation gives a symmetric $3 \times 3$ block linear system for
$(V_1, V_2, \phi_e)$ (interleaved node by node in the code)

<div>
$$
\begin{aligned}
&\begin{pmatrix}
\frac{\chi_1 C_{m1}}{\Delta t} M + K_{i1} & 0 & K_{i1} \\
0 & \frac{\chi_2 C_{m2}}{\Delta t} M + K_{i2} & K_{i2} \\
K_{i1} & K_{i2} & K_{i1} + K_{i2} + K_e
\end{pmatrix}
\begin{pmatrix}
\mathbf{V}_1^{n+1} \\ \mathbf{V}_2^{n+1} \\ \boldsymbol{\Phi}_e^{n+1}
\end{pmatrix}
\\
&=
\begin{pmatrix}
\frac{\chi_1 C_{m1}}{\Delta t} M \mathbf{V}_1^{n} - M \left( \chi_1 \mathbf{I}_{\text{ion},1}^{n} + \chi_{\text{gap}} \mathbf{G}_{\text{gap}} (\mathbf{V}_1^{n} - \mathbf{V}_2^{n}) + \mathbf{I}_{\text{stim},1}^{n} \right) + \mathbf{c}_1^{(\text{surf})} \\
\frac{\chi_2 C_{m2}}{\Delta t} M \mathbf{V}_2^{n} - M \left( \chi_2 \mathbf{I}_{\text{ion},2}^{n} + \chi_{\text{gap}} \mathbf{G}_{\text{gap}} (\mathbf{V}_2^{n} - \mathbf{V}_1^{n}) + \mathbf{I}_{\text{stim},2}^{n} \right) + \mathbf{c}_2^{(\text{surf})} \\
- M \mathbf{I}_{\text{total}}^{n} + \mathbf{d}
\end{pmatrix},
\end{aligned}
$$
</div>

where the products of nodal vectors are taken node by node. The ionic currents,
the gap junction current and the stimuli are treated explicitly (evaluated at
the previous timestep), so the matrix does not change between timesteps. The
vectors $\mathbf{c}_1^{(\text{surf})}$, $\mathbf{c}_2^{(\text{surf})}$ and
$\mathbf{d}$ hold the surface flux terms

<div>
$$
c^{(\text{surf})}_{k,j} = \int_{\partial\Omega} I_{ik}^{(\text{surf})} \psi_j \, \mathrm{d}S,
\qquad
d_j = \int_{\partial\Omega} \left( I_{i1}^{(\text{surf})} + I_{i2}^{(\text{surf})} + I_e^{(\text{surf})} \right) \psi_j \, \mathrm{d}S,
$$
</div>

as for the bidomain model.

## Running extended bidomain simulations

An `ExtendedBidomainProblem` is constructed with _two_ cell factories, one for
each cell type. The additional parameters are set on the problem object:

- `SetExtendedBidomainParameters(Am1, Am2, AmGap, Cm1, Cm2, Ggap)` sets
  $\chi_1$, $\chi_2$, $\chi_{\text{gap}}$, $C_{m1}$, $C_{m2}$ and
  $G_{\text{gap}}$;
- `SetIntracellularConductivitiesForSecondCell()` sets the conductivities of
  the second cell type (those of the first cell type, and the extracellular
  conductivities, are set through `HeartConfig` as usual);
- `SetGgapHeterogeneities()` lets $G_{\text{gap}}$ vary between regions of
  the domain; and
- `SetExtracellularStimulusFactory()` defines extracellular stimuli.

There is currently no user tutorial for the extended bidomain model; the
tests in `heart/test/extended_bidomain/` in the Chaste source code show how it
is used.

### References

- Buist ML, Poh YC (2010). An extended bidomain framework incorporating
  multiple cell types. _Biophysical Journal_ 99(1):13--18.
  [doi:10.1016/j.bpj.2010.03.054](https://doi.org/10.1016/j.bpj.2010.03.054)
- Corrias A, Pathmanathan P, Gavaghan DJ, Buist ML (2012). Modelling tissue
  electrophysiology with multiple cell types: applications of the extended
  bidomain framework. _Integrative Biology_ 4(2):192--201.
  [doi:10.1039/c2ib00100d](https://doi.org/10.1039/c2ib00100d)


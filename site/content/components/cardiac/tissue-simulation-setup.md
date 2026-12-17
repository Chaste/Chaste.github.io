---
title: "Setting up cardiac tissue simulations"
description: "Meshes, fibres, conductivities, stimuli, heterogeneities, drug block, output and post-processing for cardiac tissue simulations in Chaste"
draft: false
images: []
toc: true
layout: "single"
---

This page describes the inputs and outputs that are common to all cardiac
tissue simulations in Chaste, whichever model
([monodomain](/components/cardiac/monodomain/),
[bidomain](/components/cardiac/bidomain/),
[bidomain with bath](/components/cardiac/bidomain-with-bath/),
[extended bidomain](/components/cardiac/extended-bidomain/) or
[electromechanics](/components/cardiac/electromechanics/)) is being solved.
Most of these options can be set either in C++ (usually through the
`HeartConfig` singleton and a cell factory) or in the XML parameters file of
the [cardiac executable](/docs/user-tutorials/cardiac-executable/).

## Units

Cardiac Chaste uses the following units throughout: length in **cm**, time in
**ms**, voltage in **mV**, conductivity in **mS/cm**, surface-area-to-volume
ratio in **cm⁻¹**, capacitance in **µF/cm²**, and stimulus currents in
**µA/cm³** (volume stimuli in tissue) or **µA/cm²** (surface fluxes, single
cells). Meshes given in other length units need to be scaled.

## Meshes

Chaste works with unstructured simplicial meshes (line segments, triangles,
tetrahedra), which can be

- read from file: Triangle/TetGen format (`.node`, `.ele`, `.face` files, in
  ASCII or binary), as well as Memfem, Gmsh, VTK and Femlab formats;
- generated for simple geometries: strands, rectangles and cuboid slabs
  (e.g. `ConstructRegularSlabMesh()`, or `<Slab>` in the XML file).

For large meshes, a `DistributedTetrahedralMesh` is used so that each process
only stores its own part of the mesh. Element _attributes_ (integer labels
stored with each element) are used to label different tissue regions, or tissue
and bath. See the [MeshConvert
tutorial](/docs/user-tutorials/cardiac-executable/meshconvert/) for converting
between formats.

## Fibre directions and conductivity tensors

Cardiac tissue conducts faster along the myocyte (fibre) direction than across
it. Conductivity tensors are therefore built from principal conductivities and
local directions:

<div>
$$
\boldsymbol{\sigma} = \sigma_l \, \mathbf{f} \mathbf{f}^T + \sigma_t \, \mathbf{s} \mathbf{s}^T + \sigma_n \, \mathbf{n} \mathbf{n}^T,
$$
</div>

where $\mathbf{f}$, $\mathbf{s}$ and $\mathbf{n}$ are the fibre, sheet and
sheet-normal unit vectors. Fibre information is supplied per element:

- **orthotropic** (`.ortho` file): fibre, sheet and normal directions for every
  element (`OrthotropicConductivityTensors`);
- **axisymmetric** (`.axi` file): just the fibre direction for every element,
  with equal conductivity in all cross-fibre directions, $\boldsymbol{\sigma} =
  \sigma_t \mathbf{I} + (\sigma_l - \sigma_t) \mathbf{f} \mathbf{f}^T$
  (`AxisymmetricConductivityTensors`);
- **none**: fibres are aligned with the $x$-axis (and sheets with the
  $xy$-plane).

`StreeterFibreGenerator` can generate a rule-based fibre field for a
ventricular mesh, given its epicardial and endocardial surfaces.

Conductivities can be made spatially heterogeneous by specifying different
values in cuboid or ellipsoid regions (`SetConductivityHeterogeneities()`, or
`<ConductivityHeterogeneities>` in XML), or arbitrarily per element in code by
supplying an `AbstractConductivityModifier`.

## Choosing action potential models

The [action potential model](/components/cardiac/single-cell-models/) at
each node is chosen by a _cell factory_, a subclass of
`AbstractCardiacCellFactory` that implements
`CreateCardiacCellForTissueNode(pNode)`. This makes it easy to use different
action potential models, or the same model with different parameters, in
different parts of the tissue -- for example to represent transmural, apex-base
or atrial/ventricular differences, ischaemic regions or scar. Chaste provides
ready-made factories such as `PlaneStimulusCellFactory` (one action potential
model everywhere, stimulated on one face) and `HeartConfigRelatedCellFactory`
(used by the cardiac executable, driven by the XML file).

In the cardiac executable, cell heterogeneity can be specified by

- choosing the action potential model in particular cuboid or ellipsoid regions;
- setting any annotated action potential model parameter in a region
  (`<SetParameter>`);
- defining epicardial, mid-myocardial and endocardial layers (by fraction of
  wall thickness, using `HeartGeometryInformation` to compute distances to the
  surfaces), with scaling factors for $G_{Ks}$, $G_{Kr}$ and $I_{to}$.

## Stimuli

Intracellular stimuli are attached to the action potential models at chosen
nodes by the cell factory, using any of the stimulus functions described on the
[action potential models
page](/components/cardiac/single-cell-models/#stimulus-protocols) (single
pulses, regular pacing, S1-S2 protocols, ...). In tissue the stimulus magnitude
is per unit volume (µA/cm³); a negative stimulus depolarises. In the XML file,
stimuli are applied in cuboid or ellipsoid regions with a given strength,
duration, delay and (optionally) period.

Extracellular stimuli are described on the [bidomain with
bath](/components/cardiac/bidomain-with-bath/#electrodes) and [extended
bidomain](/components/cardiac/extended-bidomain/#extracellular-stimulation)
pages.

## Drug block

The effect of ion channel blocking drugs is usually modelled by scaling the
maximal conductance $g_j$ of each affected channel $j$ according to a
Hill-type concentration-response curve

<div>
$$
g_j = \frac{g_{j,\text{control}}}{1 + \left( [D] / \text{IC}_{50,j} \right)^{h_j}},
$$
</div>

where $[D]$ is the drug concentration, $\text{IC}_{50,j}$ the concentration that
halves the current and $h_j$ the Hill coefficient. In code this is done by
setting the relevant (annotated) conductance parameter on each action potential
model; the cardiac executable does it automatically from the `<ApplyDrug>`
element. See the [DrugAction
tutorial](/docs/user-tutorials/cardiac-executable/drugaction/).

## Output

Results are written in parallel to [HDF5](https://www.hdfgroup.org/) files
containing $V$ (and $\phi_e$, and any extra requested action potential model
variables) at every node and printing time. Conversion to visualisation formats
can be enabled through `HeartConfig` (e.g. `SetVisualizeWithVtk(true)`) or
`<OutputVisualizer>` in XML:

- VTK (`.vtu`) and parallel VTK, for
  [ParaView](/docs/user-guides/visualisation-guides/paraview-for-cardiac/);
- [Meshalyzer](/docs/user-guides/visualisation-guides/using-meshalyzer/); and
- [Cmgui](/docs/user-guides/visualisation-guides/using-cmgui/).

Output can be restricted to a subset of nodes (`SetOutputNodes()`), which
greatly reduces file sizes for large simulations.

## Post-processing

Chaste can compute standard electrophysiological measures from the results at
every node, either in code (`PropagationPropertiesCalculator`,
`CellProperties`) or by requesting them in the `<PostProcessing>` section of the
XML file:

- action potential duration (APD) maps, at any percentage repolarisation and
  threshold;
- activation (upstroke time) maps;
- maximum upstroke velocity maps;
- conduction velocity maps, relative to a chosen origin node; and
- pseudo-ECGs, computed at given electrode positions $\mathbf{x}^\prime$ as
  (Gima & Rudy, 2002)

<div>
$$
\phi(\mathbf{x}') = \int_{\Omega} -D \, \nabla V \cdot \nabla \left( \frac{1}{r} \right) \mathrm{d}\Omega,
\qquad r = \lVert \mathbf{x} - \mathbf{x}' \rVert,
$$
</div>

with $D$ a diffusion coefficient. (In bath simulations the extracellular
potential in the bath can be recorded directly instead.)

## Checkpointing

Long simulations can be checkpointed (saved to disk) at regular intervals and
restarted later -- possibly with altered parameters, or on a different number of
processes (`CardiacSimulationArchiver`). See the [checkpointing
tutorial](/docs/user-tutorials/cardiaccheckpointingandrestarting/) and its
[cardiac executable
equivalent](/docs/user-tutorials/cardiac-executable/checkpointingandrestarting/).

## Tutorials

- [Cardiac executable tutorials](/docs/user-tutorials/cardiac-executable/),
  including
  [heterogeneities](/docs/user-tutorials/cardiac-executable/heterogeneousexample/),
  [fibre
  definitions](/docs/user-tutorials/cardiac-executable/usingfibredefinitions/),
  [S1-S2 protocols](/docs/user-tutorials/cardiac-executable/s1s2protocol/) and
  [drug action](/docs/user-tutorials/cardiac-executable/drugaction/).
- [Visualising with ParaView](/docs/user-tutorials/visualizingwithparaview/).

### References

- Gima K, Rudy Y (2002). Ionic current basis of electrocardiographic waveforms:
  a model study. _Circulation Research_ 90(8):889--896.
  [doi:10.1161/01.res.0000016960.61087.86](https://doi.org/10.1161/01.res.0000016960.61087.86)


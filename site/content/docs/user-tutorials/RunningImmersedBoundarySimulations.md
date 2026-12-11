---
title : "Running Immersed Boundary Simulations"
summary: "Example showing how to create and run an immersed boundary simulation in Chaste"
draft: false
images: []
toc: true
---
This tutorial is automatically generated from [TestRunningImmersedBoundarySimulationsTutorial.hpp](https://github.com/Chaste/Chaste/blob/develop/cell_based/test/tutorial/TestRunningImmersedBoundarySimulationsTutorial.hpp) at revision [b0504eaff3ed](https://github.com/Chaste/Chaste/commit/b0504eaff3ed341d8727aa9f35dc57e09cf9048e). Note that the code is given in full at the bottom of the page.
## Example showing how to create and run an immersed boundary simulation in Chaste

We create a simple palisade of cells with a basement membrane, and see how to:
 * set the initial conditions;
 * change the cell-level properties.
 
### The test

We begin by including the necessary header files.

Required for the test environment

```cpp
#include <cxxtest/TestSuite.h>
#include "AbstractCellBasedTestSuite.hpp"
```

Required for core elements of the Chaste simulation environment

```cpp
#include "CellsGenerator.hpp"
#include "DifferentiatedCellProliferativeType.hpp"
#include "OffLatticeSimulation.hpp"
#include "SmartPointers.hpp"
#include "UniformCellCycleModel.hpp"
```

Required for the immersed boundary functionality

```cpp
#include "ImmersedBoundaryLinearInteractionForce.hpp"
#include "ImmersedBoundaryCellPopulation.hpp"
#include "ImmersedBoundaryLinearMembraneForce.hpp"
#include "ImmersedBoundaryMesh.hpp"
#include "ImmersedBoundarySimulationModifier.hpp"
#include "ImmersedBoundaryPalisadeMeshGenerator.hpp"
```

Required for setting up the numerical method

```cpp
#include "NoNumericalMethod.hpp"
#include <boost/make_shared.hpp>
```

This test is never run in parallel

```cpp
#include "FakePetscSetup.hpp"
```

In Chaste, every simulation is run as a 'test', and here we define a test class which inherits from
`AbstractCellBasedTestSuite`. The class `AbstractCellBasedTestSuite` sets up various parameters for us.  Of
particular use is that `RandomNumberGenerator` is re-seeded with zero.  This means any random numbers generated
(for instance, random variation in cell size) is reproducible from one simulation to the next.

```cpp
class TestRunningImmersedBoundarySimulationsTutorial : public AbstractCellBasedTestSuite
{
public:
```

## Simulation - a basic immersed boundary simulation

Immersed boundary methods simulate two-way coupled cell-fluid interactions. They can be used to model
cells within fluids, and fluids within cells. The chaste implementation supports multiple fluid sources,
cell wall shape changes, laminas, leaky laminas and biological noise.

In this simulation, we create an immersed boundary framework with a palisade of cells. The cells have a slight
variation in size, and a basement membrane is included. Each cell in the simulation is assigned a basic
cell-cycle model; no proliferation occurs.

```cpp
    void TestImmersedBoundaryPalisadeSimulation()
    {
```

The first thing we define is a 2D (specified by the <2,2>) mesh. This holds spatial information of the
simulation, including that of the underlying fluid grid as well as the location of cell boundary-points. To
create this we use an `ImmersedBoundaryPalisadeMeshGenerator`. The parameters are, in order:
 * 5: number of cells in the palisade
 * 100: number of boundary points in each cell
 * 0.2: 'superellipse' exponent which determines initial cell shape; 1.0 is an ellipse, 0.0 a rectangle
 * 2.0: the initial aspect ratio of each cell; they start twice as high as their width
 * 0.15: the proportion of random variation in cell heights
 * true: whether the mesh should contain a basement membrane

```cpp
        ImmersedBoundaryPalisadeMeshGenerator gen(5, 100, 0.2, 2.0, 0.15, true);
        ImmersedBoundaryMesh<2,2>* p_mesh = gen.GetMesh();
```

We now generate a collection of cells. We do this by using a `CellsGenerator` and we specify the
proliferative behaviour of the cell by choosing a `CellCycleModel`. Here we choose an
`UniformCellCycleModel` which does not allow proliferation. For an immersed boundary
simulation we need as may cells as elements in the mesh.

```cpp
        std::vector<CellPtr> cells;
        MAKE_PTR(DifferentiatedCellProliferativeType, p_diff_type);
        CellsGenerator<UniformCellCycleModel, 2> cells_generator;
        cells_generator.GenerateBasicRandom(cells, p_mesh->GetNumElements(), p_diff_type);
```

We now create a `CellPopulation` object (passing in the mesh and cells) to connect the mesh and the cells
together. Here we use an `ImmersedBoundaryCellPopulation` and the dimension is <2>.

```cpp
        ImmersedBoundaryCellPopulation<2> cell_population(*p_mesh, cells);
```

We now create an `OffLatticeSimulation` object and pass in the `CellPopulation`. We also set some
options for the simulation like output directory, output multiple (so we don't visualize every timestep),
and end time.
Additionally, immersed boundary populations manage their own node position updates, so we
use `NoNumericalMethod` to delegate entirely to the cell population.

```cpp
        OffLatticeSimulation<2> simulator(cell_population);
        simulator.SetNumericalMethod(boost::make_shared<NoNumericalMethod<2,2> >());

        double dt = 0.01;
        simulator.SetOutputDirectory("TestImmersedBoundaryDemoTutorial");
        simulator.SetDt(dt);
        simulator.SetSamplingTimestepMultiple(10);
```

We use a short `end_time` here to keep automated testing fast. **To see the palisade relax into
a more realistic equilibrium shape, change this to `100.0 * dt`.**

```cpp
        double end_time = 30.0 * dt;
        simulator.SetEndTime(end_time);
```

All of the machinery for the immersed boundary method is handled in the following `SimulationModifier`.
Here, we create a 'shared pointer' to an `ImmersedBoundarySimulationModifier` object and pass it to the
`OffLatticeSimulation`.

```cpp
        MAKE_PTR(ImmersedBoundarySimulationModifier<2>, p_main_modifier);
        simulator.AddSimulationModifier(p_main_modifier);
```

We now associate an `ImmersedBoundaryLinearMembraneForce` and
`ImmersedBoundaryLinearInteractionForce` to the `SimulationModifier` which
handles the membrane elasticity forces.  These are created in a similar manner as above.

```cpp
        MAKE_PTR(ImmersedBoundaryLinearMembraneForce<2>, p_boundary_force);
        p_main_modifier->AddImmersedBoundaryForce(p_boundary_force);
        p_boundary_force->SetElementSpringConst(0.5 * 1e8);
        p_boundary_force->SetLaminaSpringConst(1.0 * 1e8);

        MAKE_PTR(ImmersedBoundaryLinearInteractionForce<2>, p_cell_cell_force);
        p_main_modifier->AddImmersedBoundaryForce(p_cell_cell_force);
        p_cell_cell_force->SetSpringConst(1.0 * 1e6);
```

Finally we call the `Solve` method on the simulation to run the simulation. (The check after
`Solve()` is for test purposes only and is not part of this tutorial: it confirms that the
simulation reached the requested end time.)

```cpp
        simulator.Solve();
        TS_ASSERT_DELTA(SimulationTime::Instance()->GetTime(), end_time, 1e-10);
    }
};
```

## Full code

```cpp
#include <cxxtest/TestSuite.h>
#include "AbstractCellBasedTestSuite.hpp"

#include "CellsGenerator.hpp"
#include "DifferentiatedCellProliferativeType.hpp"
#include "OffLatticeSimulation.hpp"
#include "SmartPointers.hpp"
#include "UniformCellCycleModel.hpp"

#include "ImmersedBoundaryLinearInteractionForce.hpp"
#include "ImmersedBoundaryCellPopulation.hpp"
#include "ImmersedBoundaryLinearMembraneForce.hpp"
#include "ImmersedBoundaryMesh.hpp"
#include "ImmersedBoundarySimulationModifier.hpp"
#include "ImmersedBoundaryPalisadeMeshGenerator.hpp"

#include "NoNumericalMethod.hpp"
#include <boost/make_shared.hpp>

#include "FakePetscSetup.hpp"

class TestRunningImmersedBoundarySimulationsTutorial : public AbstractCellBasedTestSuite
{
public:
    void TestImmersedBoundaryPalisadeSimulation()
    {
        ImmersedBoundaryPalisadeMeshGenerator gen(5, 100, 0.2, 2.0, 0.15, true);
        ImmersedBoundaryMesh<2,2>* p_mesh = gen.GetMesh();

        std::vector<CellPtr> cells;
        MAKE_PTR(DifferentiatedCellProliferativeType, p_diff_type);
        CellsGenerator<UniformCellCycleModel, 2> cells_generator;
        cells_generator.GenerateBasicRandom(cells, p_mesh->GetNumElements(), p_diff_type);

        ImmersedBoundaryCellPopulation<2> cell_population(*p_mesh, cells);

        OffLatticeSimulation<2> simulator(cell_population);
        simulator.SetNumericalMethod(boost::make_shared<NoNumericalMethod<2,2> >());

        double dt = 0.01;
        simulator.SetOutputDirectory("TestImmersedBoundaryDemoTutorial");
        simulator.SetDt(dt);
        simulator.SetSamplingTimestepMultiple(10);
        double end_time = 30.0 * dt;
        simulator.SetEndTime(end_time);

        MAKE_PTR(ImmersedBoundarySimulationModifier<2>, p_main_modifier);
        simulator.AddSimulationModifier(p_main_modifier);

        MAKE_PTR(ImmersedBoundaryLinearMembraneForce<2>, p_boundary_force);
        p_main_modifier->AddImmersedBoundaryForce(p_boundary_force);
        p_boundary_force->SetElementSpringConst(0.5 * 1e8);
        p_boundary_force->SetLaminaSpringConst(1.0 * 1e8);

        MAKE_PTR(ImmersedBoundaryLinearInteractionForce<2>, p_cell_cell_force);
        p_main_modifier->AddImmersedBoundaryForce(p_cell_cell_force);
        p_cell_cell_force->SetSpringConst(1.0 * 1e6);

        simulator.Solve();
        TS_ASSERT_DELTA(SimulationTime::Instance()->GetTime(), end_time, 1e-10);
    }
};
```

The Cahn-Hilliard solver is located in the MainSource directory. It solves the PDE currently with zero velocity on an adaptively refined/coarsened mesh. The elements used are Q_2 for both the phase and chemical potential. It is a single class which encapsulates all of the necessary components to solve the system using the deal.II library. As with all deal.II based solvers, the program has the following execution steps:

1) Initialize the mesh, DoFs, and interpolate the IC onto the solution variable. This is done in the method initializeSystemAndRefineInitialData(). An additional step done here is that the initial mesh is adaptively refined/coarsened a set number of iterations. This is done to ensure that the interface is adequately resolved by the FEM solution. The adaptive refinement/coarsening procedure is described in Section 3.1 of Final.pdf.
2) Assemble the system matrices, corresponding right hand sides, and preconditioners. These steps are accomplished by the methods: assembleCHMassAndStiffnessMatrices(), createCHPhaseMatrixAndPreconditioner(), and assembleCHRHS().
3) Numerically solve the system. This is accomplished by the methods: createCHPhaseReducedRHS(), solveCHPhase(), and createCHChemicalPotentialReducedRHS().
4) Output the solution and increase the timestep. Then repeat.

For detailed information on the numerical procedure for solving the Cahn-Hilliard system refer to section 3.2 of Final.pdf.

In order to modify the Cahn-Hilliard solver to work with a different initial condition, model parameters, or different forcing functions only a specific set of methods must be altered, i.e. most of the above classes just mentioned should remain unchanged. The methods to altering these are listed below:

1) To change the initial condition, the method PhaseInitialCondition<dim>::value() must be altered to return the appropriate initial condition at the given point p. Due to the formulation of the numerical scheme, the chemical potential does not require an initial condition and thus, only the phase needs to be specified. The current initial condition programmed is a flat profile of height .06. 

2) To change the model parameters, the constructor for the CahnHilliardEquation object must be altered. The parameters that can be altered are
* eps - The interface thickness. This value dictates the thickness of the interface, so lower values may require for the mesh to have higher levels of maximum refinement in order to resolve the interface.
* gamma - The (constant) mobility is a physical parameter.
* eta - The stabilization parameter for the convex-concave splitting. This value is loosely dependent on the interface thickness and based on my testing should be at least 1e-3 times eps. If eta is not small enough, the solution may not converge.
* numTimeSteps - The number of iterations of backward euler to perform.
* finalTime - The final time of the simulation.
* maxInitialDataRefinement - The number of adaptive refinement/coarsening iterations to perform on the initial mesh based on the given initial condition.
* maxMeshRefinement - The maximum number of times that a given element can be refined. As previously mentioned, this value is dependent on the interface thickness eps.

3) To change the forcing functions for either the Phase equation or the Chemical Potential equation, modify the methods PhaseForcingFunction<dim>::value() or ChemicalPotentialForcingFunction<dim>::value(). These methods return the value of the appropriate forcing function at a given point p. For example, take a look at the implementation given in CahnHilliardUnitTest3 in the testing folder. It computes the forcing function to force a particular solution for the phase. To run without a forcing function, simply have the method return 0.

4) Update the filepath in the outputPhase() method to an output folder on your system. This folder is where the solution will be outputted.

5) The configuration of the initial mesh can be altered by changing the function CahnHilliardEquation<dim>::initializeMesh(). The current function created a rectangular mesh at the coordinates (0,0), (0,0.6), (1,0.6), (1,0) with 10 elements in the x-direction and 6 elements in y-direction. For examples of other meshes, please refer to the deal.II tutorials.

Finally, after making the above modifications to match the simulation you want to run, do the following. Include the .h file, then instantiate the object and call the run method, i.e.
`

    #include "../inc/CahnHilliardEquation.h"
    int main(int argc, char *argv[]){
        using namespace dealii;
    
        Utilities::MPI::MPI_InitFinalize mpi_initialization(argc, argv);
    
        CahnHilliardEquation<2> CHEq;
        CHEq.run();
    }
`
Then compile with cmake and run as usual. The output of the phase and chemical potential can then be viewed using programs such as visit or paraview.

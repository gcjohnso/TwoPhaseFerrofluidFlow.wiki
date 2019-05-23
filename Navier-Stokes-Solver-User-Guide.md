The Navier-Stokes solver is located in the MainSource directory. It solves the standard Navier-Stokes system (i.e. without any magnetization or capillary forces) on a mesh that has been globally refined a set number of times. The elements used are Q_2^dim for the velocity and Q_1 for the pressure. It is a single class which encapsulates all of the necessary components to solve the system using the deal.II library. As with all deal.II based solvers the program has the following execution steps:
1) Initialize the mesh, DoFs, and interpolate the IC onto the solution variable. This is done in the methods initializeMesh() and initializeNSDoF().
2) Assemble the system matrices, corresponding right hand sides, and preconditioners. These steps are accomplished by the methods: assembleSchurComplementPreconditioner() and assembleNSMatrix()
3) Numerically solve the system. This is accomplished by the methods: initializeAMGPreconditioner() and solveNS().
4) Output the solution and increase the timestep. Then repeat.

For detailed information on the numerical procedure for solving the Cahn-Hilliard system refer to section 3.3 of Final.pdf.

In order to modify the Navier-Stokes solver to work with a different initial condition, different dirichlet boundary conditions, model parameters, or different forcing functions only a specific set of methods must be altered, i.e. most of the above classes just mentioned should remain unchanged. The methods to altering these are listed below:

1) To change the initial condition, the method VelocityInitialCondition<dim>::value() must be altered to return the appropriate initial condition of the velocity at the given point p. Due to the formulation of the numerical scheme, the pressure does not require an initial condition and thus, only the velocity needs to be specified. The current initial condition programmed is 0.

2) To change the value of the dirichlet boundary conditions, the method NSBoundaryValues<dim>::value() must be altered to return the appropriate boundary condition of the velocity at the given point p. Again, due to the formulation of the PDE, the pressure does not have a prescribed boundary condition and thus, only the velocity needs to be specified. The current boundary is programmed to return 0 as this implements the no-slip condition.

3) To change the model parameters, the constructor for the NavierStokesEquation object must be altered. The parameters that can be altered are
* mu - The scalar coefficient of the magnetic force is a physical parameter.
* lambda - The scalar coefficient of the capillary force is a physical parameter.
* nu_w - The viscosity of the non-magnetic fluid is a physical parameter.
* nu_f - The viscosity of the magnetic fluid is a physical parameter.
* numTimeSteps - The number of iterations of backward euler to perform.
* finalTime - The final time of the simulation.
* globalRefinementLevel - The number of global refinements that the mesh will undergo.

4) To change the forcing function for the velocity, modify the method NSVelcoityForcingFunction<dim>::vector_value_list() to return the vector value of the solution at each point p. The current implementation returns the forcing function to force a particular velocity/pressure solution (this is the same one used for the unit test).

5) Update the filepath in the outputPhase() method to an output folder on your system. This folder is where the solution will be outputted.

6) The shape/location of the mesh can be altered by changing the function NavierStokesEquation<dim>::initializeMesh(). The current function creates the square mesh [0,1]^2. For examples of other meshes, please refer to the deal.II tutorials or the documentation for GridGenerator.

Finally, after making the above modifications to match the simulation you want to run, do the following. Include the .h file, then instantiate the object and call the run method, i.e.
`

    #include "../inc/NavierStokesEquation.h"
    int main(int argc, char *argv[]){
        using namespace dealii;
    
        Utilities::MPI::MPI_InitFinalize mpi_initialization(argc, argv);
    
        NavierStokesEquation<2> NSEq;
        NSEq.run();
    }
`
Then compile with cmake and run as usual. The output of the velocity and pressure can then be viewed using programs such as visit or paraview.

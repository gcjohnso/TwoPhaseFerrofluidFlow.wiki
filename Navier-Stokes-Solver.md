The Navier-Stokes solver is located in the MainSource directory. It is a single class which encapsulates all of the necessary components to solve the system using the deal.II library. As with all deal.II based solvers the program has the following execution steps:
1) Initialize the mesh, DoFs, and interpolate the IC onto the solution variable. This is done in the methods initializeMesh() and initializeNSDoF().
2) Assemble the system matrices, corresponding right hand sides, and preconditioners. These steps are accomplished by the methods: assembleSchurComplementPreconditioner() and assembleNSMatrix()
3) Numerically solve the system. This is accomplished by the methods: initializeAMGPreconditioner() and solveNS().
4) Output the solution and increase the timestep. Then repeat.

For detailed information on the numerical procedure for solving the Cahn-Hilliard system refer to section 3.3 of Final.pdf.

In order to modify the Navier-Stokes solver to work with a different initial condition, different dirichlet boundary conditions, model parameters, or different forcing functions only a specific set of methods must be altered, i.e. most of the above classes just mentioned should remain unchanged. The methods to altering these are listed below:

1) To change the initial condition, the method VelocityInitialCondition<dim>::value() must be altered to return the appropriate initial condition of the velocity at the given point p. Due to the formulation of the numerical scheme, the pressure does not require an initial condition and thus only the velocity needs to be specified. The current initial condition programmed is 0, which is the value of the forced solution 
`

    f_x(x,y,t) = -sin(t) * 2 * PI * sin(PI*x) * sin(PI*x) * sin(PI*y) * cos(PI*y)

    f_y(x,y,t) = sin(t) * 2 * PI * sin(PI*x) * cos(PI*x) * sin(PI*y) * sin(PI*y)

`
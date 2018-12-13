The AppliedMagnetizingField class provides functionality for describing the applied magnetizing field given a configuration of the location and direction of magnetic dipoles and a corresponding intensity. The specific formulas for the applied magnetizing field are given in equation (6) in the Final.pdf file located in the LatexDocumentation folder. Currently, constant and linear intensities are supported. The class uses a comma separated value configuration file of the following format to describe the :
1) The first line describes the start intensity, the start time, the end intensity, and end time for the intensity of the magnetic dipoles.
2) Each following line describes the x location, y location, x direction, and y direction of each magnetic dipole.

An example is presented below describing a 3 evenly spaced magnetic dipoles pointing in the positive y direction. The intensity start at 0 and linearly grows to be 100 at time 10.
`0,0,100,10
1,1,0,1
2,1,0,1
3,1,0,1`
0,0,100,10
1,1,0,1
2,1,0,1
3,1,0,1
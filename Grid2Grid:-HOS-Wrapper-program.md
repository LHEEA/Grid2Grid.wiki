Any reference to this library should be done to the manual _"Grid2Grid : HOS Wrapper Program. YoungMyung Choi, Maite Gouin, Guillaume Ducrozet, Benjamin Bouscasse and Pierre Ferrant" also available at https://arxiv.org/abs/1801.00026 
	
A HOS wrapper program called _Grid2Grid _is developed for the nonlinear wave simulation of numerical solvers. Most of data and functionality is encapsuled as a class to be easily used and maintained. _Grid2Grid_ generates dynamic linked library as an independent package to be called and easily used in other languages. 
	
The post processing of HOS is also possible by using _Grid2Grid_. Included post processing program is called _postGrid2Grid_.
	
_Grid2Grid_ is validated using the code _foamStar _based on standard multiphase solver of OpenFOAM and also with an experiment. In the experiment, waves corresponding to 1000 year return period in Gulf of Mexico are generated. The wave elevation is measured at the wave breaking position expected by HOS wave theory and compared with the results of the simulation. Good agreement is shown between the measurement and the numerical solutions and the nonlinear wave phenomenon is observed both in experiment and in simulation. 
	
This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License.

The bibtex entry for this wrapper is:

@ARTICLE{2018arXiv180100026C, \\
   author = {{Choi}, Y. and {Gouin}, M. and {Ducrozet}, G. and {Bouscasse}, B. and 
	{Ferrant}, P.},

    title = "{Grid2Grid : HOS Wrapper Program for CFD solvers}",

  journal = {ArXiv e-prints},

archivePrefix = "arXiv",

   eprint = {1801.00026},

 primaryClass = "physics.flu-dyn",

 keywords = {Physics - Fluid Dynamics},

     year = 2018,

    month = dec,

   adsurl = {http://adsabs.harvard.edu/abs/2018arXiv180100026C},

  adsnote = {Provided by the SAO/NASA Astrophysics Data System}

}


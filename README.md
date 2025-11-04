# nanoporeMD

Master's laboratory work for Nanobiomodelling course. Here're output files from MD computations and their analysis. 

During the lab, the following steps were made: 
- Build atomic STRUCTURE and TOPOLOGY of the nanopore sensing device 
    which is made of 3 elements: a single-layer MoS2 nanoporous membrane, a peptide made of sequence AADAAR,
    an electrolyte made of water molecules & 1M KCl. 
- Simulate the translocation of the peptide through SL-MoS2 nanopore using GROMAX. 
    Beforehand, ensure that the system has no steric clashes or inappropriate geometry and get a reasonable starting point. 
    The final output is the TRAJECTORY of the coordinates (x,y,z) each atom at each timestep.
- Perform analysis of the MD simulation. 
    From the MD trajectory, we are interested in 3 TIME SERIES: 1) the ionic current recorded during the
    simulation, 2) the position of the peptide and 3) the position of each residue of the peptide.

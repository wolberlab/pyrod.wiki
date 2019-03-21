PyRod analyzes the protein environment of water molecules in molecular dynamics simulations to characterize the binding pocket of proteins. An extensive review on the importance of water molecules in ligand binding can be found [here](https://pubs.acs.org/doi/10.1021/acs.jmedchem.7b00057).

# Input data

MD simulations can be generated with your favorite MD simulation package. PyRod supports the four major force fields OPLS, GROMACS, AMBER and CHARMM. Also the water model is up to you. Using replicas is strongly recommended ([importance of replicas paper](https://pubs.acs.org/doi/10.1021/acs.jctc.8b00391)). After simulation you need to prepare the MD simulation, i.e. centering the protein in the water box and aligning the protein. VMD allows for both by first running the following command in the Tk console:

`pbc wrap -centersel protein -center com -compound res -all`

Then you can use the RMSD trajectory tool to align the protein. In the helper directory are files to automate this procedure.



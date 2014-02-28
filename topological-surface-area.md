The public tpsa function computes the topological surface area for an input molecule.  It uses a
table of atomic surface areas and atomic smarts pattens.  The function consists solely of the following SQL statement:

```
Select sum(atom_psa*rdkit.count_matches($1,smarts)) from tpsa;
```

1. The rdkit.rdmol call parses the input smiles into a rdmol
2. The rdkit.count matches uses the atomic_smarts column of the amw table to return how many of each type of atom occurs in the structure.
3. The (built-in)sum aggregate function sums up the average atomic weights stored in the atomic_weight column of the amw table.

For description of the methodology see:
P. Ertl, B. Rohde, P. Selzer, _Fast Calculation of Molecular Polar Surface Area as a Sum of Fragment-based Contributions and Its Application to the Prediction of Drug Transport Properties_, J.Med.Chem. 43, 3714-3717, 2000
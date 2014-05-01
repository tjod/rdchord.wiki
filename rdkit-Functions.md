These are the functions that comprise the rdchord extension to PostgreSQL.  They
typically reside in the rd schema and are called as in this example:
```
Select rd.smiles_to_molfile('BrCOCc1ccc(F)cc1');
```


Function            | Returns                    | Input Arguments                                       | Description
--------------------|----------------------------|-------------------------------------------------------|------------------------------------
 contains           | boolean                    | bit, bit                                              | return true if first bit string contain all the bits of second
 count_matches      | integer                    | rdmol bytea, sma text                                 | return number of times input binary rdmol in arg#1 matches input smarts in arg#2
 fp                 | bit                        | rdmol bytea                                           | return default-sized fingerprint of input binary rdmol
 fp                 | bit                        | rdmol bytea, fpsize integer                           | return flexibly-sized fingerprint of input binary rdmol
 fp                 | bit                        | smi text                                              | return default-sized fingerprint of input smiles
 fp                 | bit                        | smi text, fpsize integer                              | return flexibly-sized fingerprint of input smiles
 fpbits             | integer[]                  | rdmol bytea                                           | return fingerprint bits of input binary rdmol
 fpbits             | integer[]                  | rdmol bytea, fpsize integer                           | return flexibly-sized fingerprint bits of input binary rdmol
 fpbits             | integer[]                  | smi text                                              | return default-sized fingerprint bits of input smiles
 fpbits             | integer[]                  | smi text, fpsize integer                              | return flexibly-sized fingerprint bits of input smiles
 graph              | text                       | rdmol bytea                                           | return graph of input smiles, i.e. atom symbols and connectivity with all bond orders set to one, followed by H atom count.  useful for comparing tautomers
 impsmiles          | text                       | rdmol bytea                                           | return implicit-H smiles of input smiles
 impsmiles          | text                       | rdmol bytea, keepiso boolean                          | return implicit-H smiles of input smiles, with isomeric atoms optionally preserved
 inchi              | text                       | rdmol bytea                                           | return inchi of input binary rdmol
 inchikey           | text                       | rdmol bytea                                           | return inchikey of input binary rdmol
 isosmiles          | text                       | rdmol bytea                                           | return canonical isomeric smiles of input binary rdmol
 keksmiles          | text                       | rdmol bytea                                           | return kekule smiles of input binary rdmol
 list_match         | integer[]                  | rdmol bytea, sma text, imatch integer, istart integer | return array of atoms of input binary rdmol in arg#1 matching input smarts in arg#2. arg#3 indicates which match. arg#4 indicates index of first atom, typically 1 or 0
 list_matches       | integer[]                  | bytea, text                                           | return array of atoms of input bindary rdmol in arg#1 in first match of input smarts in arg#2. same as list_matches($1, $2, 1, 0)
 list_matches       | integer[]                  | bytea, text, integer                                  | return array(s) of atoms of input bindary rdmol in arg#1 matching input smarts in arg#2. arg#3 indicates which match. same as list_matches($1, $2, $3, 0)
 list_matches       | integer[]                  | rdmol bytea, sma text, imatch integer, istart integer | return array(s) of atoms of input binary rdmol in arg#1 matching input smarts in arg#2. arg#3 indicates which match. arg#4 indicates index of first atom, typically 1 or 0
 maccskeys          | integer[]                  | rdmol bytea                                           | 
 matches            | boolean                    | rdmol bytea, sma text                                 | return true if input binary rdmol in arg#1 matches input smarts in arg#2 molfile            | text                       | rdmol bytea                                           | return molfile converted from input binary rdmol
mcs | bytea[] | text | return SMARTS representing maximum common substructure of input array of binary rdmols
mcs (_aggregate_) | bytea | text | return SMARTS representing maximum common substructure of input _**aggregate**_ of binary rdmols
molfile_properties | SETOF rd.named_property | mb text                                               | return all named_property data type from input molfile containing name/value pairs molfile_property   | text                       | mb text, pname text                                   | return value of named property from input molfile containing name/value pairs molfile_to_rdmol   | bytea                      | mb text                                               | return binary rdmol from input molblock
 molfile_to_smiles  | text                       | mb text                                               | return smiles from input molfile
 num_atoms          | integer                    | rdmol bytea                                           | return number of atoms in input binary rdmol
 rdmol              | bytea                      | smi text                                              | return binary rdmol from input smiles
rmsd | double | probe bytea, ref bytea | return root mean squared difference between atoms' coordinates in probe and reference input binary rdmols, matching atom pairs found after maximum common substructure analysis
rmsd | double | probe bytea, ref bytea, prbatoms integer[], refatoms integer[] | return root mean squared difference between atoms' coordinates in probe and reference input binary rdmols, matching only corresponding atoms specified in input arrays of atom numbers 
smarts             | SETOF text                 | sma text                                              | return table of smarts in buffer
 smiles             | SETOF text                 | smi text                                              | return table of smiles in buffer
 smiles_to_bond_set | SETOF integer[]            | rdmol bytea                                           | return table of bonds (atom,atom,bond order) of input binary rdmol
 smiles_to_bonds    | integer[]                  | rdmol bytea                                           | return array of bonds (atom,atom,bond order) of input binary rdmol
 smiles_to_molfile  | text                       | smi text                                              | return molfile from input smiles
 smiles_to_rdmol    | bytea                      | smi text                                              | return binary rdmol from input smiles
 smiles_to_symbols  | text[]                     | rdmol bytea                                           | return arrary of atomic symbols of input binary rdmol
 valid              | boolean                    | smi text                                              | return true if input smiles is valid
 version            | text                       |                                                       | version of rdkit
~                                                                         
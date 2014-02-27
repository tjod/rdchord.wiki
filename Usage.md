There are many ways of using rdchord within PostgreSQL.  Most of them require a
bit of processing of chemical structure data to pre-compute molecule objects
and fingerprints.  This will enable all the rdchord functionality and speed up
processing.
###Create rdmol column on your structure table
A specific column is required in any table that is intended for use with rdchord.  This is
simply a column of the [bytea](http://www.postgresql.org/docs/9.2/static/datatype-binary.html) type.
The rdkit.smiles_to_rdmol or rdkit.molfile_to_rdmol functions can be used to populate these columns.
For example, suppose you have a table, structures, containing smiles and molid for your structures.
The following will create and populate a table of rdmols.
```
Create Table rdstructures (molid integer References structure (molid) , rdmol bytea);
Insert Into rdstructures (molid, rdmol) Select molid, rdkit.smiles_to_rdmol(smiles) From structure;
```




 Super-structure searching
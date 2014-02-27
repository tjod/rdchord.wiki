There are many ways of using rdchord within PostgreSQL.  Most of them require a
bit of processing of chemical structure data to pre-compute molecule objects
and fingerprints.  This will enable all the rdchord functionality and speed up
processing.
###Simple use of functions
Once the rdkit.* extension functions are installed, the following commands may help
you familiarize yourself with the functions.  
```
$ psql rdchord
rdchord=> Select rdkit.cansmiles(rdkit.rdmol('c1ccccc1CC=O'));
  cansmiles   
--------------
 O=CCc1ccccc1
(1 row)
```

###Create rdmol and fingerprint columns in your structure table
A specific column is required in any table that is intended for use with rdchord.  This is
simply a column of the [bytea](http://www.postgresql.org/docs/9.2/static/datatype-binary.html) type.
Fingerprints use the [varbit](http://www.postgresql.org/docs/9.2/static/datatype-bit.html) data type.
The rdkit.smiles_to_rdmol or rdkit.molfile_to_rdmol functions can be used to populate these columns.
For example, suppose you have a table, structures, containing smiles and structure_id for your structures.
The following will create and populate a table of rdmols and fingerprints.
```
Create Table rdstructures (structure_id integer References structure (structure_id) , rdmol bytea, fp varbit);
Insert Into rdstructures (structure_id, rdmol) Select structure_id, rdkit.smiles_to_rdmol(smiles) From structure;
Update rdstructures Set fp=rdkit.fp(rdmol);
```




 Super-structure searching
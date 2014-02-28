There are many ways of using rdchord within PostgreSQL.  Most of them require a
bit of processing of chemical structure data to pre-compute molecule objects
and fingerprints.  This will enable all the [rdchord functionality](Functions) and speed up
processing.
###Simple use of functions
Once the rdkit.* extension functions are installed, the following commands may help
you familiarize yourself with the functions.  
```
$ psql rdchord
rdchord=> With test as ( Select rdkit.rdmol('O=CCc1ccccc1C') )
 Select rdkit.cansmiles(rdmol), rdkit.inchi(rdmol),
        rdkit.matches(rdmol, 'C=O'),
        rdkit.count_matches(rdmol, 'c'),
        rdkit.list_matches(rdmol, 'cC', 0)
 from test;
   cansmiles   |                          inchi                          | matches | count_matches | list_matches  
---------------+---------------------------------------------------------+---------+---------------+---------------
 Cc1ccccc1CC=O | InChI=1S/C9H10O/c1-8-4-2-3-5-9(8)6-7-10/h2-5,7H,6H2,1H3 | t       |             6 | {{3,2},{8,9}}
(1 row)

```
A complete list of [rdkit.* functions](Functions) is available.

###Create rdmol and fingerprint columns in your structure table
A specific column is required in any table that is intended for use with rdchord.  This is
simply a column of the [bytea](http://www.postgresql.org/docs/9.2/static/datatype-binary.html) type
and will be named rdmol in these examples.
Fingerprint columns use the [varbit](http://www.postgresql.org/docs/9.2/static/datatype-bit.html) data type
are will be named fp in these examples.
The rdkit.smiles_to_rdmol or rdkit.molfile_to_rdmol functions can be used to populate rdmol columns.
The rdkit.fp functions is used to populate fp columns.
For example, suppose you have a table named structures, containing smiles and structure_id for your structures.
The following will create and populate a table of rdmols and fingerprints.
```
Create Table rdstructures (structure_id integer References structure (structure_id) , rdmol bytea, fp varbit);
Insert Into rdstructures (structure_id, rdmol) Select structure_id, rdkit.smiles_to_rdmol(smiles) From structure;
Update rdstructures Set fp=rdkit.fp(rdmol);
```

###Super-structure searching
Once the rdmol and fp columns are populated in a table, super-structure (or sub-struture) searching can be efficiently done.  The fp column is used to quickly filter out structures that cannot match.  Then the rdmol column is used in the match function.  Here is an example:
```
Select Count(*) From rdstructures Where 
 rdkit.contains(fp, rdkit.fp('c1ccccc1C(=O)NC')) And
 rdkit.matches(rdmol,        'c1ccccc1C(=O)NC');
```
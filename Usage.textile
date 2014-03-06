There are many ways of using rdchord within PostgreSQL.  Most of them require a
bit of processing of chemical structure data to pre-compute molecule objects
and fingerprints.  This will enable all the [rdchord functionality](Functions) and speed up
processing.  But first, here are some simple examples that work without any tables of structures,
once the rd.* extension functions are installed.
###Simple use of functions
Once the rd.* extension functions are installed, the following commands may help
you familiarize yourself with the functions.  
```
$ psql rdchord
rdchord=> With test as ( Select rd.rdmol('O=CCc1ccccc1C') )
 Select rd.cansmiles(rdmol), rd.inchi(rdmol),
        rd.matches(rdmol, 'C=O'),
        rd.count_matches(rdmol, 'c'),
        rd.list_matches(rdmol, 'cC', 0)
 from test;
   cansmiles   |                          inchi                          | matches | count_matches | list_matches  
---------------+---------------------------------------------------------+---------+---------------+---------------
 Cc1ccccc1CC=O | InChI=1S/C9H10O/c1-8-4-2-3-5-9(8)6-7-10/h2-5,7H,6H2,1H3 | t       |             6 | {{3,2},{8,9}}
(1 row)

```
A complete list of [rd.* functions](Functions) is available.

###Create rdmol and fingerprint columns in your structure tables
A specific column is required in any table that is intended for use with rdchord.  This is
simply a column of the [bytea](http://www.postgresql.org/docs/9.2/static/datatype-binary.html) type
and will be named rdmol in these examples.
Fingerprint columns use the [varbit](http://www.postgresql.org/docs/9.2/static/datatype-bit.html) data type
are will be named fp in these examples.
The rd.smiles_to_rdmol or rd.molfile_to_rdmol functions can be used to populate rdmol columns.
The rd.fp functions is used to populate fp columns.
For example, suppose you have a table named structures, containing smiles and structure_id for your structures.
The following will create and populate a table of rdmols and fingerprints.
```
Create Table rdstructures (structure_id integer References structure (structure_id) , rdmol bytea, fp varbit);
Insert Into rdstructures (structure_id, rdmol) Select structure_id, rd.smiles_to_rdmol(smiles) From structure;
Update rdstructures Set fp=rd.fp(rdmol);
```

###Super-structure searching
Once the rdmol and fp columns are populated in a table, super-structure (or sub-struture) searching can be efficiently done.  The fp column is used to quickly filter out structures that cannot match.  Then the rdmol column is used in the match function.  Here is an example:
```
Select Count(*) From rdstructures Where 
 rd.contains(fp, rd.fp('c1ccccc1C(=O)NC')) And
 rd.matches(rdmol,     'c1ccccc1C(=O)NC');
```
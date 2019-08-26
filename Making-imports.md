PCO uses the Robot functions [extract](http://robot.obolibrary.org/extract) to make OWL files that import selected terms other ontologies.

Robot takes as input a text file listing the terms to be imported and the source ontology (stored locally at src/ontology/imports/files, but not committed to the github repo) and generates an OWL import file in that same directory. For releases, all import text files and extracted OWL files are stored in the [imports directory](https://github.com/PopulationAndCommunityOntology/pco/tree/master/imports) in the root directory. 

There are multiple extraction methods that can be used. The table below describes PCO imports and the extraction methods used to create them. Some ontologies are imported whole.

| Source Ontology | extraction method | term file | import file |
| -------- | --------- | --------- | --------- |
|IAO ontology metadata|full import|||
|RO|full import|||
|BFO|BOT|/src/ontology/imports/bfo_terms.txt|/src/ontology/imports/bfo_import.owl|
|ENVO||||
|GO||||
|NCBITaxon|||
|PATO||||
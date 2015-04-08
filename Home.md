Semantix is a [Jena](http://jena.apache.org/documentation/ontology/)-based Java API for managing and querying [SKOS (Simple Knowledge Organization System)](http://www.w3.org/2004/02/skos/) thesauri. The API includes a **Semantic Web Service (SWS)** for delivering thesauri (stored in a Jena TDB triple store), and an **Extract, Transform, and Load (ETL)** tool for loading content into the triple store.

###Source Code

The source code is available on GitHub at https://github.com/beaufort/semantix. Please be aware of the following two dependencies, which are available on GitHub:
- [cmrc-tabular](https://github.com/beaufort/cmrc-tabular): An API for reading tabular multi-lingual data
- [cmrc-util](https://github.com/beaufort/cmrc-util): Miscellaneous basic classes shared by Beaufort projects

As cmrc-util and cmrc-tabular are not available through a public Maven repository yet, you will need to check theses out from GitHub.

###Project Structure

The Semantix source code is organised into the following modules:
- **```semantix-base```**: Defines the basic model for semantic information
- **```semantix-skos-model```**: Defines the core model classes for SKOS thesauri
- **```semantix-jena```**: Defines custom Jena classes, such as selectors and filters
- **```semantix-skos-jena```**: Jena implementation of the SKOS model
- **```semantix-lucene```**: Defines custom Lucene analysers
- **```semantix-skos-index```**: Defines classes for accessing indexed SKOS thesauri
- **```semantix-thesaurus```**: Defines high-level classes for accessing SKOS thesauri
- **```semantix-etl```**: Contains Extract Transform and Load (ETL) classes for loading tabular data into a SKOS thesaurus
- **```semantix-etl-cl```**: Command line Extract Transform and Load (ETL) classes for loading tabular data into a SKOS thesaurus

###Extract Transform and Load (ETL)

Semantix provides an API for loading tabular multilingual content into SKOS thesauri. Input data may be provided as MS Excel or CSV files.

####Input Data
The ETL tool takes as input a tabular **dataset**, which is a set of tables. Currently the ETL tool supports two dataset formats:
- **Excel**: The input dataset is a single spreadsheet, where each sheet is a table.
- **CSV**: The input dataset is a directory, where each (CSV) file is considered as a table. The separator may be any character. There is not restriction on the file extension.

The first row of each table (Excel sheet or CSV file) is the header of the table (attribute/column names). Columns with the same name are permitted as a way to represent attributes with multiple cardinality. In addition, attributes may be multilingual. The language associated with an attribute is specified using the sign '@' and a two-letter language code following the attribute name. An example of a data table is provided below.

```
skos:Concept | skos:prefLabel@en | skos:prefLabel@fr | skos:altLabel@en | skos:altLabel@en
Coastline    | Coastline         | Littoral          | Shoreline        | Coast
Seabed       | Seabed            | Fond Marin        | Seafloor         |
```



####Loading Data
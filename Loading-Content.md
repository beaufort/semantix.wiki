###Loading Content Programatically
This section explains how to load data into a SKOS thesaurus using the Java API…

_TO DO_

###Loading Tabular Data Using the provided ETL Tool

Semantix provides and extract transform and load (ETL) tool and API for loading tabular multilingual content into SKOS thesauri. 

####Input Data

#####Formats

Input data may be provided as MS Excel or CSV files. The ETL tool takes as input a tabular **dataset**, which is a set of tables. Currently the ETL tool supports two dataset formats:
- **Excel**: The input dataset is a single spreadsheet, where each sheet is a table.
- **CSV**: The input dataset is a directory, where each (CSV) file is considered as a table. The separator may be any character. There is not restriction on the file extension.

#####Structure

The first row (line) of each table (Excel sheet or CSV file) is the header of the table, which contains the attribute/column names. Columns with the same name are permitted as a way to represent attributes with multiple cardinality. In addition, attributes may be multilingual. The language associated with an attribute is specified using the sign '@' and a two-letter language code following the attribute name. An example of a data table is provided below.

```
skos:Concept | skos:prefLabel@en | skos:prefLabel@fr | skos:altLabel@en | skos:altLabel@en
Coastline    | Coastline         | Littoral          | Shoreline        | Coast
Seabed       | Seabed            | Fond Marin        | Seafloor         |
```



####Loading Data
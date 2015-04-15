###Loading Tabular Data Using the provided ETL Tool

Semantix provides and extract transform and load (ETL) tool and API for loading tabular multilingual content into SKOS thesauri. 

####Input Data

#####Format

Input data may be provided as MS Excel or CSV files. The ETL tool takes as input a tabular **dataset**, which is a set of tables. Currently the ETL tool supports two dataset formats:
- **Excel**: The input dataset is a single spreadsheet, where each sheet is a table.
- **CSV**: The input dataset is a directory, where each (CSV) file is considered as a table. The separator may be any character. There is not restriction on the file extension.

#####Example

An Excel input data example is available for download <a href="http://semantix.ucc.ie/ont/geoscience/geoscience.xlsx" target="_blank">here</a>.

#####Structure

The first row (line) of each table (Excel sheet or CSV file) is the header of the table, which contains the attribute/column names. Columns with the same name are permitted as a way to represent attributes with multiple cardinality. In addition, attributes may be multilingual. The language associated with an attribute is specified using the sign '@' and a two-letter language code following the attribute name. An example of a data table is provided below.

```
skos:Concept | skos:prefLabel@en | skos:prefLabel@fr | skos:altLabel@en | skos:altLabel@en
Coastline    | Coastline         | Littoral          | Shoreline        | Coast
Seabed       | Seabed            | Fond Marin        | Seafloor         |
```

ETL input datasets must follow a set of conventions related to the structure and naming of their tables and attributes.

A SKOS resource (i.e., concept scheme, collection, or concept) must be referred to using one of the following two options:
- Its **full URI** between angle brackets, such as `<http://semantix.ucc.ie/ont/geoscience/concept/Magnetometer>`,
- Its local name without brackets, such as `Magnetometer `.

######'owl-ontology' - [Optional]
The point of entry to the dataset is the `owl-ontology` table if available. This table provides the following information (attributes):
- `sws:namespace` - [optional] - Default namespace to be used as a prefix for the SKOS resources (i.e., concepts, collections, and concept schemes).
- `sws:conceptSchemePrefix` - [optional] - If provided then all concept scheme names will be prefixed by this value.
- `sws:collectionPrefix` - [optional] - If provided then all collection names will be prefixed by this value.
- `sws:conceptPrefix` - [optional] - If provided then all concept names will be prefixed by this value.

In the subsequent 


####Loading Data
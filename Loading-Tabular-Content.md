Semantix provides and extract transform and load (ETL) tool and API for loading tabular multilingual content into SKOS thesauri. 

###Input Data

####Format

Input data may be provided as MS Excel or CSV files. The ETL tool takes as input a tabular **dataset**, which is a set of tables. Currently the ETL tool supports two dataset formats:
- **Excel**: The input dataset is a single spreadsheet, where each sheet is a table.
- **CSV**: The input dataset is a directory, where each (CSV) file is considered as a table. The separator may be any character. There is not restriction on the file extension.

####Example

An Excel input data example for the geosciences domain is available for download <a href="http://semantix.ucc.ie/ont/geoscience/geoscience.xlsx" target="_blank">here</a>.

####Structure

The first row (line) of each table (Excel sheet or CSV file) is the header of the table, which contains the attribute/column names. Columns with the same name are permitted as a way to represent attributes with multiple cardinality. In addition, attributes may be multilingual. The language associated with an attribute is specified using the sign '@' and a two-letter language code following the attribute name. An example of a data table is provided below.

```
skos:Concept | skos:prefLabel@en | skos:prefLabel@fr | skos:altLabel@en | skos:altLabel@en
Coastline    | Coastline         | Littoral          | Shoreline        | Coast
Seabed       | Seabed            | Fond Marin        | Seafloor         |
```

ETL input datasets must follow a set of conventions related to the structure and naming of their tables and attributes.

A SKOS resource (i.e., concept scheme, collection, or concept) must be referred to using one of the following two options:
- Its **full URI** between angle brackets, such as `<http://semantix.ucc.ie/ont/geoscience/concept/Magnetometer>`,
- Its **local name** without brackets, such as `Magnetometer `.

Accepted Boolean values are (**case insensitive**):
- `true`, `t`, `yes`, `y`
- `false`, `f`, `no`, n

#####owl-ontology - [Optional]

The point of entry to the dataset is the `owl-ontology` table if available. This table provides the following information (attributes):
- `sws:namespace` - [optional] - Default namespace to be used as a prefix for the SKOS resources (i.e., concepts, collections, and concept schemes).
- `sws:conceptSchemePrefix` - [optional] - Concept Scheme Prefix - If provided then all concept scheme names will be prefixed by this value.
- `sws:collectionPrefix` - [optional] - Collection Prefix - If provided then all collection names will be prefixed by this value.
- `sws:conceptPrefix` - [optional] - Concept Prefix -If provided then all concept names will be prefixed by this value.

In the geoscience data spreadsheet example, the base namespace is `http://semantix.ucc.ie/ont/geoscience/`. The concept prefix is `concept/`. This means that the concept referred to by `Magnetometer` (no brackets) will have as a URI `<http://semantix.ucc.ie/ont/geoscience/concept/Magnetometer>`.

#####skos-ConceptScheme - [Mandatory]

This defines all the concept concept schemes (a concept scheme per row). It provides the following information (attributes):
- `skos:ConceptScheme` - [Mandatory] - Concept scheme identifier (in the form of `<URI>` or `<LocalName>`).
- `skos:prefLabel` - [Mandatory][Multilingual] - Preferred label for the concept scheme, one per language (e.g., `skos:prefLabel@en`, `skos:prefLabel@fr`, etc.)
- `skos:altLabel` - [Optional][Multiple][Multilingual] - Alternative label for the concept scheme. You can provide as many alternative labels per language as needed. For example, you may have 3 `skos:altLabel@en` columns if you provide up to 3 alternative English labels for each concept schemes.
- `skos:hiddenLabel` - [Optional][Multiple][Multilingual] - Hidden label for the concept scheme. You can provide as many alternative labels per language as needed.
- `skos:definition` - [Optional][Multiple][Multilingual] - Definition/description for the concept scheme. You can provide as many definitions per language as needed.
- `sws:conceptDefinition` - [Mandatory] - A comma-separated list of table names containing the concepts belonging to this concept scheme.
- `sws:tabular` - [Optional][Boolean][Default=true] - Indicates whether the associated concept definition tables are in a tabular style or triple style (see Concept Definition Tables section below).
- `sws:sorted` - [Optional][Boolean][Default=false] - Indicates whether the associated concept definition tables are sorted alphabetically by concept name (this is an optimisation feature only useful in the case of triple-based concept definition tables).

#####Concept Definition Tables

A concept definition table provides annotation properties (labels and definitions) for concepts. Concept definitions may be provided in a tabular way, similar to the concept scheme table above, or as (subject, predicate, object) triples.

Concept definition tables in a tabular format provide the following information (attributes):
- `skos:ConceptScheme` - [Mandatory] - Concept identifier (in the form of `<URI>` or `<LocalName>`).
- `skos:prefLabel` - [Mandatory][Multilingual] - Preferred label for the concept, one per language (e.g., `skos:prefLabel@en`, `skos:prefLabel@fr`, etc.)
- `skos:altLabel` - [Optional][Multiple][Multilingual] - Alternative label for the concept. You can provide as many alternative labels per language as needed. For example, you may have 3 `skos:altLabel@en` columns if you provide up to 3 alternative English labels for each concept.
- `skos:hiddenLabel` - [Optional][Multiple][Multilingual] - Hidden label for the concept. You can provide as many alternative labels per language as needed.
- `skos:definition` - [Optional][Multiple][Multilingual] - Definition/description for the concept. You can provide as many definitions per language as needed.
- `skos:topConcept` - [Optional][Boolean][Default=false] - Indicates whether this concept is a top concept in the scheme associated with this table.

Concept definition tables in a triple format provide the following information (attributes):
- `rdf:subject` - [Mandatory] - Concept identifier (in the form of `<URI>` or `<LocalName>`).
- `rdf:predicate` - [Mandatory] - SKOS annotation property and language (e.g., prefLabel@en, altLabel@en, prefLabel@en, definition@en)
- `rdf:object` - [Mandatory] - Annotation value

#####skos-semanticRelation - [Optional]

This table provides the list of tables that define concept relationships (relationship tables). The only information to provide in this table is:
- `sws:table` - [Mandatory] - Name of table within the dataset defining concept semantic relationships.

#####Relationship Tables

A relationship table provides a list of semantic relationships between concepts. Relationships must be provided in a the following triple format:
- `rdf:subject` - [Mandatory] - Concept identifier (in the form of `<URI>` or `<LocalName>`). This is the first member of the relationship (subject).
- `rdf:predicate` - [Mandatory] - SKOS semantic relationship.
- `rdf:object` - [Mandatory] - Concept identifier (in the form of `<URI>` or `<LocalName>`). This is the second member of the relationship (subject).

Below is the list of possible values for the `rdf:predicate` attribute (case sensitive):
- `narrower` or `>`: "`A narrower B`" means that `B` is narrower than `A` (to be used for concepts in the same concept scheme)
- `broader` or `<`: "`A broader B`" means that `B` is broader than `A` (to be used for concepts in the same concept scheme)
- `related` or `-`: "`A related B`" means that `B` is related to `A` (symmetric)
- `narrowMatch` or `>>`: "`A narrowMatch B`" means that `B` is a narrow match for `A` (to be used for concepts in from different schemes)
- `broadMatch` or `<<`: "`A broadMatch B`" means that `B` is a broad match for `A` (to be used for concepts in from different schemes)
- `closeMatch` or `~`: "`A closeMatch B`" means that `B` is a close match for `A` (to be used for concepts in from different schemes)

#####skos-Collection - [Optional]

This table defines the SKOS collections. It provides the following information (attributes):
- `skos:Collection` - [Mandatory] - Collection identifier (in the form of `<URI>` or `<LocalName>`).
- `skos:prefLabel` - [Mandatory][Multilingual] - Preferred label for the collection, one per language (e.g., `skos:prefLabel@en`, `skos:prefLabel@fr`, etc.)
- `skos:altLabel` - [Optional][Multiple][Multilingual] - Alternative label for the collection. You can provide as many alternative labels per language as needed.
- `skos:hiddenLabel` - [Optional][Multiple][Multilingual] - Hidden label for the collection. You can provide as many alternative labels per language as needed.
- `skos:definition` - [Optional][Multiple][Multilingual] - Definition/description for the collection. You can provide as many definitions per language as needed.
- `skos:ConceptScheme` - [Optional] - A comma-separated list of identifiers of concepts schemes this collection belongs to.
- `sws:conceptList` - [Optional] - Name of a table within this dataset that contains the list of concepts belonging to this collection (concept member list table).

#####Concept Member List Tables [Optional]

A concept member list table provides a list of concepts belonging to a given collection. Such a table has only one column:
- `skos:member` - [Mandatory] - Identifier of a concept (in the form of `<URI>` or `<LocalName>`).

#####skos-member - [Optional]

It is possible to provide concept-collection membership relationships as (collection, concept) pairs in a table called `skos-member`. The structure of such a table is as follows:
- `skos:Collection`: Identifier of a collection (in the form of `<URI>` or `<LocalName>`).
- `skos:member`: Identifier of a concept (in the form of `<URI>` or `<LocalName>`).

#####skos-member-collection - [Optional]

It is possible to provide collection-collection membership relationships as (collection, collection) pairs in a table called `skos-member-collection`. The structure of such a table is as follows:
- `skos:Collection`: Identifier of a collection (in the form of `<URI>` or `<LocalName>`).
- `skos:member`: Identifier of a collection (in the form of `<URI>` or `<LocalName>`).


###Using the Semantix ETL Tool to load content into the SWS

The Semantix ETL tool can be either downloaded as a JAR included in the Semantix [ZIP](http://semantix.ucc.ie/downloads/1.1/semantix-1.1.zip) or [TAR](http://semantix.ucc.ie/downloads/1.1/semantix-1.1.tar) archives or built from the [Semantix source code](https://github.com/beaufort/semantix). 



